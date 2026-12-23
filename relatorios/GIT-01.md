# GIT-01

**Restauração executada. Publicação interrompida por conflito funcional comprovado.**

## EXECUTADO

- Backup integral do código atual em [backup local]/codigo.tar. ZIP original e cópia extraída dos metadados preservados na mesma pasta. Checksums SHA-256 dos dois arquivos foram gravados.
- .git original restaurado em [diretório oficial]/.git. A raiz agora é o diretório oficial. O origin aponta exclusivamente para https://github.com/pinguelanarosca/FalaMermo.git. FotosG ficou fora das alterações.
- Objetos, referências e índice recuperados foram lidos. git fsck --full concluiu com código zero antes e depois da restauração. Foram encontrados objetos dangling, sem erro de integridade. O registro de worktree que apontava para pasta inexistente foi removido por git worktree prune. A cópia original desse registro permanece no backup.
- HEAD recuperado em codex/options-glass apontava a fee6bbe7a8071734eb399dc9dc32064e54798246. main local/remota aponta a 9ff98af5b4e6ca9d675286c7786fb923e80b39de. A main remota continha um commit posterior à base recuperada.
- Desenvolvimento acumulado e testes selecionados pelo inventário de publicação preservados no commit local 93c5022091ebade2d13bad881ad5d3eadb06139a, com mensagem fix(stt): preserve verbatim fidelity and recover eligible timeout hypotheses. O commit inclui 128 arquivos, abrangendo STT, HUD, animações, Lens, opções e instrumentação já existentes. Foi usada a identidade de autoria do último commit, configurada somente neste repositório.
- O inventário de distribuição recebeu dez módulos de instrumentação/animação necessários aos recursos existentes e a dependência funcional-08-chrome.cjs. Uma linha com espaço final foi corrigida em tests/stt-integrity-chrome.cjs para passar git diff --check. Nenhuma lógica funcional foi alterada nesta execução.
- git pull --no-rebase origin main executado. Foram encontrados conflitos em 30 arquivos. O diff combinado e a relação completa ficaram em conflitos.diff e conflitos.txt, no backup. git merge --abort retirou os marcadores e manteve o commit local e o código anterior ao pull.

## Classificação do conteúdo

As divergências de produção são desenvolvimento acumulado de HUD, opções, STT, VAD, TTS, persistência e instrumentação. Os arquivos em tests são fixtures e verificações. README, manifesto e ferramentas de publicação são metadados/distribuição. As notas remotas v1.0.10 pertencem ao histórico da main. O inventário público foi usado para selecionar conteúdo e verificar padrões de segredos. A nota local MUDANCAS-HUD-2026-11-24.md e os roteiros de diagnóstico fora do inventário ficaram locais. A alteração prévia em tests/stt-dual-vad-chrome.cjs também permanece no workspace e no backup, pois o inventário não seleciona esse roteiro.

## Impedimento funcional

O conflito em stt-scheduler.js opõe a restrição remota a ACTIVE_MODEL a uma política local com lista de modelos e coordenação de admissão. Em stt-realtime.js, as implementações concorrentes diferem no modelo de transcrição, offsets, associação a atividades e finalização. Existem ainda 15 regiões conflitantes em offscreen.js e conflitos em editor, configuração e testes.

A seleção automática de um lado poderia eliminar comportamento do outro. A solução exige escolher ou conciliar políticas funcionais. O pedido autoriza conflitos inequívocos e proíbe novas correções funcionais. A execução interrompeu a integração diante dessa escolha ambígua, preservando os dois históricos. Não foi aplicado merge com preferência global por um lado.

## VERIFICADO

- Comparação de cada arquivo do backup com o workspace após o abort encontrou zero arquivos ausentes. Apenas tools/verify-publication.cjs e a linha de whitespace em tests/stt-integrity-chrome.cjs diferem do backup inicial, pelas mudanças de publicação descritas acima.
- Verificador existente executado com sucesso, 200 arquivos, 158 JavaScripts, 151 referências, manifesto MV3 versão 1.0.9 e zero achados nos padrões de segredos examinados. Essa verificação aplica-se à árvore local, antes de uma integração concluída.
- 140/140 testes focais passaram nesta execução, sem falhas, cancelamentos ou skips. Suítes funcional-09, stt-finalization, stt-distributed, stt-integrity, stt-websocket-transport, stt-queue-integrity e live-session-protocol. Executados em cópia temporária CommonJS para evitar a classificação ESM herdada do package.json ancestral. Saída em testes.tap, no backup.
- main remota confirmada em 9ff98af5b4e6ca9d675286c7786fb923e80b39de. Última release oficial continua v1.0.10. Próximo PATCH candidato é v1.0.11. Branch de desenvolvimento atual codex/options-glass.

## NÃO VERIFICADO / pendente

Não houve push, nova tag, versão, pacote ou release. main permanece preservada e o commit acumulado está apenas local. A integração funcional dos conflitos é o impedimento à publicação.

Homologação remota das últimas correções e de fala acelerada em condições reais, origem dos timeouts de produção, causa da captura zerada e TARGET_REMOVED após substituição do elemento continuam pendentes. Recuperação de hipóteses de timeout foi verificada somente no ambiente controlado.


## Continuação autorizada e publicação concluída

A prevalência integral da árvore local foi autorizada. O merge 80c3f69 preservou a árvore de 93c5022 sem diferenças, integrando o histórico remoto pela estratégia ours. main recebeu esse merge por fast-forward. O commit final dd3d8b3d2b1090699a88fdb3d4aa0d7dc3815bca altera somente metadados de publicação para 1.0.11. Arquivos locais fora do inventário público permanecem locais.

143/143 testes focais e de publicação passaram nesta execução. O verificador aprovou 200 arquivos e zero achados nos padrões de segredos. O pacote extraído aprovou igualdade com os arquivos de origem, integridade ZIP, sintaxe e recursos MV3. Sem novas alterações funcionais.

main e a tag anotada v1.0.11 foram confirmadas remotamente no commit final. Release publicada com ZIP de 6514474 bytes e checksum. Digest remoto do ZIP corresponde ao SHA-256 local 96d5febdce57cf5b1f947e92960aee578abc134f04c865cff82453784016a46c.

Release https://github.com/pinguelanarosca/FalaMermo/releases/tag/v1.0.11
Commit https://github.com/pinguelanarosca/FalaMermo/commit/dd3d8b3d2b1090699a88fdb3d4aa0d7dc3815bca
Artefato https://github.com/pinguelanarosca/FalaMermo/releases/download/v1.0.11/FalaMermo-v1.0.11.zip

As pendências reais anteriormente registradas continuam abertas e constam das notas. Não houve recarga ou reinstalação. A falha inicial de push por caminho obsoleto do credential helper foi resolvida com configuração somente no comando, usando gh instalado.
