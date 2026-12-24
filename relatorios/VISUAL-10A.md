# VISUAL-10A | Reformulação dos cards do HUD

A intervenção está na worktree `visual/hud`, baseada no commit `93c5022091ebade2d13bad881ad5d3eadb06139a`, com a alteração de código em `global-hud.js` sem commit. Os links privados da VISUAL-09A não forneceram conteúdo legível ao agente. Foram seguidos os requisitos escritos e os níveis do código existente, conforme autorizado.

| Requisito | Resultado e evidência |
| --- | --- |
| Prévia no cabeçalho | **VERIFICADO.** Visível no cartão recolhido e oculta no expandido. Foi exercitada a alternância por clique. |
| Conteúdo do card | **VERIFICADO.** No cenário de ditado sintético, o trecho provisório ficou em itálico, com fundo transparente e borda de 0 px. Seleção, edição registrada e cópia foram exercitadas na janela da tarefa. |
| Glass e controles de janela | **EXECUTADO.** O código de animação, identidade por tarefa, status e controles de janela foi preservado. Expansão, recolhimento e maximização na mesma aba foram verificados no Chrome. |
| Rodapé ao lado de Detalhes da tarefa | **VERIFICADO.** Em viewport de 320 × 260 px e painel de 232 px, o rodapé mediu 200 px. O espaço entre Detalhes e o primeiro botão foi de 3,25 px. Os controles mantiveram largura e altura durante os ciclos. A abertura dos detalhes foi exercitada. |
| Play/Pause | **VERIFICADO.** Botão único com triângulo e duas barras, conforme o estado. A retomada ocorreu no mesmo frame PCM da pausa (12416) e o provedor de teste registrou um único turno. |
| Volume | **VERIFICADO.** A cápsula Glass tem dois botões, − e +, e um alto-falante vetorial indicativo. A versão atual conserva os 21 níveis, em passos de 5 pontos percentuais, e trava nos limites. O teste confirmou os níveis no registro e no ganho do player. |
| Velocidade | **VERIFICADO.** Botão único com chevrons fixos e multiplicador. Os 16 níveis de 0,5× a 2,0×, com passo de 0,1×, foram conferidos no indicador, no registro e no player, inclusive a volta de 2,0× para 0,5×. |
| Controles redundantes | **VERIFICADO.** O cartão de narração ficou sem setas de avanço e retrocesso, Stop e sliders. As setas da barra global permaneceram presentes. O ditado sem narração não exibiu indicadores de áudio. |

## Evidências e testes

- Chrome 159.0.8154.112 em perfil descartável, com extensão MV3 e comandos reais entre o HUD, o service worker e o player AudioWorklet. O provedor Live foi substituído por uma fixture PCM sintética. O texto exibido nas capturas também é sintético.
- Pares comparativos disponíveis nos artefatos da execução entregues no chat: `antes-rodape-desktop.png` e `depois-rodape-desktop.png`, `antes-rodape-minimo.png` e `depois-rodape-minimo.png`. As medidas e os ciclos estão em `rodape-resultados.json`.
- `node --check global-hud.js` e `git diff --check` passaram.
- `global-hud-view.test.cjs`, executada com o carregador CommonJS local, registrou 45 testes aprovados e uma falha na base e na worktree. A falha de Play/Pause na barra global já existia e ficou fora do escopo.

## Ajuste pontual da cápsula

- **EXECUTADO.** O volume passou a usar uma cápsula Glass com −, alto-falante vetorial e +. O ícone é indicativo. O rodapé deixou de exibir segmentos, porcentagem e slider de volume. O desenho e os comandos de Play/Pause e velocidade foram preservados.
- **VERIFICADO.** No Chrome 159.0.8154.112, com perfil isolado e PCM sintético, foram exercitados 20 decréscimos e 20 acréscimos. Os botões respeitaram os limites inferior e superior sem reiniciar o ciclo. Cliques no alto-falante conservaram o volume.
- **VERIFICADO.** Em viewport de 320 × 260 px, os controles e a linha Detalhes da tarefa mediram 22 px de altura, ante 30 px da versão anterior. O rodapé permaneceu em uma linha. O ensaio também confirmou novamente o ciclo completo de velocidade e a retomada no frame PCM 12416.
- **Evidências do ajuste.** Os pares locais são `antes-capsula-minimo.png` e `depois-capsula-minimo.png`, `antes-capsula-desktop.png` e `depois-capsula-desktop.png`. As medidas e os estados observados constam em `capsula-resultados.json`.
- **Testes.** `node --check global-hud.js` e `git diff --check` passaram. A suíte unitária registrou 45 aprovações e a mesma falha preexistente de Play/Pause global.

