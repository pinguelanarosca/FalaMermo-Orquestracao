# OBSERVABILIDADE-03B-T1 — Criação de testes

**EXECUTADO:** cinco arquivos novos em `tests/`, com 37 testes/cenários declarados: 10 de esquema, seis de produtor com Port e relógios simulados, 17 de IndexedDB real preparados para Chrome e quatro de integração. Nenhum código de produção ou teste existente foi alterado nesta etapa.

**VERIFICADO:** existência e declarações dos arquivos por inspeção estática. A contagem não representa resultados.

**NÃO EXECUTADO / NÃO VERIFICADO:** todos os testes e harnesses, sintaxe em runtime, Chrome, IndexedDB, lint, build, benchmarks e comportamento funcional. Nenhuma aprovação é declarada.

## Escopo criado

- Esquema: IDs e sequências, papéis, versões, allowlist aninhada, canários sintéticos, rejeições e lacunas, offsets, causalidade, PCM e cópia imutável.
- Produtor simulado: coleta desligada, saneamento pré-IPC, limite de dois lotes, pressão, fatiamento e fronteira de drenagem.
- Escritor em perfil temporário: visibilidade após commit, retry e recibos, deduplicação, conflitos, blobs ausentes e integridade, índice de bloco e corte, abort e quota injetada, fencing, revogação anterior ao commit, retenção/pin, exclusão bloqueada/reabertura, recuperação de origem perdida, capacidade e isolamento de outro banco sintético.
- Integração preparada: modo desligado e controle visível, restrição de mensagem, autorização TTS e ausência de criação de offscreen ao consultar estado.

As verificações do escritor chamam sua API diretamente. Elas não comprovam a ordem do ACK no Port; o retry simula perda do primeiro resultado. A quota é injetada, não esgotada de fato.

## Comandos para execução futura autorizada

No diretório raiz do projeto:

```sh
node --test tests/diagnostics-trace-schema.test.cjs tests/diagnostics-trace-producer.test.cjs
node tests/diagnostics-trace-chrome.cjs
```

Requer Node com `node:test` e WebCrypto, Chrome compatível com CDP `Extensions.loadUnpacked`, IndexedDB e `chrome.runtime.getContexts`, e espaço temporário suficiente. `FALAMERMO_CHROME` permite selecionar o executável. O controlador usa perfil temporário exclusivo, bloqueia resolução externa e remove apenas seu próprio diretório ao terminar normalmente. Não executar a página de teste em perfil pessoal: ela remove o banco de diagnóstico do perfil em que for acionada. Interrupção abrupta pode deixar o diretório temporário.

## Cobertura pendente

A cobertura obrigatória está incompleta: faltam suspensão e reinício reais do service worker e navegador, recuperação de Port e sessão, associação de tarefas e escopos, vínculo de remetentes, corridas de revogação e prazo real de drenagem, quinta origem e concorrência de superfícies, teto global e reserva de controle, quota e pressão reais, canários no banco e logs, ACK após `transaction.oncomplete` no IPC, conexões encerradas durante trabalho, quarentena e todos os índices. Também falta comparação operacional desligada com o checkpoint. O teste de recuperação direto e os mocks não substituem esses cenários. Não foram analisadas nem corrigidas as falhas anteriores. A necessidade de pontos adicionais de controle na implementação não foi comprovada.
