# OBSERVABILIDADE-06 | Correção das lacunas no encerramento

A correção foi verificada em Chrome MV3 com tarefas e perfis descartáveis. As duas lacunas do ZIP histórico são registros de cauda indeterminada gerados pelo fechamento sem confirmação final da origem. O arquivo permite comprovar a persistência até a última sequência de cada origem. A existência e a extensão de reservas posteriores permanecem indeterminadas nas duas lacunas históricas.

## Evidência anterior

O ZIP original contém 2.556 linhas de eventos, 2.547 eventos distintos, três origens, 148 recibos e 210 entradas PCM. As nove repetições remetem a dependências já presentes em outras páginas. Todos os eventos distintos estão cobertos por recibos e as sequências são contíguas até o último ordinal de cada origem. Os recibos têm zero rejeições. Os eventos persistidos usam a mesma época de escritor, 40. O corte da exportação é o commit 178.

| Origem | Última sequência confirmada | Persistência | Lacuna |
| --- | ---: | --- | --- |
| Background | 13 | O commit 175 confirmou 10–13. O último evento é o despacho final ao editor da revisão 18. | `context-lost` desde 14, fim e quantidade desconhecidos, commit 177. |
| Content script | 798 | O commit 171 confirmou a sequência 798. O recibo posterior, no commit 174, confirmou 789–794. As sequências 1–798 estão completas. | `context-lost` desde 799, fim e quantidade desconhecidos, commit 178. |
| Offscreen | 1.736 | O commit 173 confirmou 1.720–1.736, incluindo a revisão final 18 enfileirada. | Nenhuma. |

Na ordem de persistência do encerramento, o último recibo offscreen precedeu o último recibo do content script em 13 ms. O recibo do background chegou 26 ms depois do recibo do content script. As lacunas seguem os recibos nos commits 177 e 178. O ZIP tem despacho final da revisão 18 e confirmações anteriores do editor. A aplicação ou o ACK final da revisão 18, o último heartbeat e a desconexão de cada Port ficam fora da evidência exportada. Recibo de gravação diagnóstica e ACK operacional do editor têm funções distintas.

A implementação anterior acrescentava uma cauda aberta ao fechar uma origem sem confirmação final. Em uma reprodução com o código anterior, o temporizador de término chamou o fechamento de background e content script com ambos os Ports ainda conectados e sem o protocolo de conclusão usado pelo offscreen. O ensaio reproduziu as duas caudas abertas e também encontrou perdas comprovadas nas sequências reservadas 10 do background e 81–83 do conteúdo. O offscreen confirmou a própria fronteira. A reprodução demonstra como um término operacional normal gerava classificação incerta e podia deixar a fila sem persistência. A perda de eventos nessas faixas sintéticas é comprovada. A perda nas duas caudas do ZIP real permanece indeterminada individualmente.

## Alteração

- `diagnostics-trace-background.js` solicita que as origens admitidas terminem a gravação depois da carência do término operacional. A drenagem da cauda de uma origem admitida pode prosseguir após a confirmação de encerramento do offscreen. O encerramento manual corta novas ofertas e aceita a conclusão da fila congelada na fronteira declarada, com verificação do horário do corte no escritor.
- `diagnostics-trace-producer.js` congela novas reservas, envia lotes e aguarda os recibos reais. Depois de esvaziar a fila, envia a fronteira final com as lacunas já conhecidas. O heartbeat mantém o mesmo conteúdo para cada identificador reutilizado.
- `diagnostics-trace-store.js` persiste o fechamento e a fronteira em uma transação antes de o coordenador confirmar o término ao produtor. Intervalos reservados sem evento ou lacuna já registrada continuam sendo detectados. Desconexão, expiração da espera ou fronteira final incompatível mantêm a classificação incerta.
- `tests/diagnostics-trace-producer.test.cjs` cobre drenagem de lote em voo e fila ainda não encaminhada, recibo obrigatório e estabilidade do heartbeat em retransmissão.

## Verificação posterior

| Cenário no Chrome MV3 | Resultado observado |
| --- | --- |
| Três ditados consecutivos na mesma janela | Três inserções confirmadas na revisão 9. Cada réplica enviou 23.040 bytes em cada ditado. As nove origens foram fechadas com confirmação final, fila zerada e sequência contígua. Foram persistidos 733 eventos, 52 recibos e 75 entradas PCM, com zero lacunas. |
| Encerramento manual durante gravação | Um lote retido e um evento ainda na fila foram persistidos. Os três produtores confirmaram o fechamento. A captura operacional continuou com a coleta parada e uma oferta posterior ficou fora do corte. Foram persistidos 11 eventos, nove recibos e duas entradas PCM, com zero lacunas. |
| Desconexão inesperada | O Chrome fechou a aba com reservas que o heartbeat já tinha declarado. O intervalo 6–9 do content script ficou registrado como perdido, seguido de cauda indeterminada. A sequência 5, já persistida, permaneceu disponível. |
| Reinício do service worker | Observou-se a destruição do alvo anterior e um novo contexto JavaScript. O content script reconectou com a mesma identidade. A sequência 5 no commit 12 foi seguida pela sequência 6 no commit 19. A origem anterior do background deixou uma cauda indeterminada, e a origem de conteúdo fechou sem lacuna. |
| Interrupção de transação pendente | O ensaio interrompeu o worker após as solicitações de escrita de evento, PCM, segmento e recibo, antes do commit visível. A sequência 5 previamente persistida foi preservada. A sequência 6 deixou de persistir, sem ponteiros, blobs ou recibos órfãos, e ficou abrangida pela lacuna do content script desde 6. |
| Quatro exportações pela Central | Os quatro ZIP32 passaram em CRC32, SHA-256 das entradas, manifesto, indexação, fronteira de commit, recibos, sequências, formato e referências do PCM. Os quatro têm zero lacunas. A indicação de cobertura parcial continua nos manifestos por indisponibilidades explícitas dos próprios eventos. |

**Regressões aprovadas:** 20/20 de schema e produtor, 21/21 de infraestrutura no Chrome e 143/143 no recorte de motor e interface. Os hashes de 56 arquivos de referência e dos recursos VAD e ícones coincidiram antes e depois. O ZIP real conservou seu SHA-256. A instalação ativa, a identidade, os dados, as configurações e as credenciais do operador foram preservados. Os ensaios usaram dados sintéticos e seus próprios perfis.
