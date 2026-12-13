# 01.3B-T2 | Execução dos testes existentes da infraestrutura

## Insumos
- [Relatório dos 37 testes e cenários](../relatorios/OBSERVABILIDADE-03B-T1-TESTES.md).
- [Especificação da infraestrutura](OBSERVABILIDADE-01.3B-INFRAESTRUTURA.md).

## Objetivo
Executar exclusivamente os testes já preparados, obter evidência objetiva e preservar os resultados. A cobertura incompleta de T1 não impede esta rodada preliminar, mas impede homologação integral. Não completar cobertura, diagnosticar causas profundas ou corrigir falhas nesta etapa.

## Segurança e pré-condições
Projeto e testes somente leitura. Escrita restrita ao diretório externo autorizado para evidências/relatório e ao perfil temporário exclusivo criado pelo harness. Antes de iniciar Chrome, conferir pontualmente no harness que a página de testes roda exclusivamente em perfil novo e isolado: ela apaga o banco diagnóstico do perfil em que é acionada. Não reutilizar sessão, perfil, porta de depuração ou processo pessoal. Conferir que resolução externa está bloqueada e que a limpeza fica restrita ao diretório temporário próprio. Se isolamento não puder ser confirmado, não executar o harness Chrome; registrar o bloqueio e conservar os resultados Node. Não usar Gemini, credenciais reais ou microfone real. Verificar disponibilidade de Node, Chrome e espaço suficiente sem instalar dependências ou limpar arquivos alheios.

## Execução
Na raiz do projeto, executar sequencialmente, preservando stdout, stderr, código de saída e duração de cada comando:
```sh
node --test tests/diagnostics-trace-schema.test.cjs tests/diagnostics-trace-producer.test.cjs
node tests/diagnostics-trace-chrome.cjs
```
O segundo comando depende do isolamento confirmado, não da aprovação do primeiro. Usar FALAMERMO_CHROME somente para apontar ao executável local existente se necessário. Não modificar harness ou implementação para fazê-los passar. Não executar a suíte completa, lint, build, benchmark, outras baterias ou repetição de falhas funcionais. Admite-se uma única nova tentativa por impedimento ambiental claramente identificado e resolvido sem modificar código ou elevar privilégios; preservar ambos os resultados. Interromper cenário travado com encerramento apenas dos processos próprios, registrar timeout e evidência.

## Entrega
Relatório local integral OBSERVABILIDADE-03B-T2-RESULTADOS.md e logs em diretório externo autorizado. Informar ambiente, comandos efetivos, códigos de saída, duração, contagens reais de aprovados, falhos, ignorados e não executados, identificadores de cada cenário com evidência de falha, distinção entre falha funcional, falha de harness e impedimento ambiental quando diretamente demonstrável. Não converter ausência de resultado em aprovação. Indicar as lacunas de T1 ainda não cobertas, inclusive MV3 real, escopo/autorização, concorrência, limites, ACK no IPC, canários persistidos e comparação operacional. Não atribuir causas sem evidência. Não declarar homologação.
Publicar exclusivamente relatório sanitizado em relatorios/OBSERVABILIDADE-03B-T2-RESULTADOS.md no repositório de orquestração. Não publicar logs brutos, código, caminhos pessoais ou segredos. Não fazer commit no projeto.
No chat somente status, aprovados/falhos/não executados, link do relatório e bloqueios. Encerrar após a execução e entrega.
