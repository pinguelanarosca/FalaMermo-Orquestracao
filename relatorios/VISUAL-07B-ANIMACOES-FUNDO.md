# VISUAL-07B — Animações de fundo

**EXECUTADO:** integração visual das cinco animações fornecidas em cópia isolada. O módulo foi preservado byte a byte, SHA-256 `af286813dd35268c884de83de136f126b646a22e1e852b1c8e05b9ef3a85d02b`. A extensão oficial não foi modificada.

As animações usam o espaço superior existente dos cartões expandidos, o fundo dos recolhidos e a barra vertical. O adaptador usa estados existentes, atualiza as instâncias sem remontagem e não cria captura de áudio. A intensidade dos fundos recolhidos foi ajustada para legibilidade.

**BLOQUEIO:** a amplitude PCM real normalizada de Ditado e Narração não está disponível no estado recebido pelo HUD. A conexão real exigiria disponibilizar esse dado pelo pipeline existente, fora do escopo autorizado. Na ausência dele o adaptador usa zero; portanto a reatividade ao áudio real permanece NÃO IMPLEMENTADA e NÃO VERIFICADA.

**VERIFICADO:** Chrome com perfil descartável carregou a cópia; o HUD real criou canvas para tarefa sintética. Uma fixture verificou os cinco tipos, estados ativo e standby, três superfícies, passagem de amplitude sintética ao módulo, ponteiro livre, redimensionamento, reutilização e desmontagem de canvases e movimento reduzido. A prévia foi comparada à referência. A fixture registrou zero chamadas adicionais de captura ou criação de contexto de áudio. Nenhum microfone ou provedor real foi utilizado.

**NÃO VERIFICADO:** resposta a áudio real, comparação numérica completa das dimensões e hitboxes anteriores, interação de todos os controles, suspensão fora da viewport ou em aba oculta, simultaneidade real e fluxo operacional completo. Os hashes dos arquivos oficiais afetados foram conferidos antes e depois; a comparação não cobre a árvore inteira. Prévia, diff seletivo e evidências foram preservados localmente. Nenhum código da extensão foi publicado.
