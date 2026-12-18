# VISUAL-07G | Sensibilidade e volume visual

**EXECUTADO** em 18 de dezembro de 2026 na árvore oficial da extensão, com checkpoint seletivo. A alteração abrange o desenho do Canvas, o adaptador de níveis, os textos dos cartões e o encaminhamento dos avisos do HUD.

## Reatividade e composição

A curva anterior separava pouco os níveis baixos nas animações de reprodução. A curva atual dá mais ganho nessa faixa e comprime os picos. O ataque do envelope visual usa 26 ms e o decaimento usa 98 ms como constantes de suavização. O Ditado também aproveita o RMS disponível enquanto a fala ainda não foi confirmada pelo detector. O motor, a detecção de voz, o PCM, o volume do player e o limite de IPC ficaram intactos.

Os cartões expandidos mantêm o Canvas absoluto atrás do conteúdo. Nas superfícies compactas, as camadas foram distribuídas para preencher a área transversal com fitas, filamentos, interseções e malha óptica. Os caracteres do Tradutor continuam presentes. A translucidez adicional é aplicada apenas ao Canvas dos cartões recolhidos. Os principais textos dos cartões receberam 1 px e o cabeçalho conserva os botões na mesma linha.

## Avisos operacionais

Os avisos que saíam acima da barra passaram para o indicador vertical, incluindo arquivamento automático, conflitos de microfone, recuperação de captura, falhas de comandos e espera pela confirmação de parada. Erros aparecem antes de alertas e pendências, seguidos por mensagens rotineiras. Mensagens de mesmo conteúdo aparecem uma vez. A barra volta ao estado operacional após resolução ou expiração. O texto completo está disponível na rolagem automática, na leitura manual por clique ou teclado e no anúncio acessível. Os diálogos e confirmações operacionais indispensáveis continuam no fluxo de origem.

## Verificação focal

**VERIFICADO** no Chrome 159.0.8154.58. A comparação anterior usou os arquivos do checkpoint. O ensaio final carregou a árvore oficial em um runtime técnico descartável. O sinal sintético entrou pelos worklets de captura e reprodução, chegou aos três Canvases pelo IPC existente, com a associação de tarefa validada no registro. O ensaio usou RMS aproximados de 0,0071, 0,0141 e 0,0247 na faixa baixa, picos próximos de 0,134 e 0,283, silêncio e retomada. O movimento autônomo foi congelado no ensaio de contraste e reativado na medição temporal. RMS mede intensidade.

Índice de variação entre níveis baixos, calculado pela distância de alfa entre faixas transversais e normalizado pelo alfa dos dois quadros. Os valores comparam antes e depois.

| Função | Cartão expandido | Cartão recolhido | HUD |
| --- | ---: | ---: | ---: |
| Ditado | 3,9 → 5,3 | 3,8 → 4,7 | 3,8 → 4,5 |
| Narração | 2,8 → 6,8 | 2,7 → 3,2 | 2,6 → 3,4 |
| Lens | 2,8 → 6,3 | 2,0 → 5,6 | 1,7 → 5,1 |
| Intérprete | 2,5 → 5,4 | 2,6 → 3,8 | 2,6 → 3,8 |
| Tradutor | 1,9 → 4,3 | 2,3 → 3,2 | 2,4 → 3,2 |

- As cinco funções apresentaram mudanças de pixels entre níveis baixos, picos e pausas nas três superfícies. O índice entre níveis baixos aumentou nas 15 combinações. Os ganhos mais fortes apareceram no fundo expandido da Narração e nas três superfícies do Lens.
- Na janela de 390 × 600, a faixa de alturas dos cartões recolhidos passou de 43–63 px para 43 px no conjunto medido. Ocultar o Canvas não mudou a altura e o centro dos botões continuou acionável. O pico médio de alfa composto dos fundos recolhidos caiu 30%. A menor margem observada foi de 2 px no limiar adotado.
- O HUD começou e terminou sem arte. O maior fluxo médio observado no receptor foi de 12,9 amostras por segundo. A pausa parou as atualizações de reprodução. O ensaio confirmou ausência de compartilhamento indevido de nível entre as tarefas exercitadas.
- O cenário de avisos arquivou uma tarefa no armazenamento real da extensão de teste e releu seu texto no arquivo persistente. Confirmou prioridade, deduplicação, acesso ao fim da leitura manual, ausência de sobreposição de controles em 390 × 600 e 360 × 280 e retorno a “Pronto” após resolução e expiração. O cenário terminou sem pop-up acima do HUD.
- A regressão focal Node passou em 88 de 88 casos de HUD, player PCM, schema e produtor da trilha. A sintaxe dos arquivos alterados e a equivalência do CSS externo com o CSS incorporado foram conferidas. Os hashes verificados do motor, worklets, registro de tarefas, manifesto, observabilidade e distribuição permaneceram iguais. A extensão descompactada dispensa build. O código oficial ficou sem commit.

## Complementos da especificação atualizada

**EXECUTADO** na mesma árvore oficial, com um segundo checkpoint seletivo dos três arquivos alterados. Os controles da barra se recolhem quando o ponteiro sai e não há foco de teclado ou interação. Voltam por hover, teclado ou toque e permanecem disponíveis durante menus e arraste. No repouso, o indicador usa a extensão útil da barra. O Canvas conserva a geometria e usa a barra inteira. Os controles ocultos ficam inertes e o HUD ocioso continua sem Canvas.

Nos cinco tipos de cartão recolhido, o ícone e a cor identificam a tarefa. O nome continua disponível para tecnologia assistiva e no tooltip do ícone. Estado e controles foram preservados. Os cartões expandidos conservam os rótulos.

**VERIFICADO** nesta rodada no Chrome 159.0.8154.112. Em 675 × 680, a barra manteve 46 × 551 px e o indicador passou de 104 px com controles visíveis para 533 px em repouso. A alternância também preservou a geometria em 360 × 280. Foram exercitados hover, cliques, Tab, Enter, menus, arraste e toque. O texto de aviso permaneceu íntegro na alternância, a rolagem manual alcançou o fim e o aviso de arquivamento foi exibido dentro da barra após a persistência do registro. As cinco prévias ganharam espaço, entre 46 e 88 px no conjunto medido.

A regressão de áudio repetiu captura e quatro reproduções com PCM sintético de amplitudes próximas, pico, silêncio e retomada, nos cartões expandidos, recolhidos e no HUD. A fase foi fixada para medir a resposta ao nível e liberada para observar o decaimento. A fixture técnica expôs o player offscreen apenas na cópia de teste. A maior taxa média medida no receptor foi de 13,4 amostras por segundo. O código do player, os worklets, o motor e a observabilidade da árvore oficial conservaram seus hashes. A regressão focal atual passou em 88 de 88 testes Node. O código oficial ficou sem commit.

## Limites e recarga

**NÃO VERIFICADO** com fala física, saída acústica, provedor externo ou no perfil pessoal aberto. O caminho da instalação existente coincide com a árvore oficial. A sessão não permitiu confirmar que as tarefas e a coleta do perfil em uso estavam encerradas. A recarga manual no mesmo perfil continua pendente e deve ocorrer depois de encerrar tarefas e coleta.
