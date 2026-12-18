# Registro de entregas

## 01.1 — Inventário: concluído
16 componentes mapeados. Anel de 4 MiB saturado nos dois diagnósticos anteriores: 27.143 e 47.334 descartes contabilizados. A emissão replica-arbitration é rejeitada pelo esquema operacional. Não foi determinada a origem das anomalias linguísticas. Inventário integral permanece no arquivo local OBSERVABILIDADE-01-INVENTARIO.md.

## 01.2 — Arquitetura: concluída
Manter telemetria operacional sanitizada. Modo de desenvolvimento opt-in, IndexedDB dedicado, segmentos imutáveis, recibos pós-commit, PCM em blobs referenciados, correlação por tarefa/bloco/réplica/revisão, lacunas explícitas e exportação consistente. Privacidade, revogação, limites e isolamento de desempenho obrigatórios. Nenhum teste dinâmico executado. Especificação integral permanece no arquivo local OBSERVABILIDADE-02-ARQUITETURA.md.

## 01.3A — Checkpoint: concluído e aceito
[Relatório](OBSERVABILIDADE-03A-CHECKPOINT.md): 243 arquivos, 30.765.617 bytes, comparação origem/cópia sem divergências segundo o agente. Instalação ativa não verificada. Espaço livre observado antes da cópia: 2.227.040.256 bytes.

## 01.3B — Infraestrutura: instruções publicadas
[Instruções](../instrucoes/OBSERVABILIDADE-01.3B-INFRAESTRUTURA.md). Unidades 1–3 somente; aguarda execução e autorização local. Testes e instrumentação posterior não autorizados nesta etapa.

Os registros sintéticos anteriores não substituem os documentos integrais locais.

## 01.3B — Entrega parcial, não aceita como conclusão
[Relatório parcial](OBSERVABILIDADE-03B-INFRAESTRUTURA.md): somente contrato inicial isolado, sem integração; unidades 1–3 incompletas, nenhum impedimento técnico apurado. [Retomada autorizável](../instrucoes/OBSERVABILIDADE-01.3B-RETOMADA.md). Manter as etapas seguintes bloqueadas até conclusão da infraestrutura.

## 01.3B — Implementação concluída, não homologada
[Relatório de retomada](OBSERVABILIDADE-03B-INFRAESTRUTURA-RETOMADA.md): 11 arquivos alterados nesta retomada; unidades 1–3 declaradas implementadas, comportamento não verificado. Escritor no SW em vez de offscreen e limite de quatro origens exigem validação. Próximo passo: [01.3B-T1 criação de testes](../instrucoes/OBSERVABILIDADE-01.3B-T1-CRIACAO-TESTES.md), seguida de execução separada. Instrumentação bloqueada até avaliar resultados focados.

## 01.3B-T1 — Criação parcial de testes
[Relatório](OBSERVABILIDADE-03B-T1-TESTES.md): 37 testes/cenários declarados em cinco arquivos, nenhum executado. Cobertura incompleta de MV3, autorização, concorrência, limites e demais itens descritos no relatório. Próximo passo: [T2 execução preliminar](../instrucoes/OBSERVABILIDADE-01.3B-T2-EXECUCAO.md). Homologação e instrumentação continuam bloqueadas; completar cobertura após avaliar resultados.

## 01.3B-T2 — Execução parcial
[Relatório](OBSERVABILIDADE-03B-T2-RESULTADOS.md): 16 Node aprovados, nenhuma falha de asserção, 21 Chrome sem resultado. Erro de acesso a sendMessage e ENOTEMPTY na limpeza; causa ainda não determinada. Próximo passo: [T2A desbloqueio do harness](../instrucoes/OBSERVABILIDADE-01.3B-T2A-HARNESS.md), sem correção de produção. Não repetir Node nesta retomada. Homologação bloqueada.

## 01.3B-T2A — Harness ajustado
[Relatório](OBSERVABILIDADE-03B-T2A-HARNESS.md): preflight recebeu resposta real da extensão desativada e removeu perfil temporário próprio. Causa exata do erro original não comprovada. Os 21 cenários ainda sem resultado. Próximo passo: [T2B execução Chrome](../instrucoes/OBSERVABILIDADE-01.3B-T2B-EXECUCAO-CHROME.md). Preservar 16 aprovações Node anteriores; homologação permanece bloqueada.

