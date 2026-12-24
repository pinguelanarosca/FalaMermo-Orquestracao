# VISUAL-10C.1 — Comunicados da barra vertical

**EXECUTADO** — Barra sem texto quando a fila está vazia. A animação de fundo continua em repouso e a barra conserva as fases e cores de execução. A formatação ocorre apenas na apresentação. Os textos originais das tarefas e os registros permanecem nas fontes existentes.

A fila mantém a prioridade erro, aviso, pendência e informação. Exibe um rótulo por vez. O prazo começa na primeira exibição e não reinicia com atualizações. Se uma mensagem de prioridade maior entrar, o prazo anterior continua correndo. Rótulos iguais em entradas simultâneas são agrupados. Um aviso expirado não reaparece enquanto seu rótulo continuar presente na fila. A barra volta a ficar sem texto quando o último comunicado expira.

O prazo em milissegundos é o maior valor entre 7.000 e 2.500 + 400 por caractere do rótulo, incluindo espaços. A rolagem sobe com velocidade mínima de 40 px/s durante o aviso. A preferência de movimento reduzido e a leitura manual existentes são respeitadas.

## Inventário para homologação

A coluna de origem aponta para os emissores ou para o ponto de entrada dos campos dinâmicos no código desta revisão. Valores entre chaves representam dados variáveis. Os retornos externos têm conteúdo aberto. A tabela cobre seus canais de entrada e rótulos resultantes, inclusive quando o provedor envia um texto ainda desconhecido. As regras de contexto invalidado e as correspondências explícitas da tabela podem determinar o rótulo antes do fallback do canal.

