# VISUAL-10C.2 — Comunicados da barra vertical

**EXECUTADO** — A classificação, os ícones e a fila foram ajustados em `content.js` na worktree visual, branch `visual/hud`. Cada aviso tem um SVG monocromático com a cor herdada do texto. O ícone entra antes do texto e ambos sobem no mesmo elemento. A paleta e as animações de fundo permanecem as homologadas. O motor e as fontes dos detalhes da tarefa e dos logs não foram alterados.

| Grupo e ícone | Textos | Passagens | Rótulos homologados |
| --- | ---: | --- | --- |
| Falhas e problemas · exclamação | 25 | 2 | Falha na narração · Falha no ditado · Falha na interpretação · Falha na tradução · Falha no Lens · Falha ao interpretar página · Falha no áudio · Falha no comando · Falha na operação · Falha de conexão · Falha na reconexão · Falha ao recuperar áudio · Falha ao preservar áudio · Nenhum áudio capturado · Falha ao abrir opções · Falha ao atualizar painel · Arquivo indisponível · Tarefas indisponíveis · Agente ativo indisponível · Falha ao alterar agente · Preferências indisponíveis · Tamanho não salvo · Falha no painel · Parada não confirmada · Atenção na operação |
| Espera e limites · relógio | 5 | 1, com 2 para Limite atingido | Limite atingido · Envio de áudio em espera · Microfone em uso · Encerrando operações · Parada pendente |
| Reconexão · seta circular | 1 | 1 | Reconectando ao serviço |
| Recuperação · marca de confirmação | 2 | 1 | Trecho de texto recuperado · Detecção de voz recuperada |
| Autorizações e configuração · cadeado | 3 | 1 | Permissão negada · Lens sem autorização · Chave não configurada |
| Ação necessária · seta direcional | 4 | 2 | Selecione um texto · Selecione um campo · Atualize a página · Tente novamente |

A passagem começa abaixo da área visível e termina depois que o último caractere sai pelo topo. Seu tempo é a distância percorrida dividida pela velocidade configurada, com o mínimo de velocidade para avisos já adotado na 10C.1. O prazo total é a duração de uma passagem multiplicada pelo número previsto. A fila aguarda o término integral do item atual e seleciona o próximo pela prioridade existente. Atualizações da ocorrência em exibição não reiniciam a animação. Rótulos iguais são agrupados enquanto pendentes ou em exibição. Um erro persistente concluído não é reapresentado enquanto sua ocorrência continua presente.

A leitura manual e a preferência de movimento reduzido mostram o conteúdo sem deslocamento, dentro do mesmo prazo. Sem comunicados a barra fica sem texto, anúncio acessível ou ícone de notificação e mantém o canvas de animação.

**VERIFICADO** — Chrome isolado `159.0.8154.112`, extensão MV3 carregada de uma cópia da worktree e erro externo simulado. O ensaio confirmou os 40 textos no DOM, seis formas SVG distintas, uma forma monocromática por aviso, número de passagens e duração finita para os 40 casos. A checagem do catálogo terminou cada animação via API do navegador depois de ler sua configuração. Um ensaio separado dentro da mesma execução acompanhou a subida em tempo real, a espera de um erro de prioridade superior, a segunda passagem do erro, a continuidade da fila, a persistência do diagnóstico original no card e a volta à barra vazia sem repetição.

`node --check content.js`, `git diff --check` e `VISUAL_ROOT=/home/Alee/Dev/FalaMermo-HUD-Visual FALAMERMO_VISUAL10C_RAIL_ONLY=1 node /tmp/visual10c2-rSgZOD/controls-chrome.cjs` terminaram com código 0.

**RECARREGADO — NÃO**. Duas execuções do script original `node /home/Alee/Dev/recarregar-falamermo-hud-visual.cjs` retornaram código 1 com `Opening handshake has timed out` antes da recarga. Uma consulta local de diagnóstico ao endereço anunciado em `DevToolsActivePort` retornou HTTP 404 para `/json/version`. A recarga exclusiva do Profile 7 permanece pendente. Nenhuma aba preexistente foi atualizada por essas tentativas.

**PUBLICADO** — Somente este relatório no repositório de orquestração. Código da extensão sem commit ou merge.
