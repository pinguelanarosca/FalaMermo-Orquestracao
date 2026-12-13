# OBSERVABILIDADE-03B-T3A — Sondagem focal do escritor

## Resultado

**VERIFICADO** — Os cenários 3 e 4 reproduziram `FENCED` na única rodada T3A. Nos dois, o escritor da fixture esperava a geração **1** e encontrou a geração **2**, confirmada pelo service worker (SW) no mesmo banco. A conexão da fixture era a mesma na aquisição e na guarda rejeitada. A rejeição protegeu o banco contra uma transação de um escritor que perdeu a geração.

| Cenário | Ponto da falha nesta rodada | Evidência determinante |
|---|---|---|
| 3 — deduplicação parcial | Segundo `append`, lote 2. O primeiro lote foi confirmado com `commitSeq=2`. | Depois da aquisição da geração 1 pela fixture, o SW confirmou a geração 2 durante a recuperação. O segundo append leu a geração 2, com `commitSeq=2`, e a transação abortou na guarda de escrita. |
| 4 — colisão de `eventId` | `setup/openScope`, antes de `register` e de qualquer append. | Após o reset confirmado, a fixture adquiriu a geração 1 no banco recriado. O mesmo SW, em outra conexão, adquiriu a geração 2. A escrita de abertura do escopo leu 2, com `commitSeq=0`, e abortou na mesma guarda. |

As duas falhas da fixture seguiram `write-epoch-mismatch` em `diagnostics-trace-store.js:197`, antes de chamar o callback de escrita. A troca de conexão que também apareceu na captura pertenceu ao SW e ocorreu entre os dois casos. As asserções de deduplicação e conflito ficaram sem resultado funcional nessas duas execuções.

**NÃO VERIFICADO** — A cronologia histórica das falhas T2B. A reprodução confirma o mecanismo na T3A. T2B registrou apenas a mensagem `FENCED`, sem gerações, ator ou etapa da exceção. A instrumentação e a seleção de dois casos podem ter alterado o escalonamento. [Diagnóstico T3](OBSERVABILIDADE-03B-T3-DIAGNOSTICO.md) · [Resultados T2B](OBSERVABILIDADE-03B-T2B-RESULTADOS-CHROME.md)

## Preparação e captura

- A cópia temporária da extensão foi conferida contra a árvore original e contra os hashes dos arquivos relevantes antes das marcas. Foram alterados somente na cópia o módulo do escritor, o coordenador e a fixture, além de um módulo descartável para os registros em memória. As asserções, as operações IndexedDB, a comparação de gerações e o coordenador permaneceram ativos.
- Um Chrome 159.0.8154.58 iniciou em perfil temporário com CDP por pipe e resolução externa bloqueada. O lançador Python seguiu a sequência do harness corrigido. Foi feita uma chamada à fixture, apenas para os cenários 3 e 4, nessa ordem. A Central ficou fechada. Não houve outros cenários, testes Node, build, lint, áudio, Gemini, perfil pessoal ou credenciais reais.
- A coleta recuperou 68 registros da fixture e 43 do SW após a rodada. As marcas registraram estado técnico e fronteiras de transação, em memória, sem espera adicional dentro do caminho observado. A ordem causal abaixo decorre da ordem por contexto, dos resets confirmados, das conclusões de transação e das gerações lidas nas guardas. A ordenação visual por horário de parede não determina desempates entre contextos.
- O lançador terminou em 1,475 s, incluindo abertura e encerramento do navegador e coleta das marcas. Chrome saiu com código 0 e stderr vazio. O resultado dos casos vem da fixture, que registrou duas falhas `FENCED`.

## Cronologia causal

1. **Cenário 3.** A fixture confirmou a exclusão inicial e abriu o banco na versão 1. A aquisição confirmou geração 1. A abertura de escopo e o registro de origem passaram pela guarda 1/1. O primeiro append passou pela guarda 1/1 e confirmou o evento 1. Em paralelo, `restore` no SW recebeu `exists=true`, sem escopo ativo, e iniciou `recover`. A transação de aquisição do SW leu geração 1, propôs 2 e concluiu. A guarda do segundo append leu 2, emitiu `FENCED` para a fixture e abortou. A fixture confirmou a exclusão de limpeza.
2. **Entre os casos.** O primeiro banco em uso pelo SW recebeu `versionchange` durante a limpeza. O SW reabriu uma conexão. A exclusão de setup do cenário 4 invalidou essa conexão depois de iniciada outra aquisição. Nessa conexão intermediária, o SW confirmou geração 1, mas a conexão já não era a corrente quando a aquisição retornou. O próprio SW registrou `connection-changed-after-acquire` em `diagnostics-trace-store.js:185` e encerrou `recover` e `restore`. Essa geração pertencia ao banco excluído pelo setup e não é a geração 2 lida na falha do cenário 4.
3. **Cenário 4.** O reset de setup confirmou antes de `openScope`. O SW abriu outra conexão para o banco recriado, leu metadados e iniciou nova aquisição. A fixture confirmou geração 1. O SW leu a geração 1 e confirmou a 2. A guarda de `openScope` na fixture leu 2, com conexão ainda corrente e `commitSeq=0`, e abortou com `FENCED`. A captura demonstra o SW como autor da nova geração. O chamador de alto nível dessa última aquisição do SW não foi marcado. A falha interrompeu o setup antes de ele devolver a instância ao runner.

## Recomendação e encerramento

Isolar a origem da fixture de IndexedDB no harness `tests/diagnostics-trace-chrome.cjs` para que a bateria direta use o mesmo módulo de produção em um contexto sem o coordenador da extensão. Manter as verificações de integração na origem da extensão completa. Preservar os oráculos dos cenários 3 e 4 e, em rodada autorizada, verificar também que o segundo escritor deliberado no cenário de fencing confirma geração posterior e que o escritor antigo é rejeitado especificamente com `FENCED`, sem escrita parcial. A recomendação atua no isolamento da bateria. Nenhuma correção foi aplicada.

**VERIFICADO** — Após o encerramento do navegador, não restavam processos ativos da sessão temporária. A cópia e o perfil temporários foram removidos. As evidências locais foram preservadas. Os hashes da árvore e dos 8 arquivos relevantes da origem são idênticos aos anteriores à sondagem. O projeto, o checkpoint e os resultados anteriores não foram editados.
