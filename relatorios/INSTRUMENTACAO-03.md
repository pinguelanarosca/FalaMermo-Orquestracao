# INSTRUMENTAÇÃO-03 — Retomada e homologação

**NÃO HOMOLOGADO / PARCIAL:** o produtor mantém lotes sem recibo após cinco segundos e continua o retry com identidade estável. O Decision registra o corpo textual construído para a requisição e observa assincronamente, por cópia da resposta, corpos textuais de sucesso ou erro. A leitura permanece sujeita a interrupção, redação e limites de fila; não são preservados os bytes e cabeçalhos HTTP originais.

**VERIFICADO:** após a última alteração, 67 testes Node e 21 cenários Chrome isolados passaram. Três ditados com provedor e dados sintéticos produziram ZIPs íntegros; cada exportação vinculou requisição, resposta e resultado de uma decisão de aceitação e permitiu reconstruir um campo longo sintético. Um teste unitário cobriu corpo de erro sintético, rejeição e retranscrição. Uma barreira CDP corrigida no harness permitiu testar interrupção do service worker durante transação e observar lacuna de cauda desconhecida.

**PENDENTE:** captura e saneamento integrais em todos os casos, justificativas de todas as rejeições, todas as hipóteses e transformações, inserção, identificação inequívoca do build, dependências de finalização e reconstrução causal completa. O retry não garante retenção sob interrupção antes de persistência, indisponibilidade prolongada ou esgotamento de memória. O clone pode aumentar recursos; um microensaio sintético mediu custo adicional e não comprova desempenho em carga real. Não foi comprovado impedimento externo absoluto.

Nenhuma recarga, reinstalação ou commit do código oficial foi realizada. O relatório detalhado, checkpoint e evidências sintéticas permanecem locais.
