# VISUAL-10D — Sinalização temporária nos cards

## EXECUTADO

O botão de alerta do card incorporado passa a consultar os problemas da tarefa presentes na fila da barra vertical. Quando o problema desaparece, o alerta é ocultado. Enquanto presente, acompanha a comunicação pendente ou em exibição e é ocultado quando a comunicação termina. Atualizações da fila redesenham a sinalização sem alterar o estado nem os diagnósticos da tarefa. As cores de estado e o conteúdo de Detalhes permanecem.

## VERIFICADO

Em Chrome isolado 159.0.8154.112, com registro de tarefas real do ensaio e erro simulado, o indicador do card recolhido apareceu para uma falha, desapareceu após concluir a animação do comunicado e não reapareceu em atualizações. O erro original permaneceu no registro e no card. Uma simulação de aviso removido antes do término confirmou que a consulta deixa de sinalizar o problema. O teste não executou captura nem APIs externas.

Comandos executados: `VISUAL_ROOT=/home/Alee/Dev/FalaMermo-HUD-Visual FALAMERMO_VISUAL10C_RAIL_ONLY=1 node /tmp/visual10d-TbiKkj/controls-chrome.cjs`, `node --check content.js`, `node --check global-hud.js` e `git diff --check`, todos com saída 0.

## PENDÊNCIAS

A recuperação automática por fallback real, ocorrências distintas sucessivas e o comportamento no card expandido não foram verificados no ensaio. A identificação herdada da fila usa o texto resumido. Ocorrências diferentes que gerem o mesmo rótulo simultaneamente são agrupadas e não são distinguidas individualmente. O indicador em apresentação maximizada independente também não foi integrado a esta consulta. Estes limites impedem declarar todos os requisitos atendidos.

## RECARREGADO

O script original confirmou Chrome 159, Profile 7 e a origem da extensão visual, recarregou essa extensão e confirmou que content.js e global-hud.js reinjetados na aba temporária correspondem ao disco. A aba temporária foi encerrada. As abas preexistentes não foram atualizadas pelo script.

Nenhum commit do código ou merge foi realizado.
