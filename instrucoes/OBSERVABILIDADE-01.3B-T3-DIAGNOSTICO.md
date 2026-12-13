# 01.3B-T3 | Diagnóstico das duas falhas FENCED

## Insumos
- [Resultados Chrome](../relatorios/OBSERVABILIDADE-03B-T2B-RESULTADOS-CHROME.md).
- [Resultados Node](../relatorios/OBSERVABILIDADE-03B-T2-RESULTADOS.md).
- [Especificação da infraestrutura](OBSERVABILIDADE-01.3B-INFRAESTRUTURA.md).
- [Relatório da implementação](../relatorios/OBSERVABILIDADE-03B-INFRAESTRUTURA-RETOMADA.md).

## Objetivo
Diagnosticar os dois cenários que retornaram FENCED: 3 (deduplicação parcial não fecha buraco de sequência) e 4 (eventId com bytes distintos preserva original e registra conflito). Há 35 resultados aprovados acumulados, 2 falhos e nenhuma ausência de resultado na bateria preparada. A cobertura continua incompleta. Não corrigir nesta execução.

## Operações autorizadas
1. Ler os logs e metadados locais da execução T2B, os dois cenários e suas fixtures, e o código de produção estritamente relacionado ao escritor, à aquisição de geração e à deduplicação.
2. Rastrear o caminho exato que produz FENCED. Comparar geração esperada, geração persistida, identidade do escritor, escopo e ordem de transações; verificar se os cenários compartilham estado residual, reabrem conexão, usam geração antiga, concorrem com o coordenador ou acionam outro escritor. Essas são hipóteses, não causas estabelecidas.
3. Distinguir rejeição legítima de escritor obsoleto, defeito de preparação/isolamento dos cenários e defeito de produção. Verificar se a rejeição antecede a lógica de deduplicação e se a mesma causa explica os dois casos. Citar arquivos e linhas locais e evidências efetivamente observadas. Não presumir que remover FENCED resolva.
4. Propor a menor correção para a causa comprovada, indicando arquivos, alterações e efeitos colaterais. Preservar fencing, atomicidade, idempotência, buracos de sequência e conflitos de identidade. Não modificar expectativas para esconder defeitos. Se a análise estática não estabelecer a causa, indicar uma única sondagem focal necessária, com valores que ela deverá observar e condições de isolamento; não executá-la nesta etapa.
5. Especificar regressão focal posterior dos dois casos e do cenário de fencing de escritor antigo. Registrar, sem resolver agora, as lacunas de cobertura anteriores e a divergência arquitetural do escritor no SW.

## Permissões
Projeto, testes, checkpoint e logs de execução somente leitura. Escrita exclusivamente no relatório externo autorizado. Não editar produção, fixtures ou asserções; não executar testes, Chrome, build, lint ou benchmarks; não instalar dependências, acessar perfil pessoal, usar áudio ou Gemini, corrigir falhas ou iniciar instrumentação. Não fazer commit no projeto. Não ampliar o diagnóstico para uma nova auditoria geral.

## Entrega
Relatório local OBSERVABILIDADE-03B-T3-DIAGNOSTICO.md. Classificar cada achado como comprovado, hipótese ou não verificável; indicar causa de cada falha, evidências, correção proposta ou sondagem indispensável e regressão. Publicar somente versão sanitizada em relatorios/OBSERVABILIDADE-03B-T3-DIAGNOSTICO.md no repositório de orquestração, sem código integral, logs brutos, caminhos pessoais ou segredos. No chat somente status, causa demonstrada ou indeterminada, link e bloqueios. Encerrar.
