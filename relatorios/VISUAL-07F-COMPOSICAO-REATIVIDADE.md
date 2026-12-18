# VISUAL-07F | Composição e reatividade

**EXECUTADO** em 18 de dezembro de 2026 na árvore oficial da extensão, com checkpoint seletivo verificado por SHA-256. A distribuição ficou intacta. Nenhum commit do código da extensão foi criado.

## Diagnóstico e correção

- O palco expandido ocupava espaço em fluxo. O Canvas agora é o fundo absoluto de todo o cartão, com recorte interno e sem interceptar ponteiros. A barra também perdeu a linha decorativa lateral. Filamentos, fitas e interseções foram redistribuídos para as superfícies estreitas, com composição vertical na barra. A malha e os focos ópticos do Lens e as duas regiões com caracteres do Tradutor foram preservados.
- O PCM de Lens, Intérprete e Tradutor chegava pelo canal de reprodução, mas o adaptador procurava amostras pela identidade visual. Agora ele seleciona PCM pelo fluxo de captura ou reprodução, com nível efêmero associado ao ID da tarefa e ao ID da reprodução quando aplicável. O Ditado usa os blocos existentes do microfone e Narração, Lens, Intérprete e Tradutor usam o nível do PCM entregue pelo player. Lens, Intérprete e Tradutor também ganham velocidade durante o processamento sem áudio.
- Uma curva logarítmica e tempos distintos de ataque e decaimento atuam apenas na animação. A barra desmonta o Canvas quando não há tarefa em execução. Cartões inativos mantêm movimento residual.
- Os arquivos conferidos do motor, dos worklets, do registro de tarefas, do manifesto e da observabilidade conservaram seus hashes. A mudança reutiliza o canal com limite de 20 Hz por tarefa, sem nova captura, contexto de áudio, cópia de PCM ou persistência de amplitudes. As preferências e os dados do perfil em uso não foram alterados.

## Validação focal

**VERIFICADO** no Chrome 159.0.8154.58. A extensão foi carregada diretamente da árvore oficial no ensaio final com um perfil técnico descartável. O ensaio de comparação usou os arquivos anteriores do checkpoint. O Ditado recebeu uma fonte sintética pelo worklet de captura. Os outros quatro casos receberam PCM sintético pelo player offscreen e pelo worklet de reprodução. Os testes exercitaram as mensagens da extensão, o adaptador e o Canvas. Os estados necessários foram preparados no registro de tarefas do ensaio.

Antes da alteração, Lens, Intérprete e Tradutor recebiam RMS no canal de reprodução, mas o nível visual permanecia zero. Depois, as cinco identidades receberam RMS de cerca de 0,020 e 0,339 nos trechos de amplitude baixa e alta. A tabela mostra a extensão transversal média dos pixels da arte nas amostras baixa e alta. A coluna de altura compara a geometria expandida anterior com a atual.

| Função | Altura expandida antes → depois | Arte expandida | Arte recolhida | Arte na barra |
| --- | ---: | ---: | ---: | ---: |
| Ditado | 217 → 150 px | 40% → 58% | 48% → 66% | 46% → 67% |
| Narração | 286 → 219 px | 35% → 64% | 47% → 70% | 48% → 71% |
| Lens | 286 → 219 px | 54% → 68% | 56% → 74% | 55% → 71% |
| Intérprete | 286 → 219 px | 42% → 63% | 46% → 69% | 45% → 66% |
| Tradutor | 286 → 219 px | 41% → 62% | 51% → 69% | 44% → 65% |

- O fundo absoluto manteve a altura dos cartões ao ser ocultado e os botões de recolher continuaram recebendo o clique em seu centro. As capturas locais permitem conferir legibilidade, caracteres do Tradutor, malha do Lens e margens. A margem mínima observada ao limiar de alfa adotado foi de 3 px nas amostras altas avaliadas.
- O HUD iniciou e terminou sem Canvas. As pausas de reprodução interromperam as atualizações e zeraram o nível no adaptador. No Ditado, a suspensão da fonte e a expiração zeraram o nível. A inspeção do canal constatou rejeição de envio indevido a partir de uma aba e o nível de um trabalho não apareceu no cartão de outro. A maior taxa média observada por tarefa foi de 12,7 atualizações por segundo.
- Node registrou 88/88 em testes focais de HUD, PCM, schema e produtor da trilha. O comando direto encontrou a configuração ESM do diretório ancestral. A execução final saiu com código 0 em uma cópia técnica dos mesmos arquivos fora desse ancestral. Os testes de HUD foram ajustados para o Canvas absoluto. A sintaxe dos scripts alterados e a equivalência entre o CSS em arquivo e o CSS incorporado foram conferidas.

## Limites e recarga

**NÃO VERIFICADO** com microfone físico, saída acústica, Gemini externo ou no perfil pessoal aberto. O caminho da instalação existente coincide com a árvore oficial. A sessão não permitiu confirmar ausência de tarefa ou coleta pendente no perfil em uso. Por isso a instalação existente não foi recarregada. A recarga manual no mesmo perfil continua pendente e deve ocorrer com as tarefas e a coleta encerradas.