| Evento ou condição | Situação | Texto original | Texto implementado | Timeout | Arquivo e linha de origem |
| --- | --- | --- | --- | --- | --- |
| Repouso ou estado operacional sem aviso | Barra ociosa ou execução normal | FalaMermo (inclusive quando a fase era gravação, reprodução ou outra) | Sem texto | — | content.js:460, 504–505, 1275, 1458 |
| Narrar seleção sem texto ou ação indisponível | Falta seleção | Selecione um texto para narrar. | Selecione um texto | 9,7 s | content.js:215–219, 893–901 |
| Interpretar seleção sem texto ou ação indisponível | Falta seleção | Selecione um texto para interpretar. | Selecione um texto | 9,7 s | content.js:221–224, 893–902 |
| Traduzir seleção sem texto ou ação indisponível | Falta seleção | Selecione um texto para traduzir. | Selecione um texto | 9,7 s | content.js:226–234, 893–903 |
| Narrar seleção falha | Erro da ação | error.message; Não foi possível narrar a seleção. | Falha na narração | 9,3 s | content.js:215–219, 893–901 |
| Interpretar seleção falha | Erro da ação ou do provedor | result.error ou error.message; Falha ao interpretar a seleção. | Falha na interpretação | 11,3 s | content.js:204–210, 893–902 |
| Traduzir seleção falha | Erro da ação ou do provedor | result.error ou error.message; Falha ao traduzir a seleção. | Falha na tradução | 9,3 s | content.js:226–234, 893–903 |
| Interpretar página falha ou ação indisponível | Erro da ação ou do provedor | result.error ou error.message; Não foi possível interpretar esta página. | Falha ao interpretar página | 13,3 s | content.js:236–237, 893–904 |
| Acionar parada geral | Encerramento em andamento | Encerrando operações… | Encerrando operações | 10,5 s | content.js:791 |
| Parada sem confirmação | Resposta incompleta ou exceção | Parada não confirmada integralmente.; error.message; Parada não confirmada. | Parada não confirmada | 10,9 s | content.js:795–796 |
| Tarefa ou narração em encerramento | Parada pendente | Parada pendente de confirmação. | Parada pendente | 8,5 s | content.js:1192–1195 |
| Abrir Opções falha | Configurações não abriram | result.error ou error.message; Não foi possível abrir Opções. | Falha ao abrir opções | 10,9 s | content.js:881–882 |
| Apresentação do HUD falha | Atualização não confirmada | result.error ou error.message; Comando não confirmado.; Não foi possível atualizar o HUD. | Falha ao atualizar painel | 12,5 s | content.js:1422–1424 |
| Arquivo de tarefas indisponível | Falha de arquivamento | Arquivo indisponível. Tarefas mantidas na sessão. | Arquivo indisponível | 10,5 s | global-jobs.js:161–167; content.js:1184–1185 |
| Detector de voz aguarda validação | Envio aguardando com áudio retido | Silero + TEN: {reason} · PCM em buffer, envio aguardando validação. | Envio de áudio em espera | 12,1 s | content.js:1359–1364, 2652 |
| Detector de voz recuperado | Recuperação do detector | Silero + TEN recuperados. | Detecção de voz recuperada | 12,9 s | content.js:1359–1364, 2652 |
| Reserva do microfone bloqueada | Microfone em uso | O microfone já está sendo usado por outro ditado.; O microfone já está em uso na aba “{título}”. | Microfone em uso | 8,9 s | background.js:1619; content.js:1366–1368, 2533 |
| Recuperar tarefas falha | Registro indisponível | Não foi possível recuperar as tarefas. Reabra o painel ou atualize a página. | Tarefas indisponíveis | 10,9 s | global-hud.js:812–813; content.js:577 |
| Contexto invalidado ou extensão recarregada | Página precisa ser atualizada | Extension context invalidated; Extensão atualizada. Atualize esta página (F5). e variante para usar os controles; Atualize a página + prévia dinâmica do ditado/Lens | Atualize a página | 9,3 s | global-hud.js:323; content.js:881, 1118–1121, 1422, 2423–2424, 4295–4296 |
| Comando de apresentação falha | Atualização do HUD | Não foi possível atualizar o HUD. Reabra o painel ou atualize a página. | Falha ao atualizar painel | 12,5 s | global-hud.js:356–357; content.js:577 |
| Leitura do agente falha | Agente ativo indisponível | Não foi possível ler o agente ativo. | Agente ativo indisponível | 12,5 s | global-hud.js:379; content.js:577 |
| Alteração do agente falha | Alteração não aplicada | Não foi possível alterar o agente. | Falha ao alterar agente | 11,7 s | global-hud.js:383; content.js:577 |
| Configurações do agente falham | Abertura não confirmada | Não foi possível abrir as configurações. | Falha ao abrir opções | 10,9 s | global-hud.js:385; content.js:577 |
| Volume, velocidade, transporte ou criação falham | Erro de comando, inclusive respostas e exceções externas | error.message ou Não foi possível controlar esta tarefa. e demais mensagens retornadas pelos comandos | Falha no comando | 8,9 s | global-hud.js:389, 398–411, 426; content.js:577 |
| Leitura das preferências falha | Preferências inacessíveis | Não foi possível recuperar as preferências do HUD. | Preferências indisponíveis | 12,9 s | content.js:538; global-hud.js:827 |
| Salvar tamanho falha | Tamanho não salvo | Não foi possível salvar o tamanho do HUD. | Tamanho não salvo | 9,3 s | content.js:1034; global-hud.js:827 |
| Outra entrada local no callback | Falha local de apresentação | Texto de notice(value) | Falha no painel | 8,5 s | global-hud.js:827; content.js:577, 1148–1152 |
| Reprodução ou áudio inválido | Falha no áudio | Erro no áudio + Falha no áudio: {reason} ou O Gemini retornou áudio inválido ou acima do limite permitido. | Falha no áudio | 8,1 s | content.js:1664–1667, 1798–1799 |
| Síntese falha | Erro TTS ou exceção | Erro TTS + lastError.message, response.error, Falha ao iniciar narração. ou Erro: {err} | Falha na narração | 9,3 s | content.js:1697, 1781–1782 |
| Conexão TTS falha | Conexão indisponível | Erro de conexão | Falha de conexão | 8,9 s | content.js:1769 |
| Chave ausente | Configuração ausente | Chave Ausente + Chave de API Gemini não configurada. Abra as Opções da Extensão para configurar. | Chave não configurada | 10,9 s | content.js:1777–1778 |
| Ditado sem destino | Falta campo editável | Selecione um campo editável | Selecione um campo | 9,7 s | content.js:2501 |
| Recuperação de áudio falha | Áudio pendente retido | Falha na recuperação do PCM pendente + A gravação anterior ainda tem áudio retido. Mantenha esta página aberta e tente novamente após liberar espaço. | Falha ao recuperar áudio | 12,1 s | content.js:2492–2493 |
| Preservação de áudio falha | Áudio pendente mantido na página | Falha na preservação de PCM + O PCM pendente continua nesta página. Mantenha-a aberta e tente iniciar o ditado para repetir a recuperação. | Falha ao preservar áudio | 12,1 s | content.js:2706–2707 |
| Microfone aberto sem amostras | Áudio ausente | Nenhum PCM capturado + O microfone abriu, mas o worklet não entregou amostras. Verifique dispositivo, permissão e AudioContext. | Nenhum áudio capturado | 11,3 s | content.js:2764 |
| Permissão de gravação recusada | Permissão negada | Permissão negada | Permissão negada | 8,9 s | content.js:2900 |
| Ditado falha | Erro STT em inicialização, execução ou resposta | Erro STT; Falha no STT Live; Falha no STT; Erro no STT + payload.error, error.message, Erro: {err} ou Falha no ditado. O texto recebido continua no cartão da tarefa. | Falha no ditado | 8,5 s | content.js:2433–2434, 2611, 2828, 2993–2994, 3008–3009, 3037 |
| Lens falha | Erro de captura/análise ou exceção | Erro Lens + Exceção/Erro no Lens: {message} ou Erro no Lens: {err} | Falha no Lens | 7,7 s | content.js:4310–4311, 4523–4524 |
| Lens precisa de permissão | Autorização de captura exigida | Falha na autorização do Lens + {err} | Lens sem autorização | 10,5 s | content.js:4518–4519 |
| Lens retorna erro recuperável | Nova tentativa solicitada | Tente novamente + {err} | Tente novamente | 8,5 s | content.js:4518–4519 |
| Limite explícito na mensagem | Limite conhecido atingido | Limite de {…}; Bloco de narração excede o limite do cache. | Limite atingido | 8,5 s | offscreen.js:341, 511, 1120; content.js:1163 |
| Arbitragem recupera bloco após expiração | Texto recuperado | Bloco {n} recuperado por arbitragem após expiração, com cobertura remota não confirmada. | Trecho de texto recuperado | 12,9 s | offscreen.js:998; content.js:1164 |
| Mensagem admitida indica tentativa de reconexão | Reconexão em andamento | Reconectando…; Tentando reconectar… com conteúdo variável | Reconectando ao serviço | 11,7 s | content.js:1165, 1202–1218, 2820–2821 |
| Mensagem admitida indica falha de reconexão | Falha explícita de reconexão | Falha de/na reconexão + conteúdo variável | Falha na reconexão | 9,7 s | content.js:1166, 1202–1218, 2820–2821 |
| Tarefa ou narração falha com outros textos | Erro persistente, interno ou externo | job.error, job.warning, narration.error ou narration.warning conforme estado error; texto variável sem enumeração fechada | Falha na operação | 9,3 s | global-jobs.js:285–296, 348–359; content.js:1199–1202 |
| Tarefa ativa tem outro aviso | Aviso operacional da tarefa, do player ou da captura da página | job.warning, narration.warning, job.pageCaptureWarning; inclusive detalhes do provedor e textos de captura | Atenção na operação | 10,1 s | global-jobs.js:285–293, 392; content.js:1203–1206 |
| Status legado dinâmico admitido pelo filtro | Falha ou aviso que o emissor já publicava | payload.warning ou payload.status que contenha as expressões do filtro; setTextPreview podia substituir por qualquer texto de diagnóstico ou resposta | Falha na operação / Atenção na operação, salvo os casos explícitos acima | 9,3 s / 10,1 s | content.js:1108–1116, 1350–1353, 2820–2821 |
| Erro legado genérico | Falha sem causa conhecida | Erro | Falha na operação | 9,3 s | content.js:1807 |

