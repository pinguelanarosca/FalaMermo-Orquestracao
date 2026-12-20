# INSTRUMENTAÇÃO-02 — Trilha STT

**EXECUTADO / PARCIAL:** preservada a intervenção anterior; a trilha antecipa o envio de lacunas e registra a descrição do critério de rejeição e a origem do fallback local. Não houve recarga, reinstalação ou commit do projeto.

**BLOQUEADO:** o produtor observa perdas em memória e comunica-se assincronamente com o coordenador. Uma interrupção antes da entrega/confirmação pode eliminar a informação necessária para recuperar exatamente o motivo e o intervalo; reservas finitas também não garantem perda zero. Garantia absoluta exigiria revisar o contrato de durabilidade e seus efeitos no fluxo. O envio antecipado reduz a janela, sem eliminá-la.

A captura integral de requisições/respostas continua **NÃO CONCLUÍDA**: existe limite de texto, saneamento e a resposta é uma serialização posterior ao parsing; corpos HTTP de erro são cancelados no caminho atual. A observação de corpos arbitrários com preservação dos limites de memória, tempo e sigilo não foi demonstrada. Réplicas, transformações, retranscrições, inserção, build/configuração, correlação e dependências de finalização permanecem parcialmente cobertos.

**VERIFICADO:** 27 testes Node da trilha, 21 resultados Chrome isolados e 35 testes de finalização com carregador adaptado passaram após a última alteração. Três ditados com dados e provedor sintéticos geraram exportações ZIP íntegras; só houve fallback local do Decision e havia eventos indisponíveis. Reinício de service worker preservou eventos confirmados no ensaio isolado.

**FALHOU:** o ensaio de interrupção de transação aguardou uma sonda ausente no projeto e terminou por timeout, sem atingir a fronteira pretendida. **NÃO VERIFICADO:** reconstrução causal integral, retenção de perdas antes da confirmação, todas as rejeições e transformações, desempenho sob carga representativa e funcionamento integral em condições reais. Evidências e checkpoint foram preservados localmente.
