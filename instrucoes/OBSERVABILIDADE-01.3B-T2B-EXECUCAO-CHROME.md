# 01.3B-T2B | Execução dos 21 cenários Chrome

## Insumos
- [Resultados anteriores](../relatorios/OBSERVABILIDADE-03B-T2-RESULTADOS.md).
- [Correção e preflight do harness](../relatorios/OBSERVABILIDADE-03B-T2A-HARNESS.md).
- [Cenários preparados](../relatorios/OBSERVABILIDADE-03B-T1-TESTES.md).

## Objetivo
Executar exclusivamente os 21 cenários Chrome/IndexedDB e integração já preparados. O preflight confirmou comunicação e limpeza em perfil isolado, mas não comprovou a causa exata do erro original nem o funcionamento dos cenários. Os 16 testes Node aprovados não devem ser repetidos.

## Operações autorizadas
Na raiz do projeto, executar uma vez:
```sh
node tests/diagnostics-trace-chrome.cjs
```
Antes de iniciar, confirmar pontualmente que o harness atualizado mantém perfil temporário próprio, CDP por pipe, resolução externa bloqueada e encerramento restrito ao grupo de processos criado. Não usar perfil pessoal: a página de testes remove o banco diagnóstico do perfil em que roda. Usar executáveis existentes e verificar espaço disponível. Não repetir o preflight já aprovado sem evidência de mudança relevante.
Preservar stdout, stderr, código de saída, duração, resultados individuais e evidências de limpeza. Em caso de interrupção, distinguir cenários aprovados, falhos, ignorados e sem resultado. Não inferir falha funcional de erro de inicialização. Uma nova tentativa somente diante de impedimento ambiental concreto, resolvido sem alteração de código ou elevação de privilégios; preservar ambas as saídas. Encerrar apenas processos próprios se travar.

## Restrições
Código de produção, testes, checkpoint e dist somente leitura. Escrita restrita ao perfil temporário próprio e relatório/evidências externos autorizados. Não modificar harness, asserções ou implementação; não corrigir falhas, criar testes, repetir Node, executar regressão geral, lint, build ou benchmark. Não instalar dependências, acessar perfil pessoal, microfone real, Gemini ou credenciais reais. Não avançar à instrumentação. Não fazer commit no projeto.

## Entrega
Relatório local integral OBSERVABILIDADE-03B-T2B-RESULTADOS-CHROME.md no destino autorizado. Registrar comando, ambiente, contagens efetivas por categoria, evidências por cenário falho, encerramento e limitações. Se não houver resultado para todos os cenários, identificar os não verificados. Manter registradas as lacunas de cobertura de T1, especialmente MV3 real, autorização, concorrência, limites, ACK no IPC e comparação operacional. Não declarar homologação integral.
Publicar somente versão sanitizada em relatorios/OBSERVABILIDADE-03B-T2B-RESULTADOS-CHROME.md neste repositório de orquestração. Não publicar logs brutos, caminhos pessoais ou segredos. No chat somente status, contagens, link e bloqueios. Encerrar.
