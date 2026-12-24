# VISUAL-10A.2 — resultado parcial

## EXECUTADO

Na worktree `/home/Alee/Dev/FalaMermo-HUD-Visual`, branch `visual/hud`, alterei exclusivamente o seletor que permitia exibir `.fm-hud-card-footer` em cards recolhidos. O rodapé volta a ser ocultado integralmente ao recolher, em qualquer categoria. A alteração é CSS; não envia comandos de pausa ou parada. Dimensões, estilos individuais, transparência e distribuição dos controles expandidos não foram alterados. Código sem commit ou merge; alterações locais anteriores preservadas.

## VERIFICADO

Ensaio atual em Chrome isolado `159.0.8154.112`, com cópia da extensão e provedor Live simulado:

- TTS manual, ditado concluído, tradução, interpretação e lente: controles disponíveis ao expandir e rodapé com `display:none` ao recolher.
- Nas cinco categorias, recolher durante reprodução preservou `playbackState=playing`; expandir restaurou o rodapé. Play enviou o texto da respectiva tarefa; volume −/+ alterou o ganho do player de 1 para 0,95 e de volta para 1; velocidade chegou a 1,1×; pausa e retomada preservaram a posição sem nova solicitação de síntese.
- HUD medido em 320 × 260; controles de 20 px na mesma linha, sem sobreposição com Detalhes. Captura inspecionada: `/tmp/visual10a1-chrome-NbE5tq/hud-controls-320x260.png`.
- Ditado ativo com texto confirmado e provisório introduzido no registro real do ensaio: estado `recording`; comando Play retornou sucesso sem gerar pedido ao provedor; estado continuou `recording`. Rodapé oculto ao recolher. Este cenário testa a restrição do backend, não uma captura física de microfone.

Comando do ensaio: `VISUAL_ROOT=/home/Alee/Dev/FalaMermo-HUD-Visual FALAMERMO_VISUAL_CONTROLS_ONLY=1 node /tmp/visual10a1/tests/controls-10a2-chrome.cjs` — exit 0. `node --check global-hud.js` e `git diff --check` — exit 0.

Uma primeira execução do ensaio passou nas cinco categorias e falhou numa checagem adicional de hover herdada da 10A.1; o ponteiro não foi reconhecido sobre o alvo. O ensaio final foi limitado aos cenários desta intervenção. Hover não foi revalidado nem alterado nesta etapa.

## Pendência: reprodução durante a gravação

Requisito não implementado, pois exige alterações no motor proibidas neste escopo. Evidências no código atual:

- `background.js`, `runGlobalJobCommand`: Play/narrate retorna sem iniciar reprodução quando STT ainda não é terminal. Pause/resume/set também rejeitam controle de ditado ativo.
- `global-jobs.js`, `controls`, `preparePlayback` e `settings`: bloqueiam disponibilidade, preparação e ajustes de reprodução para STT em andamento.
- `global-hud.js`, `audioAvailable`: reflete essa disponibilidade limitada aos estados terminais do STT.

Habilitar apenas a interface produziria controles sem função. O motor foi preservado; Play/Pause, volume e velocidade continuam indisponíveis durante a gravação. Após conclusão, o cenário passou no Chrome. A VISUAL-10A.2 permanece parcial até autorização específica para resolver a restrição do backend.

## RECARREGADO — NÃO

Após a validação, executei duas vezes o script original `node /home/Alee/Dev/recarregar-falamermo-hud-visual.cjs`. Ambas terminaram com exit 1 e `Opening handshake has timed out`, antes de conectar ao DevTools e emitir recarga. Nenhuma aba preexistente foi atualizada e nenhuma extensão foi recarregada por estas tentativas. A recarga exclusiva no Profile 7 não foi verificada e depende de restabelecer a conexão DevTools usada pelo script.

## Publicação

Somente este relatório foi enviado ao repositório de orquestração. As capturas e os ensaios temporários permanecem locais. Nenhum arquivo do motor foi modificado.
