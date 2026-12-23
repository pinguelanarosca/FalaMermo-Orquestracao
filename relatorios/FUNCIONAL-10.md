# FUNCIONAL-10 | Integridade textual e recuperação de blocos expirados

**EXECUTADO e VERIFICADO em ambiente controlado.** O ditado distribuído passa a submeter hipóteses elegíveis ao Decision mesmo após a expiração. A extensão também pode concluir o processamento de respostas que já tinham chegado ao WebSocket quando o prazo venceu. A causa da incidência elevada de timeouts na coleta real continua **NÃO VERIFICADA**.

## Diagnóstico

A especificação registra 102 blocos, 67 aceitos e 35 expirados. Destes, 14 tinham hipóteses e 21 ficaram sem candidata textual. No bloco 38, as duas réplicas tinham hipóteses e nenhuma chegou ao Decision. Os 54 volumes da trilha não foram localizados. Os números e os eventos da coleta são evidência fornecida pelo solicitante. A execução reproduziu o mecanismo com cenários sintéticos, sem reproduzir integralmente a trilha.

| Situação | Resultado |
| --- | --- |
| Hipótese disponível sem confirmação do fim do bloco | **VERIFICADO.** Na versão inicial, a arbitragem aceitava resposta conclusiva ou, após a expiração, texto final pós-envio sem hipótese pendente. Duas hipóteses idênticas podiam expirar juntas sem consulta ao Decision. |
| Confirmação já recebida e aguardando decodificação | **VERIFICADO.** O navegador podia entregar o frame dentro do prazo, enquanto a fila de leitura de Blob ainda o aguardava. O temporizador encerrava a réplica e a fila descartava o frame quando retomava. O ensaio separou chegada, leitura e processamento. |
| Conclusão recebida perto do prazo | **VERIFICADO.** O timeout podia fechar a réplica durante a janela de drenagem terminal que o próprio cliente havia iniciado. O caso foi reproduzido com relógio controlado. |
| Bloco sem reconhecimento recuperável | **VERIFICADO em simulação.** Nenhuma candidata é enviada ao Decision. O bloco fica explícito como lacuna e o journal mantém o PCM para retranscrição sob demanda. **NÃO VERIFICADO** se os 21 blocos reais tiveram ausência de resposta remota, perda no transporte, descarte durante processamento ou outro fator. |

O exame seguiu a sessão Live por réplica, a persistência antes do envio, a ordem da fila de WebSocket, a fronteira de atividade e os temporizadores de drenagem e resposta. Backpressure e queda de sessão continuam distintos de CHUNK_TIMEOUT. A aceitação pelo WebSocket local só comprova o enfileiramento no cliente. As mensagens de transcrição e de conclusão podem chegar em ordem diferente. [Referência da Live API](https://aistudio.google.com/api-reference/live) · [Live Transcribe](https://aistudio.google.com/docs/live-api/live-transcribe)

## Correção e evidências

- **EXECUTADO e VERIFICADO — prazo e fila.** O prazo primário permanece inalterado. Quando já há frames pendentes no vencimento, a réplica processa somente os que tinham chegado até o limite, numa drenagem local de até 650 ms. A janela terminal existente pode concluir se já tiver sido iniciada. Eventos realmente tardios e notificações terminais repetidas não prolongam a janela. O teste de Blob confirmou a posição de chegada e os bytes de áudio enviados naquele instante.
- **EXECUTADO e VERIFICADO — elegibilidade.** Quando o bloco expira sem candidata definitiva, a última hipótese só participa se pertencer àquela réplica, ao bloco integralmente enviado e ao PCM observado na chegada. Há duas vias de qualificação para revisão. A primeira exige concordância textual exata entre réplicas. A segunda exige a mesma hipótese provisória em observações separadas, com confirmação de que pelo menos uma ocorreu depois do fim do envio. Posições fornecidas pelo provedor são verificadas. Se houver sobreposição, só se considera texto que possa ser posicionado fora do prefixo. A recuperação mantém cobertura desconhecida e requer escolha explícita do Decision. Candidatas vazias, inválidas, instáveis, obsoletas, pré-roll, caudas VERBATIM de posição duvidosa e hipóteses de réplicas interrompidas ficam fora dessa via.
- **EXECUTADO e VERIFICADO — decisão e PCM.** As cadeias e os motivos da FUNCIONAL-09 permanecem. A revisão pode aceitar, rejeitar ou disparar a retranscrição já existente. Se o Decision ficar indisponível, a nova via não promove uma hipótese por fallback local. Blocos sem candidata preservam a opção de replay sob demanda, sem nova tentativa automática pelo timeout. O Chrome verificou a recuperação por arbitragem com 3.200 bytes idênticos no IndexedDB e, em outro cenário, a retranscrição do PCM original pelas Opções.
- **EXECUTADO e VERIFICADO — consolidação e edição.** Os blocos recuperados conservam sua sequência e ficam identificados no journal. O texto confirmado anterior e os blocos posteriores seguem em ordem, inclusive após timeouts consecutivos. Uma confirmação tardia não reinsere nem troca texto já resolvido. As fixtures cobriram idiomas alternados, repetições legítimas, instantâneo cumulativo SMART e edição manual preservada no editor após o Decision aceitar uma hipótese expirada. A fronteira de contexto da FUNCIONAL-09 continua limitada a texto confirmado contínuo.
- **NÃO VERIFICADO — reinserção após substituição do elemento de edição.** Um ensaio separado de reancoragem passou a primeira hipótese e parou com TARGET_REMOVED depois da troca do elemento, tanto no checkpoint quanto na versão atual. A reinserção automática nesse cenário permanece sem homologação.

## Testes comparativos

| Verificação | Checkpoint | Versão corrigida |
| --- | --- | --- |
| Regressão focal de STT, FUNCIONAL-09, protocolo, integridade, distribuição e filas | 120/120 passaram | 120/120 passaram |
| Casos novos executados contra os mesmos testes | 8/20 passaram e 12 falharam | 20/20 passaram |
| Chrome 159 MV3 descartável | O caso de reancoragem falhou com TARGET_REMOVED | 23 cenários da bateria de finalização passaram. Também passaram as execuções focais de timeout com duas hipóteses, retranscrição via Opções e recuperação com edição manual simultânea. A reancoragem isolada voltou a falhar com TARGET_REMOVED. |

O Chrome usou WebSocket e Decision simulados, PCM sintético e IndexedDB real do perfil descartável. A alteração não foi instalada no perfil ativo. Nenhuma chamada à API Gemini real foi necessária para estes ensaios.

## Arquivos

- Produção — stt-realtime.js, live-session-manager.js e offscreen.js.
- Testes — tests/stt-finalization.test.cjs, tests/live-session-protocol.test.cjs, tests/controls-chrome.cjs e tests/stt-finalization-chrome.cjs.
- O checkpoint inclui o checkout anterior às edições, inclusive o trabalho local da FUNCIONAL-09. O comparativo confirmou que VAD, editor, HUD, TTS, Lens e infraestrutura de instrumentação ficaram fora do diff. Nenhum commit do código oficial foi feito.