## 01.3B-T2B — Bateria Chrome concluída com falhas
[Relatório](OBSERVABILIDADE-03B-T2B-RESULTADOS-CHROME.md): 19 aprovados, 2 falhos FENCED nos cenários 3 e 4; nenhum ignorado ou sem resultado. Acumulado com Node: 35/37 aprovados. Causa indeterminada e cobertura incompleta. Próximo passo: [T3 diagnóstico focal](../instrucoes/OBSERVABILIDADE-01.3B-T3-DIAGNOSTICO.md). Correção, homologação e instrumentação não autorizadas nesta etapa.

## 01.3B-T3 — Diagnóstico estático concluído
[Relatório](OBSERVABILIDADE-03B-T3-DIAGNOSTICO.md): FENCED antecede deduplicação; três ramos possíveis. Interferência fixture/SW é hipótese demonstrável como possibilidade, não causa comprovada das falhas. Próximo passo: [T3A sondagem focal](../instrucoes/OBSERVABILIDADE-01.3B-T3A-SONDAGEM.md), em cópia temporária instrumentada, preservando código original. Correção e instrumentação posterior continuam bloqueadas.

## 01.3B-T3A — Sondagem concluída
[Relatório](OBSERVABILIDADE-03B-T3A-SONDAGEM.md): ambos os casos reproduziram FENCED com fixture na geração 1 e SW confirmando 2 no mesmo banco. Guarda funcionou corretamente na reprodução; causa histórica de T2B indeterminada. Próximo passo: [T4 correção exclusiva do isolamento da bateria](../instrucoes/OBSERVABILIDADE-01.3B-T4-CORRECAO-HARNESS.md), preservando produção e fortalecendo o oráculo de fencing deliberado. Regressão separada; lacunas de cobertura continuam abertas.

## 01.3B-T4 — Correção do harness implementada
[Relatório](OBSERVABILIDADE-03B-T4-CORRECAO-HARNESS.md): dois arquivos de teste alterados, origem da fixture separada, escritor real preservado e oráculo 9 fortalecido. Comportamento dinâmico não verificado. Próximo passo: [T5 regressão Chrome](../instrucoes/OBSERVABILIDADE-01.3B-T5-REGRESSAO.md). Homologação integral ainda depende das lacunas de cobertura.

## 01.3B-T5 — Regressão aprovada
[Relatório](OBSERVABILIDADE-03B-T5-REGRESSAO.md): preflight aprovado, 21/21 Chrome aprovados, incluindo 3, 4 e 9. Somados aos 16 Node históricos, 37/37 aprovados no escopo preparado, não em uma única execução. Nenhuma falha aberta nessa bateria. Próximo passo: [T6 complemento focal de integração](../instrucoes/OBSERVABILIDADE-01.3B-T6-TESTES-INTEGRACAO.md), priorizando MV3, autorização, sigilo, IPC e concorrência antes de conectar coleta real. Homologação integral não verificada.

## Decisão do operador — Concluir logs com menos granularidade
T6 suspensa; não iniciar testes complementares como gate intermediário. A autorização anterior para instrumentação estava bloqueada por decisão de orquestração agora superada pelo operador. Próxima execução consolidada: [01.3C unidades 4–8](../instrucoes/OBSERVABILIDADE-01.3C-CONCLUSAO-LOGS.md). Preservar infraestrutura existente e motor operacional; uma entrega única, seguida de validação consolidada. Lacunas de cobertura e divergência arquitetural previamente registradas permanecem não verificadas, sem aprovação implícita de mudanças arquiteturais. Não iniciar outras melhorias.

## 01.3C — Implementação das unidades 4–8 entregue
[Relatório](OBSERVABILIDADE-03C-CONCLUSAO-LOGS.md): 27 arquivos alterados, sintaxe de 23 JS e carregamento conferidos estaticamente; instrumentação, consulta e exportação implementadas. Exportador ZIP32 em volumes em vez de ZIP64 único; comportamento Chrome/STT/TTS ainda não verificado. Próximo passo: [01.4 validação funcional consolidada](../instrucoes/OBSERVABILIDADE-01.4-VALIDACAO-FINAL.md). Não abrir microetapas, não corrigir produção sem decisão do operador. T6 permanece suspensa.

## 01.4 — Validação consolidada concluída com bloqueios
[Relatório](OBSERVABILIDADE-04-VALIDACAO-FINAL.md): 15/16 Node e 21/21 Chrome; ZIPs por tarefa e bloco íntegros; TTS chegou ao estado playing nos dois modos. Falha de contrato directionSeq, ausência de associação de produtor offscreen e equivalência STT não demonstrada (mock e desfechos distintos). Não atribuir causalidade ao motor sem evidência; 293 falhas da chamada de componentes sofreram interferência do carregamento de módulos, com 83/83 casos selecionados recuperados em escopo CommonJS, contagens não cumulativas. Uso local controlado bloqueado. Próxima ação proposta, não autorizada: uma execução focal para corrigir vínculo offscreen e contrato direcional, ajustar oráculo do ensaio STT e verificar os resultados. Sem nova auditoria, sem mudanças arquiteturais. Aguardando decisão do operador.

