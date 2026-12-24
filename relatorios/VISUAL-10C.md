# VISUAL-10C — Comunicados da barra vertical

**Base:** `/home/Alee/Dev/FalaMermo-HUD-Visual`  
**Branch:** `visual/hud`  
**HEAD local:** `93c5022091ebade2d13bad881ad5d3eadb06139a`

## EXECUTADO

- Atualizados `content.js` e `content.css` exclusivamente no fluxo textual da barra vertical.
- Corrigida a rolagem em repouso: a esteira não é mais desativada quando não há tarefa em andamento. Duas cópias com espaçamento sincronizado permitem o loop linear contínuo sem salto ao topo.
- O texto padrão agora é **FalaMermo**. Estados de rotina continuam usando as cores funcionais existentes sem substituir o texto padrão por comunicados rotineiros. Avisos de arquivamento bem-sucedido também deixaram de entrar na barra; erros de indisponibilidade permanecem.
- A fila existente e sua prioridade foram preservadas. Cada comunicado recebe prazo absoluto na primeira exibição, proporcional ao comprimento do texto (`máximo de 8 s ou 5,2 s + 850 ms por ponto de código`). Atualizações, rolagem manual, estado inerte e avisos prioritários não reiniciam o prazo. Ao expirar, o próximo item pendente é exibido; mensagens persistentes já apresentadas não voltam continuamente. O erro continua sinalizado na tarefa.
- Aplicado contorno externo discreto ao texto. A fórmula de transparência existente foi preservada: no nível 50, a opacidade do texto é 0,8.
- O CSS de `content.css` foi mantido idêntico ao módulo `hud.css?raw` embutido em `content.js`. VISUAL-10A/10B e demais alterações locais foram preservadas. Nenhum código da extensão foi commitado ou integrado.

## VERIFICADO

**Chrome isolado — Chrome/159.0.8154.112:** passou o teste dedicado da barra vertical. Foram confirmados:

- movimento em repouso, duas cópias, animação linear infinita e continuidade do loop;
- fallback FalaMermo e não substituição por estado rotineiro;
- texto longo integral e prazo suficiente, fila em ordem de prioridade e comunicados consecutivos;
- expiração do erro da barra enquanto o erro permanecia ativo e sinalizado como erro no card da tarefa;
- ausência de repetição do erro persistente após atualizações, seguida do retorno automático a FalaMermo;
- abertura e ocultação dos controles contextuais ao mover o ponteiro;
- opacidade do texto em 0/25/50/75/100% igual a 1/0,9/0,8/0,7/0,6, com contorno aplicado. Capturas comparativas do Chrome isolado foram salvas em `/tmp/visual10c-rail-{0,25,50,75,100}.png`.

Também passaram `node --check content.js`, `node --check global-hud.js` e `git diff --check`.

O ensaio auxiliar mais amplo `FALAMERMO_HUD_QUICK_ONLY` não chegou às verificações da barra: sua preparação falhou aguardando o evento SMART no WebSocket do primeiro bloco. Não foram alterados testes ou arquivos do repositório para contornar essa falha; o teste dedicado acima cobriu os requisitos da VISUAL-10C.

**Recarga:** o script solicitado recarregou individualmente a extensão visual no Profile 7. O Chrome confirmou a origem `/home/Alee/Dev/FalaMermo-HUD-Visual`, invalidação do contexto anterior e reinjeção da nova versão na janela temporária. As abas temporárias foram encerradas e o processo principal do Chrome permaneceu ativo; nenhuma aba preexistente foi atualizada.

## PENDÊNCIAS

- A suíte auxiliar ampla permanece pendente pela falha de preparação SMART/WebSocket descrita acima; não bloqueou a validação dedicada da barra.
- O código da extensão segue sem commit e sem merge. Esta publicação contém somente este relatório.
