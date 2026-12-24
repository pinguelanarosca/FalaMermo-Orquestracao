# VISUAL-10D.1 — Sinalização seletiva

## Executado

No HUD incorporado, avisos internos, reconexões e recuperação automática deixam de entrar na fila. Entram erros terminais de tarefa ou narração e sinais explícitos de ação como seleção de campo, seleção de texto, autorização e atualização de página. Inserção textual não confirmada com texto disponível também sinaliza ação. O indicador do card permanece visível enquanto o estado elegível persistir, inclusive depois de encerrada a comunicação, e aparece em cards recolhidos e expandidos. O indicador da apresentação maximizada independente permanece fora do escopo.

A fila identifica falhas por tarefa, componente, requisição e diagnóstico, mantendo ocorrências distintas mesmo quando têm o mesmo rótulo. Avisos em exibição completam duas passagens antes do próximo. A preferência de movimento reduzido mantém a leitura estática pelo tempo correspondente, conforme comportamento existente. Diagnósticos e registros não foram modificados.

## Verificado

Chrome isolado 159.0.8154.112 com extensão copiada e registro real do ensaio. Um erro STT terminal exibiu alerta no card recolhido e expandido, manteve o diagnóstico, permaneceu sinalizado após o encerramento do aviso e não gerou repetição em atualizações. Um aviso interno e uma recuperação simulada não geraram comunicado. A transição simulada de aviso para falha e depois para estado sem falha mostrou acionamento e remoção. A configuração das animações para erro e seleção de campo indicou duas iterações, e um aviso elegível aguardou o outro.

O ensaio concluiu animações através da API do navegador para manter a validação curta. Portanto a passagem visual integral em tempo real não foi revalidada nesta execução. Recuperação por fallback real, cobertura de todas as origens de erros e ocorrências distintas que chegam e desaparecem entre atualizações permanecem não verificadas. A classificação de ação necessária usa sinais explícitos disponíveis na apresentação; respostas externas genéricas sem indicação de ação são omitidas até virarem falhas terminais.

Comandos com saída 0: `VISUAL_ROOT=/home/Alee/Dev/FalaMermo-HUD-Visual FALAMERMO_VISUAL10C_RAIL_ONLY=1 node /tmp/visual10d1-8mIx1H/controls-chrome.cjs`, `node --check content.js`, `node --check global-hud.js` e `git diff --check`.

## Recarregado

O script original confirmou a extensão visual e a origem da worktree no Profile 7, recarregou-a e comparou content.js e global-hud.js reinjetados com o disco. A atualização foi feita em uma aba temporária encerrada ao final.

Somente este relatório foi publicado. Código sem commit e sem merge.
