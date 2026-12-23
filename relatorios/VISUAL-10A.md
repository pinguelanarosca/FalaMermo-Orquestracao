# VISUAL-10A | Reformulação dos cards do HUD

A intervenção está na worktree `visual/hud`, baseada no commit `93c5022091ebade2d13bad881ad5d3eadb06139a`, com a alteração de código em `global-hud.js` sem commit. Os links privados da VISUAL-09A não forneceram conteúdo legível ao agente. Foram seguidos os requisitos escritos e os níveis do código existente, conforme autorizado.

| Requisito | Resultado e evidência |
| --- | --- |
| Prévia no cabeçalho | **VERIFICADO.** Visível no cartão recolhido e oculta no expandido. Foi exercitada a alternância por clique. |
| Conteúdo do card | **VERIFICADO.** No cenário de ditado sintético, o trecho provisório ficou em itálico, com fundo transparente e borda de 0 px. Seleção, edição registrada e cópia foram exercitadas na janela da tarefa. |
| Glass e controles de janela | **EXECUTADO.** O código de animação, identidade por tarefa, status e controles de janela foi preservado. Expansão, recolhimento e maximização na mesma aba foram verificados no Chrome. |
| Rodapé ao lado de Detalhes da tarefa | **VERIFICADO.** Em viewport de 320 × 260 px e painel de 232 px, o rodapé mediu 200 px. O espaço entre Detalhes e o primeiro botão foi de 3,25 px. Os controles mantiveram largura e altura durante os ciclos. A abertura dos detalhes foi exercitada. |
| Play/Pause | **VERIFICADO.** Botão único com triângulo e duas barras, conforme o estado. A retomada ocorreu no mesmo frame PCM da pausa (12416) e o provedor de teste registrou um único turno. |
| Volume | **VERIFICADO.** Botão único com seleção cíclica entre 0% e 100%, em passos de 5 pontos percentuais. Os 21 níveis foram conferidos no indicador, no registro e no ganho do player. |
| Velocidade | **VERIFICADO.** Botão único com chevrons fixos e multiplicador. Os 16 níveis de 0,5× a 2,0×, com passo de 0,1×, foram conferidos no indicador, no registro e no player, inclusive a volta de 2,0× para 0,5×. |
| Controles redundantes | **VERIFICADO.** O cartão de narração ficou sem setas de avanço e retrocesso, Stop e sliders. As setas da barra global permaneceram presentes. O ditado sem narração não exibiu indicadores de áudio. |

## Evidências e testes

- Chrome 159.0.8154.112 em perfil descartável, com extensão MV3 e comandos reais entre o HUD, o service worker e o player AudioWorklet. O provedor Live foi substituído por uma fixture PCM sintética. O texto exibido nas capturas também é sintético.
- Pares comparativos disponíveis nos artefatos da execução entregues no chat: `antes-rodape-desktop.png` e `depois-rodape-desktop.png`, `antes-rodape-minimo.png` e `depois-rodape-minimo.png`. As medidas e os ciclos estão em `rodape-resultados.json`.
- `node --check global-hud.js` e `git diff --check` passaram.
- `global-hud-view.test.cjs`, executada com o carregador CommonJS local, registrou 45 testes aprovados e uma falha na base e na worktree. A falha de Play/Pause na barra global já existia e ficou fora do escopo.

## Limites

**NÃO VERIFICADO** o cotejo visual com a referência privada, o uso com provedor externo, microfone físico ou instalação de produção. A base oficial conservou o commit, a branch e as alterações concorrentes durante a intervenção. Não houve integração nem recarga ou reinstalação da extensão de produção.
