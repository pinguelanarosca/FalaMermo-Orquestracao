# 01.3B-T1 | Criação de testes da infraestrutura

## Insumos
- [Especificação 01.3B](OBSERVABILIDADE-01.3B-INFRAESTRUTURA.md).
- [Relatório da implementação](../relatorios/OBSERVABILIDADE-03B-INFRAESTRUTURA-RETOMADA.md).
- [Checkpoint original](../relatorios/OBSERVABILIDADE-03A-CHECKPOINT.md).

## Objetivo
Criar testes independentes, reproduzíveis e direcionados exclusivamente às unidades 1–3 já implementadas. Não executar testes nesta etapa. O relatório da implementação é insumo, não comprovação de comportamento. Usar os contratos da especificação como oráculos, e não adaptar expectativas a defeitos observados. A árvore atual inclui o contrato inicial e as alterações da retomada; não exigir identidade com o checkpoint anterior à implementação.

## Cobertura obrigatória
1. Esquema: papéis, versões, campos aninhados, valores inválidos, IDs e sequências, causalidade, offsets, rejeições com lacunas e canários sintéticos de credenciais. Testar ausência de conteúdo proibido no IPC, persistência, erros e logs. Não usar credenciais reais.
2. Persistência: IndexedDB real em perfil isolado para a etapa futura; ACK somente depois de commit, abort, ACK perdido, retry idempotente, dedup parcial, conflito de identidade, blobs ausentes, integridade, índices e commitFence, fencing de escritor antigo, transação com quota injetada, reabertura segura.
3. MV3: suspensão/reinício do SW e perda de contexto antes e depois de commit, retomada de recibos, lacunas e cauda incerta, autorização válida durante suspensão versus recarga/atualização/reinício do navegador. O escritor implementado reside no SW em vez de offscreen: testar especificamente se o ciclo de vida permite cumprir os contratos, sem keepalive artificial.
4. Autorização: desligado por padrão, próxima tarefa consumida uma vez, tarefa ativa, janela e expiração, autorização TTS separada, papel e vínculo de documento, emissor não autorizado, revogação concorrente, drenagem limitada a 3 s com fronteira comprovada, exclusão bloqueada e recuperação. Não captar conteúdo real.
5. Limites: filas, trânsito, créditos e cópias, reserva de controle, payload fatiado, até dois lotes por origem, pressão, quota indisponível, redução de limite, TTL, pins e exclusão somente do banco diagnóstico. O relatório introduz teto de quatro origens: testar quinta origem e concorrência de superfícies, ausência de omissão silenciosa, lacunas e isolamento operacional. Não pressupor que quatro origens são suficientes para toda instrumentação futura.
6. Integração: carregamento das superfícies existentes, mensagens privilegiadas, estado visível, associação de tarefa e coleta desativada, nenhuma alteração de fluxo operacional ou criação de microfone/offscreen adicional. Fixtures sintéticas pequenas, respostas controladas. Comparar comportamento operacional desligado com checkpoint quando viável. Não corrigir as 18 falhas anteriores nem confundir baseline com regressão nova.

## Operações autorizadas
Ler somente módulos e harnesses necessários, criar arquivos novos de teste/harness/fixtures exclusivamente em tests/ (preferir nomes exclusivos diagnostics-trace-*), documentar comandos exatos para execução posterior, dependências existentes, cenários e oráculos. Caso um harness existente necessite alteração, registrar necessidade em vez de editar. Identificar cobertura impossível com APIs atuais sem corrigir implementação. Preparar execução focada e testes Chrome isolados sem iniciar processos agora. Limitar futuros volumes ao espaço disponível; sem downloads, dados reais ou perfis pessoais.

## Proibições
Não editar arquivos de produção, manifestos, dependências, testes existentes, checkpoint ou dist. Não executar testes, lint, build, benchmarks, navegador, scripts de homologação ou chamadas Gemini. Não instalar dependências, corrigir código, implementar instrumentação/exportação, ampliar escopo ou fazer commit/push no projeto. Não publicar código, fixtures sensíveis, logs brutos ou caminhos pessoais. Se acesso de escrita aos testes não estiver autorizado, registrar bloqueio.

## Entrega
Relatório integral local OBSERVABILIDADE-03B-T1-TESTES.md no diretório autorizado; publicar versão sanitizada em relatorios/OBSERVABILIDADE-03B-T1-TESTES.md deste repositório. Identificar arquivos criados, cenários/oráculos, comandos exatos e pré-condições para a execução mecânica posterior, cobertura ausente e limitações. Todos os testes novos permanecem NÃO EXECUTADOS. Não alegar aprovação. No chat somente status, link, número de testes/cenários criados e bloqueios. Encerrar.
