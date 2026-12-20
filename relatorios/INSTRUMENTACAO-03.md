# INSTRUMENTAÇÃO-03 — Homologação por requisito

**NÃO HOMOLOGADO / PARCIAL:** foram preservadas as intervenções anteriores e adicionados fragmentos correlacionados para campos textuais longos ao fluxo e exportador existentes. Uma requisição sintética longa foi reconstruída a partir de cinco fragmentos em cada um de três ZIPs de ensaio. Isso não comprova reconstrução causal integral.

**FALHOU:** uma repetição ponta a ponta apresentou lacunas `batch-timeout` na origem de conteúdo. Outra repetição passou; a causa da falha não foi determinada e a persistência de todos os eventos críticos não está garantida.

**PARCIAL / NÃO VERIFICADO:** respostas Decision originais e corpos HTTP de erro; saneamento completo; todas as origens e justificativas de rejeição; hipóteses, retranscrições, transformações e inserção; identificação inequívoca do build; correlação completa e dependências de finalização. O limite de perda anterior à transferência ou confirmação durável permanece. Não foi demonstrado impedimento externo absoluto nem implementada uma arquitetura alternativa com garantia de retenção.

**TESTES:** após a última alteração, 65 testes Node e 21 cenários Chrome isolados passaram. A execução direta dos testes de finalização foi corrigida no ambiente de módulos. O ensaio ponta a ponta utilizou exclusivamente dados sintéticos. Um microensaio de fragmentação mostrou custo adicional nesse cenário; ausência de impacto relevante em carga real permanece não verificada. Uma barreira de teste de interrupção relatada anteriormente permanece sem reparo.

Nenhuma recarga, reinstalação ou commit do projeto foi realizada. Checkpoint e evidências detalhadas permanecem locais.
