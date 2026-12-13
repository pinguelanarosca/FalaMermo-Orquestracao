# 01.3B-T6 | Complemento focal de testes de integração

## Insumos
- [Regressão aprovada](../relatorios/OBSERVABILIDADE-03B-T5-REGRESSAO.md).
- [Especificação unidades 1–3](OBSERVABILIDADE-01.3B-INFRAESTRUTURA.md).
- [Implementação](../relatorios/OBSERVABILIDADE-03B-INFRAESTRUTURA-RETOMADA.md).
- [Cobertura anterior](../relatorios/OBSERVABILIDADE-03B-T1-TESTES.md).

## Objetivo
Criar uma bateria complementar curta e independente para os riscos críticos ainda não exercitados, antes de conectar produtores reais. Os 16 resultados históricos Node e 21 resultados Chrome atuais são aceitos no escopo de seus oráculos; não repetir sua criação nem reabrir o diagnóstico FENCED. Não homologar integralmente a infraestrutura.

## Cobertura prioritária obrigatória
Usar a extensão completa em perfil Chrome temporário exclusivo, com o SW real e o banco real. Preservar a separação de origem da fixture direta aprovada. Dados e tarefas exclusivamente sintéticos. Não criar microfone nem chamar provedores.
1. Ciclo MV3: estabelecer escopo autorizado e origem sintética vinculada; observar suspensão/terminação e reinicialização efetiva do SW, reconciliação de geração, recibos e lacunas, incluindo perda de ACK antes/depois de commit quando controlável pelo harness. Testar retenção da autorização durante suspensão válida versus invalidação após recarga/reinício. Confirmar o lifecycle observado, não simular reinício com mera reabertura de store.
2. Autorização e sigilo: próxima tarefa consumida uma vez, tarefa ativa e janela por tipo, vínculo real de origem/documento e rejeição de remetente não autorizado; revogação concorrente com corte e drenagem <=3 s, sem novo conteúdo fora do escopo. Canários sintéticos em campos proibidos e objetos aninhados; conferir ausência no IPC observável, banco e logs. Não ampliar allowlists para fazer testes passar.
3. IPC/atomicidade e pressão: caminho real produtor-Port-coordenador-store, ACK somente após commit observável, retry com identidade estável e perda explícita; concorrência de origens reais/sintéticas vinculadas, quinta origem, limite global, dois lotes em trânsito, reserva de controle e pressão controlada. Nenhum descarte silencioso. Proteger orçamento de disco e RAM: usar limites reduzidos configuráveis e falhas controladas, sem esgotar quota ou disco físicos.
4. Isolamento operacional: coleta desligada não cria coleta nem offscreen adicional, não altera o fluxo de tarefas existente. Exercitar por fixtures sintéticas e comparação focal com checkpoint se viável sem alterar arquivos de produção. Não usar perfil instalado/ativo.

## Estratégia e limites
Agrupar verificações correlatas em poucos cenários independentes, com oráculos explícitos e resultado individual. Priorizar contratos de segurança, autorização e recuperação; não inventar cobertura se a observabilidade das fronteiras for insuficiente. Usar eventos sintéticos permitidos pelo esquema atual, sem adicionar instrumentação de áudio/STT/TTS. Se houver requisito que não possa ser exercitado com a interface existente, documentar o ponto de teste mínimo necessário e a razão, sem implementar alteração de produção. Registrar separadamente os itens secundários ainda pendentes: todos os índices, quarentena completa, quota física, desempenho/carga prolongada e validação do fluxo operacional completo. Estes serão considerados na homologação posterior, não omitidos.

## Permissões
Código de produção, manifesto, dependências, dist, checkpoint e testes anteriores somente leitura. Criar novos arquivos de testes/harness/fixtures em tests/, com nomes exclusivos diagnostics-trace-integration-*. Não editar os testes aprovados. Reutilizar dependências existentes; preparar controlador autônomo que confirme isolamento e identidade antes de abrir páginas, bloqueie resolução externa, preserve evidências e limpe apenas processos e diretórios temporários próprios. Não reutilizar perfil pessoal: exclusões diagnósticas só em perfil descartável. Nenhuma execução de Chrome, teste, lint, build, benchmark ou instalação nesta etapa. Não corrigir produção nem ampliar escopo; não fazer commit no projeto. A execução será delegada separadamente.

## Entrega
Relatório local OBSERVABILIDADE-03B-T6-TESTES-INTEGRACAO.md e versão sanitizada em relatorios/OBSERVABILIDADE-03B-T6-TESTES-INTEGRACAO.md. Informar arquivos criados, cenários/oráculos, comandos exatos, pré-condições, riscos, cobertura faltante e eventuais bloqueios. Distinguir criado de executado; todos os novos testes permanecem NÃO EXECUTADOS. Publicar mesmo em caso de entrega parcial/bloqueio e confirmar publicação. Não publicar código, logs brutos, caminhos pessoais ou segredos. No chat somente status, número de cenários, link e bloqueios. Encerrar.
