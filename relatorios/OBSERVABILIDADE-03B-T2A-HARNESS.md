# OBSERVABILIDADE-03B-T2A — Harness Chrome

EXECUTADO: correção limitada ao controlador Chrome e sondagens em perfil temporário exclusivo. Asserções, cenários e implementação não foram alterados.

NÃO VERIFICADO: causa exata do erro original de `sendMessage`. O log não identifica o contexto exato. A espera antiga terminou com a página correta ainda em `loading`, embora nessa amostra o runtime já estivesse presente; a ligação direta com o erro anterior permanece indeterminada. A correção aguarda URL exata e carregamento completo no target correto.

VERIFICADO: o preflight carregou a extensão, confirmou ID e runtime nas duas páginas e recebeu resposta real de estado `success: true`, `phase: disabled`; o stderr capturado estava vazio. Uma primeira consulta retornou `busy`, tratada com espera limitada antes da resposta válida. O preflight não executa os cenários.

A limpeza anterior reproduziu `ENOTEMPTY`; a espera apenas pelo processo principal deixava uma janela de concorrência. A correção encerra e aguarda o grupo próprio, preserva o perfil se houver processos ativos e aplica tentativas limitadas de remoção. VERIFICADO: perfil da sondagem final removido. O processo escritor específico do erro anterior não foi identificado.

Isolamento: perfil temporário novo, CDP por pipe e resolução externa bloqueada. Nenhuma bateria funcional, teste Node, build ou lint foi executado. Os 21 cenários e a infraestrutura funcional permanecem NÃO VERIFICADOS.

Sondagem: `node tests/diagnostics-trace-chrome.cjs --preflight`. Retomada posterior: `node tests/diagnostics-trace-chrome.cjs`.
