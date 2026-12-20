# FUNCIONAL-09 | Fidelidade e integridade do STT

A arbitragem passou a avaliar indícios de falha de reconhecimento e preservar alternância de idiomas, neologismos, hesitações, repetições e fragmentos. A incompatibilidade de idioma saiu dos critérios de rejeição. O critério de vazio só é ofertado quando todas as candidatas estão vazias ou contêm espaços. A concordância entre réplicas favorece a aceitação, com possibilidade de rejeição diante de evidência de falha.

O contexto do Decision recomeça após descartes e timeouts, mantendo a ordenação do resultado acumulado. A finalização em sessão única distingue uma ocorrência textual em um intervalo novo da retransmissão do mesmo intervalo. O replay continuou usando os pacotes de áudio originais em uma execução independente.

| Verificação | Resultado |
| --- | --- |
| Testes focais Node | 124 aprovações. |
| Bateria ampla Node | 218 aprovações em 242 casos. Os mesmos 24 casos falharam na comparação com o checkpoint. |
| Integração Chrome em perfis isolados | 23 cenários de finalização e inserção e 8 cenários da bateria de integração aprovados, com provedor simulado. |
| Replay PCM local | No recorte de 31,2 s, os bytes encaminhados pelo segmentador corresponderam à entrada, sem duplicação e incluindo corte por máximo. No outro recorte, as amostras estavam zeradas na origem e nenhum bloco chegou ao transporte. |
| Timeout observado | A fila aceitou os pacotes e as duas sessões registraram envio local, sem candidata conclusiva. O áudio foi preservado no armazenamento local. |

O reconhecimento remoto com áudio real e a causa anterior à captura zerada permanecem **NÃO VERIFICADOS**. As políticas de VAD, buffers e timeout ficaram preservadas. A extensão oficial não foi recarregada nem reinstalada.