## Correção da transparência dos controles

- **EXECUTADO.** Os fundos de Play/Pause, volume e velocidade passaram a usar a cor de elementos e o alfa de controle da barra vertical. O realce dos botões da cápsula também acompanha o alfa. O ajuste afeta apenas os controles do rodapé.
- **VERIFICADO.** No Chrome 159.0.8154.112 em perfil isolado, o controle existente de transparência dos elementos atualizou os três fundos sem recarregar a aba. Os valores 0, 50 e 100 produziram alfas calculados de 0, 0,78 e 1, iguais aos da barra vertical, tanto no card quanto na janela maximizada. No nível 50, a versão anterior usava alfa 0,60 no card e 0,78 na barra.
- **VERIFICADO.** A comparação de estilos no Chrome confirmou as mesmas dimensões, margens, preenchimentos internos, bordas, cores de primeiro plano e conteúdo dos controles. O teste repetiu os 40 passos de volume, os limites, o clique inerte no ícone, o ciclo de velocidade e a retomada de áudio.
- **Evidências.** Os arquivos locais `depois-transparencia-0.png`, `depois-transparencia-50.png` e `depois-transparencia-100.png` registram o card. Os arquivos `depois-maximizado-0.png`, `depois-maximizado-50.png` e `depois-maximizado-100.png` registram a janela da tarefa. As leituras de estilos estão em `antes-transparencia.json` e `depois-transparencia.json`.
- **Testes.** `node --check global-hud.js` e `git diff --check` passaram. A suíte unitária teve 45 aprovações e manteve a falha preexistente de Play/Pause global.

## Refinamento final

- **EXECUTADO.** Play/Pause, volume e velocidade passaram de 22 px para 16 px, com raio de 4 px e preenchimento vertical zero. As larguras continuam em 20, 40 e 36 px. A cápsula conserva o alto-falante, e os ícones e comandos de reprodução e velocidade foram mantidos.
- **Causa confirmada.** Os botões já usavam o alfa da barra, mas o fundo do card ativo, com alfa 0,80 no nível intermediário, era pintado abaixo deles. A composição somava as duas camadas visualmente. O fundo do card agora é pintado ao redor do transporte, com uma abertura do tamanho do rodapé de controles. Os botões usam a mesma cor de elementos, o mesmo alfa, a mesma borda e as mesmas sombras de base da barra. O realce dos botões de volume não acrescenta outra camada de fundo.
- **VERIFICADO.** No Chrome 159.0.8154.112 isolado, em fundos claro e escuro, as posições 0%, 25%, 50%, 75% e 100% resultaram em alfas de fundo 0, 0,39, 0,78, 0,89 e 1, com fundo, borda e sombras de base iguais aos da barra. A transparência estrutural independente ainda mantém os valores próprios do painel e da barra. Com o seletor estrutural em 50, foram 0,49 e 0,44, respectivamente. Isso pode produzir diferenças de pixel conforme a página, mesmo com o material do botão equivalente.
- **VERIFICADO.** Em viewport de 320 × 260 px, os três controles ficaram na mesma linha de 16 px de Detalhes da tarefa, com intervalo de 3,25 px entre o rótulo e o primeiro botão. A abertura dos detalhes conservou o alinhamento. A regressão confirmou 40 ajustes de volume, limites, o ciclo completo de velocidade e retomada sem reiniciar o áudio. No ensaio de navegação, o fechamento de Detalhes após a abertura no viewport mínimo foi conferido após ampliar o viewport.
- **Evidências.** As capturas locais `antes-claro-*.png`, `depois-claro-*.png`, `antes-escuro-*.png` e `depois-escuro-*.png` cobrem os cinco níveis. A captura `depois-minimo.png` registra o viewport mínimo. As leituras estão nos arquivos `antes-geometria-transparencia.json` e `depois-geometria-transparencia.json`.
- **VERIFICADO.** A checagem de sintaxe e `git diff --check` passaram. A suíte unitária teve 45 aprovações e a mesma falha preexistente de Play/Pause global.
- **EXECUTADO E VERIFICADO.** O script solicitado recarregou somente a extensão visual descompactada no Profile 7. A identidade e a origem da instalação foram confirmadas antes da recarga. A reinjeção e a correspondência dos scripts com o disco foram verificadas em uma aba temporária, encerrada ao fim. As abas já abertas não foram atualizadas pelo procedimento.