## 01.5 — Conclusão funcional autorizada pelo operador
[Instrução consolidada](../instrucoes/OBSERVABILIDADE-01.5-CONCLUSAO-FUNCIONAL.md). Diagnóstico dirigido, correção e verificação na mesma execução: contrato direcional, associação offscreen e ensaio STT equivalente, com consulta/exportação do percurso corrigido. Sem alterações arquiteturais, melhorias paralelas ou microetapas. Aguardando relatório único; uso local controlado depende dos resultados essenciais.

## 01.5 — Observabilidade concluída e aceita no cenário controlado
[Relatório final](OBSERVABILIDADE-05-CONCLUSAO-FUNCIONAL.md): quatro critérios atendidos em ambiente isolado. Contrato directionSeq corrigido; vínculo offscreen validado por contexto ativo do Chrome e confirmação final limitada a 500 ms; contabilidade de lotes corrigida. STT concluiu com ACK de editor em ambos os modos, PCM, VAD, arbitragem e hash do texto equivalentes; TTS preservou o percurso observado. Testes: 19/19 contrato/produtor, 21/21 infraestrutura Chrome, 97/97 motor focal, 24/24 verificações focais; 6/6 ZIPs íntegros. Central: 241 eventos STT (151 offscreen) e 17 TTS (13 offscreen). Cobertura parcial explicitada: context-lost e storage-pressure no STT, redação e indisponibilidades no TTS. Uso local controlado validado no cenário descrito, não homologação integral. Gemini real, instalação ativa, saída acústica, MV3 prolongado, quota física e desempenho sustentado não verificados. Encerrada a implementação de observabilidade; nenhuma nova execução, implantação ou alteração autorizada automaticamente. T6 permanece suspensa.

## VISUAL-07B — Animações integradas em cópia de trabalho
[Relatório](VISUAL-07B-ANIMACOES-FUNDO.md): módulo preservado, cinco efeitos integrados nas três superfícies, ensaio sintético no Chrome isolado. Amplitude real indisponível no estado do HUD; reatividade STT/TTS não implementada. Projeto oficial não modificado. [Proposta 07C](../instrucoes/VISUAL-07C-REATIVIDADE-AUDIO.md): conexão passiva e limitada do nível do áudio existente, autorizável pelo operador; não implantar nem alterar o motor. Integração definitiva e aprovação visual ainda pendentes.

## VISUAL-07C — Reatividade implementada em cópia
[Relatório](VISUAL-07C-REATIVIDADE-AUDIO.md): nível PCM efêmero STT/TTS chegou às três superfícies em ensaio sintético; ausência de sinal e pausa levaram a zero; comparação focal preservou PCM do player e hash do módulo. Fluxo STT completo e provedores reais não verificados. Oficial intacta.

## VISUAL-07D — Integração definitiva autorizada
[Instruções](../instrucoes/VISUAL-07D-INTEGRACAO-OFICIAL.md). Operador optou por integrar diretamente ao projeto e instalação existentes, sem criar outro perfil ou recadastrar contas e chaves. Checkpoint, integração seletiva, regressão focal e recarga segura condicionada à ausência de tarefas ativas e preservação dos dados/logs. Aguardando execução; aprovação visual real pendente.

## VISUAL-07E — Fidelidade visual corrigida e verificada em isolamento
[Relatório](VISUAL-07E-FIDELIDADE-VISUAL.md): identidade semântica corrigida para Intérprete (#AD50E6) e Tradutor (#19D4E5), Canvas expandido de 22 para 104 px no cenário de referência, opacidade e escala revistas, movimento real em standby e ativo, reação a PCM sintético. 145/145 Node, 7/7 grupos visuais, 4/4 barra, 21/21 infraestrutura e 24/24 integração simulada aprovados. Código integrado na árvore oficial, sem commit. Microfone físico, áudio acústico, Gemini real e perfil pessoal não verificados. Não há comprovação de recarga/uso na instalação ativa após 07E; não declarar implantação concluída. Próxima ação do operador: conferir após recarga segura da extensão existente, quando não houver tarefa ativa ou coleta pendente.
