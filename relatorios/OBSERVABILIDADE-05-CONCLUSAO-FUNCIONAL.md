# Observabilidade 01.5 | Conclusão funcional

**Status: VERIFICADO em ambiente isolado.** O percurso focal atende aos quatro critérios da execução 01.5. Os volumes contêm os registros retidos no recorte e indicam os limites de cobertura. Uso local controlado validado no cenário descrito.

## Correções

- **Contrato do protocolo.** A validação aceitava `directionSeq` em `observed`, em desacordo com a asserção existente. O ordinal direcional ficou restrito a `sent` e `remote-observed`. Uma exceção local de `WebSocket.send()` usa `wire.frame.data.attemptSeq`, vinculada à mesma sessão, sem representar envio bem-sucedido. O recibo da trilha continua confirmando a gravação no escritor local.
- **Associação offscreen.** O documento recebeu o grant e abriu o Port. O Chrome omitiu `sender.documentId` no Port e a guarda rejeitou a origem antes da admissão. O coordenador confere a extensão, a página offscreen sem aba, a tarefa autorizada e o identificador do documento fornecido pelo Chrome ao listar os contextos ativos. O mesmo identificador vincula o grant e a abertura do Port. Uma associação ausente aparece no estado da Central e, quando a origem de controle está disponível, na trilha da tarefa.
- **Gravação no encerramento offscreen.** A saída ociosa podia fechar o documento com eventos finais ainda sem recibo. Depois do encerramento operacional, o offscreen aguarda até 500 ms pela confirmação diagnóstica usando o escritor existente. O produtor passou a debitar a quantidade real de eventos em lotes pendentes. Um lote parcial podia ocupar, pela fórmula anterior, as 128 posições de um lote inteiro e antecipar perdas no ensaio com crédito reduzido. Os limites configurados, o opt-in, o fencing e a revogação foram preservados.
- **Ensaio STT/TTS.** A resposta final do provedor simulado era síncrona dentro da chamada de fim de áudio. A fixture passou a responder assincronamente, após a transição de estado do transporte. Perfis limpos independentes exercitaram a captura sintética, os VADs reais, a arbitragem e o ACK do editor. A mudança no transporte de produção se limita à observação dos resultados de envio.

## Resultados

| Verificação | Coleta desligada | Coleta ligada |
| --- | --- | --- |
| STT e editor | Concluído, ACK na revisão 9 | Concluído, ACK na revisão 9 |
| PCM enviado por réplica | 23.040 bytes em 8 pacotes, seguidos de `activityEnd` | Mesmos bytes, pacotes, SHA-256 e fronteira em ambas as réplicas |
| VAD, arbitragem e inserção | 9 decisões VAD, 2 hipóteses finais conclusivas e seleção da réplica 1 | Mesmas decisões, pontuações, arbitragem e hash do texto final |
| TTS | `playing`, 24.000 bytes sintéticos, 0,50 s disponíveis, posição em 0,251 s | Mesmo estado, volume de PCM e avanço de posição |

A Central consultou 241 eventos STT, 151 originados no offscreen, e 17 TTS, 13 no offscreen. O percurso STT contém setup efetivo em `pt-BR` e `VERBATIM`, ordinais de protocolo, hipóteses, decisão por bloco, merge, revisão, editor e 25 referências de PCM. O TTS contém setup, eventos de síntese e player, projeção redigida de resposta e uma referência a 24.000 bytes de PCM autorizado. O recorte STT selecionado na consulta retornou 25 eventos por bloco, 23 por réplica, 22 por sessão e 3 por revisão.

| ZIP32 | Eventos no volume | Entradas PCM | Bytes do volume |
| --- | ---: | ---: | ---: |
| STT · tarefa | 241 | 25 | 486.629 |
| STT · bloco | 117 | 8 | 204.303 |
| STT · réplica | 25 | 0 | 55.128 |
| STT · sessão | 24 | 0 | 53.704 |
| STT · revisão | 5 | 0 | 16.243 |
| TTS · tarefa | 17 | 1 | 51.415 |

Os seis ZIPs passaram em CRC32, SHA-256 das entradas, conferência do manifesto, índices, referências PCM, recibos e limite de commit. Recortes podem incluir eventos de contexto além dos eventos selecionados. Canários, chaves de teste e endereços proibidos ficaram ausentes da trilha e das exportações. Remetente não autorizado foi recusado. Após revogação, uma tarefa nova de TTS produziu áudio sem ganhar produtor ou registros ao abrir a janela seguinte. Cancelamento preservou o número de arquivos e exclusão zerou o banco diagnóstico local.

## Regressão e cobertura

- **19/19** no schema e no produtor.
- **21/21** no Chrome para infraestrutura e controles, com fixture de armazenamento isolada.
- **97/97** no recorte Node de protocolo Live, STT distribuído, VAD, player PCM e ciclo offscreen, em cópia com escopo CommonJS.
- **24/24** verificações focais no Chrome com a extensão completa, 4 no perfil desligado e 20 no ligado. **6/6** ZIPs verificados em leitura independente.

Os volumes declaram cobertura parcial. No STT, o exportador registrou três marcações de `context-lost` e duas de `storage-pressure` nas origens de conteúdo e background. Uma faixa identificou três sequências e as demais indicações mantiveram extensão indeterminada. No TTS, o volume contém a redação do canário e indisponibilidades explícitas de metadados, sem registro de lacuna de sequência no volume verificado. Os frames são projeções do protocolo e o PCM aparece segundo a autorização e o recorte.

**NÃO VERIFICADO** no Gemini real, no perfil ou na instalação ativa, na saída acústica, em MV3 sob carga prolongada, na quota física e no desempenho sustentado. Os perfis descartáveis foram removidos ao término.
