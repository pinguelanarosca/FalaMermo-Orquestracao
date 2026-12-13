# 01.3B — Retomada da infraestrutura

## Insumos obrigatórios
- [Especificação integral 01.3B](OBSERVABILIDADE-01.3B-INFRAESTRUTURA.md).
- [Relatório parcial](../relatorios/OBSERVABILIDADE-03B-INFRAESTRUTURA.md).
- [Checkpoint original](../relatorios/OBSERVABILIDADE-03A-CHECKPOINT.md).

## Retomada
A entrega anterior criou apenas diagnostics-trace-schema.js, isolado e não carregado. Nenhum impedimento técnico foi apurado. As unidades 1–3 permanecem incompletas.

Esta instrução altera somente a pré-condição de identidade e o destino da entrega publicados na especificação original: comparar a árvore atual com o manifesto do checkpoint, aceitando como alteração prevista exclusivamente o novo diagnostics-trace-schema.js. Não exigir identidade integral com a base anterior à edição. Preservar o checkpoint e o trabalho existente. Se houver diferenças não explicadas, documentar e bloquear intervenções até autorização. Não refazer inventário, arquitetura ou checkpoint.

## Execução autorizada
Concluir as unidades 1–3 da especificação original, aproveitando o módulo existente.
1. Completar o contrato: validação por tipo/papel, causalidade, intervalos de rejeição e proteção de dados.
2. Implementar escritor IndexedDB, fila, bridge, fencing, atomicidade, recibos, deduplicação, blobs, checkpoints, lacunas, retomada e interfaces de consulta.
3. Implementar autorização, capacidade, revogação, drenagem, retenção diagnóstica, exclusão e controles mínimos, integrando os módulos necessários.

Progredir diretamente de uma unidade à seguinte dentro deste escopo, sem encerrar apenas por concluir um módulo. A entrega parcial não constitui critério de conclusão. Não gastar a execução replanejando ou produzindo documentos intermediários. Não declarar concluído enquanto houver requisitos de implementação pendentes; se a execução for realmente interrompida, indicar causa concreta, arquivos e ponto exato de retomada.

Todas as proibições originais permanecem: não criar nem executar testes, lint ou build; não acessar perfil pessoal, Gemini ou áudio real; não modificar o motor STT/TTS, bancos operacionais ou checkpoint; não implementar unidades 4–8; não fazer commit no código. Não ampliar permissões.

## Entrega
Atualizar o relatório local OBSERVABILIDADE-03B-INFRAESTRUTURA.md com o histórico da entrega parcial e o resultado consolidado. Publicar uma nova versão sanitizada em relatorios/OBSERVABILIDADE-03B-INFRAESTRUTURA-RETOMADA.md, preservando o relatório parcial anterior. Identificar arquivos, interfaces, critérios atendidos, pendências e limitações. Não declarar comportamento dinâmico verificado.

No chat somente status, link do relatório, quantidade de arquivos alterados e bloqueios. Encerrar após concluir as três unidades ou diante de impedimento concreto.