## Validação

**VERIFICADO** — Chrome isolado 159.0.8154.112, com extensão carregada de uma cópia da worktree e estado de tarefas gerado pelo registro real do ensaio. O HUD ficou sem texto visual nem anúncio acessível em repouso e durante a gravação simulada. O canvas de animação continuou ativo. A notificação subiu entre duas medições. O erro simulado do provedor foi resumido na barra e preservado integralmente no card e no registro. O prazo não mudou com sucessivas atualizações. A fila passou por erro persistente, microfone em uso, recuperação e barra vazia. O erro não reapareceu após nova atualização. Uma prévia dinâmica do Lens não substituiu o rótulo curto.

`node --check content.js`, `git diff --check` e o ensaio direcionado no Chrome terminaram com código 0. O ensaio não chamou APIs reais nem revalidou componentes fora da barra.

**RECARREGADO** — O script original confirmou Profile 7, a origem da extensão visual, a invalidação do contexto anterior e a reinjeção de `global-hud.js` e `content.js` com conteúdo idêntico ao disco. A atualização ocorreu na aba temporária do script, encerrada ao final. A extensão oficial e as abas preexistentes ficaram intactas.

**PUBLICAÇÃO** — Somente este relatório é publicado. Código da extensão sem commit ou merge. Inventário entregue para homologação.
