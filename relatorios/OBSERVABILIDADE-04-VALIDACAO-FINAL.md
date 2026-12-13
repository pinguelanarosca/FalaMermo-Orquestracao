# OBSERVABILIDADE-04 — Validação funcional consolidada

## Resultado

**Bloqueado para uso local controlado.** A Central consultou a trilha e gerou ZIP32 válidos por tarefa e por bloco. A captura STT ligada registrou PCM e etapas locais, mas os ensaios não demonstraram a cadeia até o provedor, arbitragem, revisão e inserção. A narração operou nos dois modos até o estado de reprodução observado, mas a trilha TTS não registrou suas etapas de offscreen nem o PCM. Uma asserção do contrato de sequência direcional também falhou.

| Área | Resultado | Evidência desta execução |
|---|---|---|
| Regressão de infraestrutura | **FALHOU** | Node: 15/16. Chrome: 21/21. O validador aceitou `directionSeq` na fase `observed`, caso que a asserção existente exige rejeitar. |
| STT com provedor simulado | **FALHOU** | Desligado: duas sessões com modo `VERBATIM`, idioma `pt-BR`, modelo `gemini-3.5-transcribe-live` e 22.944 bytes PCM por sessão. O término e a inserção não chegaram a um resultado no prazo. Ligado: a captura entregou 23.040 bytes à extensão, mas terminou com erro de PCM sem confirmação de envio. A origem da diferença entre os modos não ficou estabelecida. |
| TTS com provedor simulado | **APROVADO no percurso observado** | Desligado e ligado receberam ACK, reportaram estado `playing` e 0,5 s de áudio disponível. A reprodução acústica ficou fora do ensaio. A trilha TTS falhou no critério de cobertura. |
| Cobertura da trilha | **FALHOU** | STT: 60 eventos na consulta por tarefa, com 23 referências PCM. TTS: três eventos de ciclo de vida. Os escopos registraram produtores de background e conteúdo. A trilha entregue pelos dois ensaios não contém um produtor offscreen associado, setup efetivo, hipóteses por réplica, decisão arbitral, merge, revisão ou editor. |
| Consulta na Central | **APROVADO** para catálogo, tarefa e bloco. **NÃO VERIFICADO** para réplica, sessão e revisão. | A consulta por bloco retornou 28 registros. Não havia identificadores dessas outras três categorias no log STT para executar os respectivos filtros com conteúdo real. |
| Exportação local | **APROVADO** para seleção por tarefa e bloco, integridade, cancelamento e exclusão. **NÃO VERIFICADO** para rotação multivolume. | Foram abertos dois ZIP32 de um volume. Os manifestos, CRC, SHA-256, índices, cortes e referências PCM passaram pela verificação estrutural. O cancelamento não criou ZIP adicional. A exclusão retirou o banco diagnóstico do perfil de ensaio e preservou o ZIP local. |
| Privacidade e autorização | **APROVADO** no escopo observado. | Confirmados padrão desligado, ausência de registros da fase desligada, autorização explícita por tipo, recusa de TTS sem autorização, rejeição de consulta e vínculo por origem indevida e encerramento após revogação. Canários ausentes dos registros e ZIPs verificados. A proteção de conteúdo efetivamente coletado do protocolo ainda está **NÃO VERIFICADA** porque esse conteúdo não chegou às trilhas. |
| MV3, pressão e desempenho | **NÃO VERIFICADO** | O comando CDP de encerramento retornou sucesso, mas a terminação do SW não foi observada no prazo. Limites reduzidos foram aceitos. Saturação controlada e impacto em CPU e RAM não foram medidos. |

O critério de equivalência STT/TTS em conjunto ficou **NÃO VERIFICADO**. O estado final STT faltou no modo desligado e falhou no modo ligado. Comparar esses dois desfechos como prova de causalidade da observabilidade seria inadequado. [Entrega 03C](OBSERVABILIDADE-03C-CONCLUSAO-LOGS.md) · [Regressão anterior](OBSERVABILIDADE-03B-T5-REGRESSAO.md)

## Comandos, base e isolamento

A extensão testada é MV3 1.0.9. A identidade foi registrada por hashes do manifesto, código pertinente, testes existentes e distribuição. Na conferência final os 162 hashes anteriores à rodada permaneceram iguais. O único arquivo criado no projeto foi `tests/observabilidade-validacao-final.cjs`. Não houve alteração de produção, checkpoint, testes existentes ou distribuição.

