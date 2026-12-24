# VISUAL-10B — Rolagem automática inteligente da transcrição

Data: 2026-12-23  
Worktree: `/home/Alee/Dev/FalaMermo-HUD-Visual`  
Branch: `visual/hud`  
HEAD mantido: `93c5022091ebade2d13bad881ad5d3eadb06139a`

## Resultado

A implementação de rolagem por card já estava em `global-hud.js` e foi preservada nesta retomada, sem reimplementação ou ajuste fora do escopo. A rolagem acompanha a transcrição confirmada e a provisória, pausa ao detectar rolagem manual para cima e volta a acompanhar quando o usuário retorna ao fim. A seleção suspende a atualização do texto até ser desfeita. Cada área textual mantém seu próprio estado de rolagem.

Não houve commit ou merge do código da extensão. As alterações locais preexistentes foram preservadas.

## Validação no Chrome isolado

Executado em Chrome 159 com fixture de STT sintética, em 320 × 260:

- 50 linhas excederam a área disponível; a última parcial ficou visível e em itálico.
- A rolagem manual para cima manteve a posição após novas parciais; o segundo card permaneceu independente.
- O retorno ao fim reativou o acompanhamento, inclusive quando uma parcial foi confirmada.
- Seleção de texto permaneceu selecionada durante uma atualização; após limpar a seleção, a rolagem voltou a acompanhar.
- Recolher e expandir preservou o acompanhamento. Maximizar também acompanhou novas parciais.
- A cópia durante a transcrição e a edição da cópia de trabalho foram concluídas.
- O valor do campo hospedeiro permaneceu `Destino intacto` e `scrollY` permaneceu em 0 nos checkpoints, sem inserção textual no campo.
- O runner terminou com: `PASS STT parcial/final, pausa manual, retomada, seleção, independência, expansão e destino`.

Captura gerada: `/tmp/visual10b-L1zmWU/visual-10b.png`. A imagem permaneceu local; a publicação foi limitada ao relatório.

A validação de foco e seleção do campo hospedeiro passou após as atualizações, a rolagem manual e recolher/expandir. Depois do clique programático em Maximizar usado pelo ensaio, o foco ativo passou ao host do HUD; o ensaio não atribui essa mudança à rolagem automática.

## Testes de regressão

`node --check global-hud.js` e `git diff --check`: aprovados.

A suíte `tests/global-hud-view.test.cjs` teve 36/46 aprovados. Comparei a execução com uma cópia do código imediatamente anterior à 10B, removendo somente as alterações de rolagem 10B e usando o mesmo runner. As dez falhas são idênticas nas duas execuções; portanto, nenhuma foi introduzida pela 10B.

| Teste | Falha observada | Classificação |
|---|---|---|
| 26 — Play/Pause Glass | Asserção: esperava 3, recebeu 2. | Preexistente; falha global de Play/Pause fora do escopo autorizado. |
| 35 — parcial/final e métricas | Texto confirmado esperado estava vazio. | Preexistente na base imediatamente anterior à 10B. |
| 36 — aviso em card recolhido | Botão esperado não encontrado no DOM do teste. | Preexistente na base imediatamente anterior à 10B. |
| 37 — aviso PCM em card recolhido | Botão esperado não encontrado no DOM do teste. | Preexistente na base imediatamente anterior à 10B. |
| 39 — onda TTS | Estado visual `active` ausente. | Preexistente na base imediatamente anterior à 10B. |
| 40 — canvas do card | Elemento de animação esperado não tinha `children`. | Preexistente na base imediatamente anterior à 10B. |
| 41 — identidade de narração | Tipo esperado `narration` estava ausente. | Preexistente na base imediatamente anterior à 10B. |
| 42 — tarefa flutuante | Estado recolhido esperado estava ausente. | Preexistente na base imediatamente anterior à 10B. |
| 43 — cópia sem Clipboard API | Caminho de cópia recebeu tarefa nula. | Preexistente na base imediatamente anterior à 10B. |
| 44 — animação da borda | Canvas esperado estava ausente ao definir altura. | Preexistente na base imediatamente anterior à 10B. |

Nenhuma dessas falhas foi alterada nesta intervenção. A falha global de Play/Pause foi mantida conforme solicitado.

## Recarga

Executado `node /home/Alee/Dev/recarregar-falamermo-hud-visual.cjs`.

Verificado: extensão `onnnadejopooeagblnegmkiijiipikof` recarregada individualmente no Profile 7, a partir da worktree visual. O script abriu, atualizou e fechou sua página temporária de validação; as abas que já estavam abertas não foram atualizadas. A extensão permaneceu habilitada, e os scripts carregados conferiram com os arquivos em disco.

## Pendências

- Permanecem as dez falhas de teste listadas acima, todas reproduzidas na comparação pré-10B.
- O Chrome usou eventos STT sintéticos; microfone físico, serviço STT externo e inserção em um campo de destino real não foram exercitados.
- A captura visual está no caminho local indicado; nenhum arquivo além deste relatório foi publicado.
