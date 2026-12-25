# VISUAL-10E — Laboratório de animações do HUD

**EXECUTADO** — O pacote FalaMermo Glass Laboratório Animações foi integrado à worktree visual. As Opções oferecem seleção da tarefa e da superfície, catálogo com filtro por coleção e tipo, prévia, cor, intensidade, salvamento por combinação e restauração dos padrões. A prévia também oferece simulação de atividade, pausa, texto de exemplo, área segura, comparação entre superfícies e exportação do código. O explorador original, com suas galerias, dimensões e extração múltipla, é carregado sob demanda dentro das Opções. As preferências do HUD são salvas nos controles nativos.

Os 140 desenhos das 28 famílias vieram do App.tsx do pacote, com remoção dos tipos TypeScript. Tradução F usa o módulo Matrix original. A adaptação usa as dimensões reais do canvas e a área segura do laboratório, com orientação vertical quando aplicável. A ponte de preferências repassa somente os campos visuais normalizados e aplica alterações sem recarregar a página. No HUD, o canvas de um card expandido fica dentro do conteúdo textual, separado dos Detalhes. A montagem de prévias e a animação regular respeitam visibilidade, pausa e movimento reduzido. O renderizador anterior serve ao standby. Captura, síntese e transcrição não foram modificadas.

| Categoria | Card expandido | Card recolhido | Barra vertical | Cor |
| --- | --- | --- | --- | --- |
| Ditado | Narração B | Ditado A | Narração B | #63DF20 |
| Narração | Narração A | Ditado A | Ditado A | #008AFF |
| Tradução | Tradução F | Tradução F | Tradução F | #25FDFF |
| Intérprete | Intérprete A | Intérprete A | Intérprete A | #8000D3 |
| Lens | Lens C | Lens C | Lens C | #F58C26 |

**VERIFICADO** — Chrome isolado 159.0.8154.112 com extensão copiada e estados de tarefa injetados no ensaio. Todos os 140 renderizadores executaram nas três superfícies, totalizando 420 execuções sem exceção. O HUD apresentou o renderizador e a cor esperados nas 15 combinações. O teste mediu as dimensões e o confinamento do canvas. Abrir Detalhes preservou as dimensões da animação do card expandido. Nas Opções, o teste confirmou os filtros, a personalização de apenas um campo da matriz de 15 combinações, a persistência em nova abertura, a aplicação ao HUD e a restauração de fábrica aplicada ao HUD. O explorador original abriu sob demanda, mostrou os 140 canvases da vista Dimensões e foi desmontado ao fechar.

Checagens de sintaxe JavaScript e `git diff --check` passaram. Ensaio direcionado `VISUAL_ROOT=/home/Alee/Dev/FalaMermo-HUD-Visual FALAMERMO_VISUAL10C_RAIL_ONLY=1 node /tmp/visual10e-check-aLJNhE/controls-chrome.cjs` saiu com código 0. O ensaio não mediu consumo em sessão prolongada nem julgou individualmente a aparência de todos os quadros. Não usou serviços STT/TTS reais ou testes de intervenções homologadas. A comparação gráfica completa em uso real fica para homologação.

**RECARREGADO** — O script original teve um timeout inicial e passou na segunda tentativa. Confirmou o Profile 7, a extensão visual da worktree e a reinjeção de content.js e global-hud.js com o mesmo conteúdo do disco. Atualizou somente a aba temporária, encerrada ao final.

**PUBLICADO** — Apenas este relatório no repositório de orquestração. Código da extensão sem commit ou merge.
