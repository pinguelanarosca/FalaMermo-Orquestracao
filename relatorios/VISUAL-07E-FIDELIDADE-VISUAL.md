# VISUAL-07E | Fidelidade visual do HUD

**VERIFICADO** no Chrome 159 em perfil isolado. A renderização do HUD agora preserva as cinco identidades visuais, reage ao PCM de Ditado e Narração e acelera Lens, Intérprete e Tradutor durante o processamento.

## Causas e correções

- **Moldura azul do Intérprete.** O classificador de molduras incluía `source: "interpretation"` em Narração. O adaptador do Canvas classificava a mesma origem como Intérprete. O classificador passou a resolver a origem semântica antes do tipo operacional `TTS` e passou a atender também o adaptador. O Tradutor recebia moldura neutra pela mesma divergência. Nas Opções, a variante de interpretação da seleção também tinha uma regra azul própria. Ela passou a usar a identidade do Intérprete.
- **Escala e sobreposição.** A prévia original apresenta a galeria em áreas de arte de 126 px. O HUD expandido destinava apenas 22 px ao Canvas e multiplicava a opacidade do cartão recolhido por um segundo fator. O palco expandido passou a 104 px na janela de referência do ensaio. O cartão recolhido usa a opacidade da própria variante. O Canvas usa o tamanho CSS de layout e o backing store acompanha o DPR até 2. A margem interna se mantém nas variantes horizontal e vertical. Uma escala centrada acomoda picos de voz sem mudar a forma relativa das camadas.
- **Movimento.** A barra sem tarefa ocultava a animação. Agora ela conserva um standby de baixa velocidade. Quadros visíveis compartilham um agendador com cadências de até 15 fps em standby e 30 fps em execução. O relógio suspende trabalho em aba oculta e respeita a preferência de movimento reduzido.
- **Áudio e processamento.** Ditado e Narração continuam a consumir RMS efêmero derivado do PCM pelos caminhos existentes. Captura interrompida e reprodução pausada retornam ao standby. Amostras vencidas deixam o nível em zero. Lens, Intérprete e Tradutor aceleram em processamento e mantêm sua própria cor, inclusive quando o resultado é narrado. Na barra curta, os controles funcionais cabem a 340 px de altura. A 260 px ficam acessíveis por rolagem.

| Identidade | Cor base verificada |
| --- | --- |
| Ditado | `#20DF85` |
| Narração | `#268CE6` |
| Lens | `#F58C26` |
| Intérprete | `#AD50E6` |
| Tradutor | `#19D4E5` |

## Validação por renderização

O ensaio abriu o HTML original e a extensão completa no navegador. A comparação das capturas e dos pixels observou os filamentos e partículas do Ditado, as fitas da Narração, a malha e varredura do Lens, as interseções luminosas do Intérprete e as duas famílias de ondas e caracteres do Tradutor. Foram verificadas composição, luminosidade, margens, moldura e ícones no HUD. O ensaio também cobriu as vistas flutuante, dedicada e de Opções, além do player do Popup.

- **Standby.** A barra sem tarefa passou de nenhum quadro de animação para 9 quadros de pixels distintos em 9 amostras. Cada cartão em standby produziu 12 quadros distintos em 12 amostras. No recorte de pixels visíveis, a menor margem interna no conjunto medido foi de aproximadamente 3,4%.
- **Processamento.** Em pares de Canvases de dimensões iguais com a mesma fase inicial, a variação normalizada de pixels aumentou 5,29× no Lens, 4,43× no Intérprete e 4,76× no Tradutor. A métrica compara movimento visual na janela do ensaio.
- **Áudio.** Com PCM sintético nos worklets reais, o RMS passou de aproximadamente 0,071 para 0,495 nos dois fluxos. A extensão vertical da arte passou de 27% para 47% no cartão de Ditado e de 30% para 62% no cartão de Narração. Na barra vertical, a extensão transversal passou de 25% para 48% no Ditado e de 32% para 45% na Narração. A amostra de Ditado expirou a zero, e a pausa de Narração interrompeu as atualizações de nível.
- **DPR e ciclo de vida.** A área de 550×78 px na vista flutuante redimensionada usou 1.100×156 pixels a DPR 2. A animação manteve um único quadro em aba oculta e com movimento reduzido. Os quadros voltaram a evoluir ao restaurar as condições de exibição.

## Regressões e limites

- **145/145** testes Node no recorte do HUD, STT distribuído, protocolo Live, player PCM, schema e produtor da trilha.
- **7/7** grupos do ensaio visual no Chrome e **4/4** na regressão da barra.
- **21/21** verificações de infraestrutura da trilha no Chrome e **24/24** verificações integradas de motor e observabilidade com provedor simulado. O STT concluiu com confirmação do editor em ambos os modos. O TTS atingiu reprodução nos dois modos. A Central consultou os eventos e exportou os seis ZIPs do ensaio.
- Os arquivos amostrados do motor, dos worklets, do registro de tarefas, do manifesto e da trilha tiveram hashes idênticos antes e depois. A execução usou perfis descartáveis e dados sintéticos. O código oficial ficou na árvore de trabalho sem commit.

**NÃO VERIFICADO** com microfone físico, saída acústica, Gemini externo ou perfil pessoal.