## Limites

**NÃO VERIFICADO** o cotejo visual com a referência privada, o uso com provedor externo, microfone físico ou instalação de produção. A base oficial conservou o commit, a branch e as alterações concorrentes durante a intervenção. A extensão oficial de produção não foi recarregada nem reinstalada nesta intervenção. O código da extensão visual ficou sem commit e sem merge.

## Ajuste de 18 px e alinhamento

- **EXECUTADO.** Play/Pause, volume e velocidade passaram de 16 para 18 px de altura. A linha acompanha os controles, e o rótulo Detalhes da tarefa usa alinhamento flexível centralizado, sem padding ou margem de deslocamento. As larguras de 20, 40 e 36 px e o raio de 4 px foram mantidos.
- **VERIFICADO.** No Chrome 159.0.8154.112 isolado, em 320 × 260 px, o rótulo e os controles compartilharam os mesmos limites verticais e ficaram separados por 4,84 px na horizontal. A abertura dos detalhes preservou o alinhamento. O fechamento por clique no cenário automatizado não foi confirmado. A comparação em cinco níveis sobre fundos claros e escuros voltou a confirmar a transparência. Play/Pause, retomada, 40 ajustes de volume e o ciclo de 16 velocidades passaram no ensaio focal.
- **Evidência local.** Captura `depois-minimo.png` e medidas em `depois-geometria-transparencia.json`.
- **VERIFICADO.** Sintaxe e `git diff --check` passaram. A recarga pelo script solicitado atingiu somente a extensão visual no Profile 7. O Chrome reinjetou os arquivos em uma aba temporária, encerrada ao fim. As abas existentes não foram atualizadas.

## Rodapé de 20 px e indicador de cinco barras

- **EXECUTADO.** Os três controles passaram a 20 px, com as mesmas larguras, formato Glass e quatro pixels livres após a divisória. Detalhes da tarefa permanece centralizado. As cinco barras da cápsula são alinhadas pela base, têm alturas fixas e acendem progressivamente a cada 20 pontos percentuais. O visor não exibe porcentagem. Os botões mantêm passos de cinco pontos percentuais e os limites existentes. Foi restaurada a altura de 14 px do ícone de tipo da tarefa, cuja regra havia recebido por engano a variável do rodapé na etapa anterior.
- **VERIFICADO.** Chrome 159.0.8154.112 isolado, com viewport de 320 × 260 px, confirmou uma linha sem sobreposição e o afastamento da divisória. Os cinco níveis de transparência foram conferidos sobre fundos claro e escuro. Os 40 ajustes de volume confirmaram atualização das barras com o estado do player, inclusive nenhuma barra em 0% e cinco em 100%. Clique no indicador foi inerte. Play/Pause, retomada e as 16 velocidades passaram. Evidências locais em `depois-minimo.png` e `depois-geometria-transparencia.json`.
- **VERIFICADO.** O script recarregou exclusivamente a extensão visual no Profile 7. A reinjeção foi verificada em aba temporária, encerrada ao fim. As abas existentes não foram atualizadas. O código da extensão ficou sem commit e sem merge.

## Larguras proporcionais do rodapé

- **EXECUTADO.** Play/Pause, volume e velocidade dividem o espaço disponível na proporção de suas larguras anteriores (20:40:36), mantendo 4 px após Detalhes da tarefa e os espaçamentos entre controles. Os botões da cápsula crescem mantendo o indicador centralizado. A altura de 20 px e as dimensões do HUD foram preservadas.
- **VERIFICADO.** No Chrome 159.0.8154.112 isolado, em viewport de 320 × 260, as larguras medidas foram 20,17, 40,36 e 36,31 px. O rodapé permaneceu em uma linha, sem sobreposição. No HUD mais largo do ensaio, foram 76,84, 153,69 e 138,31 px. Os cinco níveis de transparência foram conferidos em fundos claro e escuro. Play/Pause, retomada, 40 passos de volume e as 16 velocidades passaram. Evidências locais em `depois-minimo.png`, `depois-claro-50.png` e `depois-geometria-transparencia.json`.
- **VERIFICADO.** Foi recarregada somente a extensão visual no Profile 7. A reinjeção foi confirmada em aba temporária, encerrada ao fim. As abas existentes não foram atualizadas. O código da extensão ficou sem commit e sem merge.