| Execução | Comando | Resultado |
|---|---|---|
| Infraestrutura Node | `node --test tests/diagnostics-trace-schema.test.cjs tests/diagnostics-trace-producer.test.cjs` | 15 aprovados, 1 falho, 0 ignorados. Saída 1, 0,365 s. |
| Infraestrutura Chrome | `node tests/diagnostics-trace-chrome.cjs` | 21 aprovados, 0 falhos, 0 ignorados. Saída 0, 6,688 s. |
| Componentes STT/TTS | Uma chamada `node --test` com 19 arquivos existentes de captura, VAD, scheduler, protocolo, reprodução, diagnóstico e ciclo de tarefas. | TAP: 21 aprovados e 293 falhos de 314. O modo de módulos do ambiente interferiu no carregamento de módulos CommonJS e no preparador de background. Esses 293 resultados não representam 293 falhas funcionais do motor. |
| Recuperação de casos bloqueados pelo carregamento | `node --test --test-name-pattern <seleção>` em cópia fiel, sob escopo CommonJS, para oito arquivos de VAD, pipeline distribuído, scheduler, WebSocket, configuração e player. | 83/83 casos selecionados passaram. Apenas casos inicialmente bloqueados por carregamento ou exports foram selecionados. As duas contagens Node não são cumulativas. Os demais resultados da primeira chamada não foram reclassificados como falha do motor. |
| Chrome focal, fluxo e Central | `node tests/observabilidade-validacao-final.cjs <evidências> <temporário>` e continuação focal com `--resume-stt`. | Perfis descartáveis Chrome 159.0.8154.58, pipe CDP, resolução externa bloqueada e servidor somente em loopback. O primeiro preparo parou antes dos casos por resolução do loopback. Na execução funcional, a falha de assinatura de `tabs.sendMessage` impediu iniciar as tarefas STT. Só os estímulos STT ainda não iniciados e os checks dependentes foram executados na continuação. TTS, regressões, revogação e exclusão não foram repetidos. |

A fixture STT usou o PCM sintético existente `vad-go-sintetico.pcm` e entregou oito frames determinísticos, com 34.560 amostras a 48 kHz no limite do consumidor do worklet, em cada modo. O VAD executou na extensão. O worklet foi aberto e a captura usou um dispositivo sintético, mas a comparação do PCM injetado no consumidor não homologa a produção natural de quadros do worklet. A fixture respondeu ao protocolo no WebSocket interceptado em memória. A ordem da mensagem final desse mock precisa reproduzir de forma determinística a fronteira assíncrona de fim de áudio antes de se atribuir a ausência de inserção ao motor.

TTS registrou, até o ponto observado, 395 ms com coleta desligada e 384 ms com coleta ligada. Esses tempos incluem o provedor simulado e o polling do harness. Não permitem medir overhead. A diferença de desfecho STT inviabilizou comparação de latência STT. Não houve carga prolongada, instalação ativa, áudio de microfone real, credenciais reais ou Gemini.

## Amostra estrutural dos pacotes

| Seleção | Corte e cobertura | Conteúdo verificado |
|---|---|---|
| Tarefa TTS | `commitFence=10`, cobertura parcial, volume 1 sem continuação | 5 arquivos, 3 eventos `lifecycle.state`, 3 ponteiros de índice, 2 recibos e 1 lacuna `drain-uncertain`. Sem PCM. |
| Bloco STT | `commitFence=9`, cobertura parcial, volume 1 sem continuação | 13 arquivos, 28 eventos indexados, 5 recibos e 7 arquivos PCM S16LE mono a 16 kHz com 7 referências verificadas. Eventos do bloco: 7 `block.state`, 7 `pcm.packet` e 14 `queue.state`. |

Os dois pacotes passaram pela leitura do diretório ZIP, CRC, SHA-256 por arquivo, correspondência do manifesto, índice, recortes de amostras e exclusão de registros posteriores ao corte. Nenhum deles atingiu a fronteira de rotação. ZIP32 em volumes permanece o formato implementado. Não houve ensaio de ZIP64.

## Bloqueios e correções necessárias

1. **Contrato direcional.** Restringir `directionSeq` à semântica do contrato existente. Se a falha local de envio precisar de ordinal, usar campo específico do tipo `wire.frame` ou fase explícita de tentativa, sem ampliar `observed` para eventos genéricos. Referências em `diagnostics-trace-schema.js:178` e `tests/diagnostics-trace-schema.test.cjs:77–83`. Preservar a asserção existente.
2. **Vínculo do offscreen e lacunas.** A ausência de produtor offscreen vinculado impediu recuperar setup e protocolo, hipóteses, arbitragem e PCM TTS nos ensaios. Confirmar o recebimento e a admissão do grant por documento no fluxo real e tornar explícita a perda de cobertura se a associação falhar. Corrigir o ponto de vínculo demonstrado, preservando os limites, a autorização e a independência do motor. A rodada não isolou qual guarda, encaminhamento ou condição temporal causou a ausência.
3. **Oráculo de ponta a ponta.** Para validar a correção, a fixture deve encerrar o primeiro ditado com resposta remota assíncrona ao fim de áudio e observar o ACK de inserção antes de comparar o modo ligado. Isso separa uma limitação do mock ou do estado operacional de um defeito no motor. Nesta rodada, o modo ligado não teve envio confirmado e nenhuma conclusão sobre preservação integral do STT é sustentada.

Nenhuma correção de produção foi aplicada. Os processos próprios dos ensaios foram encerrados, os perfis e a cópia CommonJS temporários removidos, e as evidências e ZIPs sintéticos preservados apenas localmente.
