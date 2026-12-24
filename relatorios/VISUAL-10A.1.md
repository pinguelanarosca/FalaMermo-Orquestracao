# VISUAL-10A.1 — Relatório

## Estado

**Implementação e validação visual executadas na worktree `visual/hud`.** A publicação deste arquivo é o único commit autorizado no repositório de orquestração. O código da extensão permanece sem commit e sem merge.

## Diagnóstico e ajuste

A faixa retangular vinha do seletor `.fm-global-card[data-transport-cutout]` no CSS de `global-hud.js`. O renderizador substituía o fundo uniforme do card por quatro gradientes que deixavam uma janela transparente exatamente sob a linha de controles; essa janela expunha o fundo do painel hospedeiro e aparecia cinza ou branca conforme a página.

Removi o recorte de fundo e o cálculo de suas coordenadas. Mantive o `ResizeObserver` que mede “Detalhes da tarefa” e define o início proporcional dos controles. Os estilos individuais dos botões, dimensões, espaçamentos, transparência Glass, ordem e handlers foram preservados.

## Verificações no Chrome isolado

Chrome `159.0.8154.112`; extensão carregada de uma cópia isolada da worktree. O serviço Live foi simulado no ensaio; o Chrome, a extensão MV3 e a cadeia de áudio foram executados.

- Cinco categorias exercitadas: TTS manual, ditado STT, tradução, interpretação e lente. Em todas, Play iniciou a reprodução do texto da tarefa correspondente; volume −/+ alterou o ganho efetivo de `0,95` para `1,00`; velocidade chegou a `1,1×`; Pause/retomada preservou a posição e não emitiu novo pedido de síntese.
- A linha “Detalhes da tarefa” e os controles mantiveram uma única linha em HUD `320 × 260`; controles medidos com `20 px`, sem interseção. Expansão e recolhimento do card foram exercitados.
- Foram verificados repouso, hover, clique, navegação por teclado, foco discreto, abertura de Detalhes e seleção textual. Uma folha host com regras agressivas de botão/resumo não alterou os estilos dentro do Shadow DOM.
- A transparência global atualizou `--hud-control-alpha` nos níveis `0%, 25%, 50%, 75%, 100%` para `0`, `0,39`, `0,78`, `0,89`, `1`. Capturas foram feitas também sobre fundos claro (`#f8fafc`) e escuro (`#111827`).
- Comparação do rodapé confirma que o fundo agora segue continuamente o card; os três botões permanecem com bordas e superfícies Glass próprias, sem faixa retangular adicional.

### Capturas locais

As capturas foram geradas no Chrome nesta execução e ficaram em `/tmp`; não foram adicionadas ao repositório para respeitar a autorização de publicar somente o relatório.

- Comparação referência/antes/depois: `/tmp/visual10a1-comparacao-rodape.png`.
- Estado normal: `/tmp/visual10a1-chrome-6KluUc/hud-controls-rest.png`.
- HUD mínimo: `/tmp/visual10a1-chrome-6KluUc/hud-controls-320x260.png`.
- Fundos claro/escuro: `/tmp/visual10a1-chrome-6KluUc/hud-controls-light.png` e `hud-controls-dark.png`.
- Transparência: `/tmp/visual10a1-chrome-6KluUc/hud-controls-alpha-{0,25,50,75,100}.png`.

## Comandos e resultados

- `VISUAL_ROOT=/home/Alee/Dev/FalaMermo-HUD-Visual FALAMERMO_VISUAL_CONTROLS_ONLY=1 node /tmp/visual10a1/tests/controls-chrome.cjs` — **PASS** nas cinco categorias e nos controles; **PASS** em isolamento de CSS host, estados de interação, transparência, HUD mínimo, expansão e recolhimento.
- `node --check global-hud.js` — **PASS**.
- `git diff --check` — **PASS**.

## Recarga no Profile 7 — pendente

Executei `node /home/Alee/Dev/recarregar-falamermo-hud-visual.cjs`. O preflight abortou antes de recarregar: encontrou uma aba preexistente `FalaMermo · Opções` da extensão e recusou prosseguir para não fechá-la. A checagem só consultou os alvos do Chrome; nenhuma aba existente foi atualizada ou fechada e a extensão não foi recarregada. A recarga exclusiva no Profile 7 permanece **NÃO VERIFICADA**.

Para concluir a recarga sem tocar em abas preexistentes, é necessário fechar essa aba de Opções no Profile 7 e executar novamente o script original.

## Preservação

Não alterei outros componentes nem o motor STT/TTS. Nenhuma alteração local anterior foi descartada. Não foi feito commit do código da extensão, merge ou atualização de abas existentes.