# 01.5 | Conclusão funcional da observabilidade

## Objetivo e autorização
O operador autorizou concluir o trabalho iniciado, com qualidade e menos granularidade. Esta é uma execução corretiva consolidada: diagnóstico dirigido, correção dos pontos comprovadamente relacionados aos bloqueios, testes e verificação final na mesma sessão. Não separar em novas instruções de diagnóstico, implementação e regressão. Não encerrar apenas com relatório de hipótese ou sintaxe se houver caminho seguro para concluir. Não ampliar para outras funcionalidades.

## Insumos
- [Validação final com bloqueios](../relatorios/OBSERVABILIDADE-04-VALIDACAO-FINAL.md), referência principal, incluindo correções necessárias e limitações.
- [Entrega das unidades 4–8](../relatorios/OBSERVABILIDADE-03C-CONCLUSAO-LOGS.md).
- [Especificação consolidada](OBSERVABILIDADE-01.3C-CONCLUSAO-LOGS.md).
- [Regressão anterior](../relatorios/OBSERVABILIDADE-03B-T5-REGRESSAO.md).
- Evidências integrais locais da validação em Downloads. Usar o projeto atual, já modificado pelas unidades 1–8; identificar hashes dos arquivos afetados antes de editar. Não repetir checkpoint, inventário ou arquitetura. Preservar checkpoint original e alterações anteriores.

## Trabalho obrigatório
### 1. Contrato direcional
Investigar e corrigir a regressão comprovada no validador: directionSeq é aceito na fase observed, contrariando a asserção existente (diagnostics-trace-schema.js:178 e tests/diagnostics-trace-schema.test.cjs:77–83, referências da validação). Preservar o contrato e o teste. Se eventos wire.frame precisarem de ordinal de tentativa ou falha local, usar campo específico ou fase explícita compatível, sem aceitar directionSeq indiscriminadamente. Verificar os produtores dependentes e distinguir envio local de resposta remota. Não flexibilizar asserções para aprovar.

### 2. Vínculo offscreen
Localizar por sondagem dirigida a primeira fronteira que impede associação/autorizações do produtor offscreen no ensaio real. Conferir ciclo de tarefa, emissão/recebimento de grant, remetente/documento, role, jobId, prazo, estado de autorização, abertura do Port, admissão e confirmação pelo escritor. Usar metadados sintéticos e temporários de diagnóstico, sem registrar segredos. A ausência de eventos está comprovada; a causa ainda não.
Corrigir a menor causa efetivamente demonstrada, mantendo a autorização explícita, validação do remetente, limites, revogação, fencing, recibo pós-commit e separação operacional. Não aceitar indiscriminadamente remetentes, não aumentar prazo/limite por tentativa cega, não desabilitar proteções nem mover escritor para outra arquitetura. Quando uma associação falhar, tornar a perda observável por lacuna/status, não mascarar ausência de cobertura. Remover sondagens temporárias ao concluir.
Validar com a extensão completa que o produtor offscreen realmente é associado à tarefa STT/TTS e que eventos originados no fluxo real, não fabricados pela fixture diretamente no banco, chegam à Central. No STT, observar setup efetivo (idioma/modelo), ordinais do protocolo, hipóteses por réplica, decisão, merge, revisão e editor, com PCM correlacionável quando autorizado. No TTS, confirmar etapas de offscreen e PCM autorizado, além da reprodução observada. Assinalar fronteiras não observáveis ou recortadas.

### 3. Ensaio STT e preservação do motor
Corrigir o harness focal tests/observabilidade-validacao-final.cjs apenas onde o relatório demonstra problema de oráculo ou preparação: assinatura da API, disponibilidade de loopback, ordem assíncrona da resposta simulada após fim de áudio, espera por término e ACK real de inserção. Preservar estímulos, asserções e requisitos; não fabricar transcrição no banco, não injetar diretamente resultados no editor para aprovar, não substituir o VAD ou arbitragem por mocks. O provedor simulado deve exercitar a rota real da extensão.
Primeiro estabelecer um percurso determinístico completo com coleta desligada; repetir os mesmos estímulos com coleta ligada, usando tarefas/perfis limpos e condições equivalentes. Comparar bytes de áudio efetivamente enviados, fronteiras relevantes, resultados de VAD, texto final, arbitragem e confirmação de inserção. O ensaio anterior não comprovou equivalência; não atribuir a diferença ao diagnóstico sem evidência. Se persistir falha, distinguir problema de fixture, infraestrutura de logs ou motor preexistente com evidência focal. Corrigir somente defeitos introduzidos pela observabilidade e ligados a estes bloqueios; alterações na lógica do motor, correção linguística, política de VAD, réplicas, recuperação ou reprodução fora desse escopo exigem decisão do operador. TTS: comparar até o estado de reprodução e PCM autorizado, sem alegar reprodução acústica se não observada.

## Verificação consolidada
Executar uma regressão final após as correções:
- node --test tests/diagnostics-trace-schema.test.cjs tests/diagnostics-trace-producer.test.cjs
- node tests/diagnostics-trace-chrome.cjs (manter fixture direta isolada da extensão completa).
- Ensaios focais corrigidos STT/TTS e Central em perfil descartável, com provedor simulado, áudio sintético, autorização ligada/desligada e recortes por tarefa, bloco, réplica, sessão e revisão quando houver dados. Conferir exportação ZIP32 local, integridade, referências e ausência de conteúdo proibido; usar volumes pequenos. Verificar revogação, ausência de retrocoleta, isolamento de remetentes e canários no novo percurso offscreen. Os ZIPs anteriores já passaram; revalidar somente integração afetada.
- Executar os testes existentes diretamente afetados pelo diff, sob o escopo de módulos correto (CommonJS/ESM conforme o harness existente), sem modificar package.json de produção para mascarar incompatibilidade. Não repetir a chamada indiscriminada dos 314 casos que sofreu interferência de carregamento. Informar contagens reais, comandos e limitações; não somar os 83 casos recuperados ao resultado anterior como bateria única.
Pode executar testes focais durante o diagnóstico e a correção, com iterações limitadas a evidências concretas. Não insistir em loops sem progresso. Se uma falha nova for detectada, corrigir na mesma sessão apenas se for consequência comprovada da alteração atual ou necessária a estes três pontos; verificar novamente o trecho afetado. Não iniciar T6, nova auditoria, ensaio prolongado de desempenho, refatoração geral ou homologação de recursos não relacionados.

## Permissões
Escrita no projeto restrita a schema/produtores/coordenador/hooks e pontos de integração offscreen estritamente necessários à correção comprovada, e aos testes/harnesses relacionados. Leitura do restante do projeto, checkpoint e evidências. Relatórios, logs, exportações sintéticas e perfis temporários em destinos autorizados. Não alterar a distribuição dist nem implantar no Chrome pessoal. Não usar microfone real, Gemini externo, credenciais reais, perfil pessoal ou dados de outros usuários; testes somente em Chrome temporário exclusivo, CDP isolado, rede externa bloqueada, servidor local quando necessário. Confirmar espaço, respeitar limites existentes e limpar apenas os processos/diretórios próprios. Sem dependências novas, elevação de privilégios, commit/push de código ou mudanças arquiteturais. Proteger dados: nenhuma publicação de áudio, transcrição, payload, ZIP, logs brutos ou segredos.

## Critério para concluir
Não confundir correção implementada com verificação. Demonstrar, com resultados atuais:
1. Contrato direcional preservado e regressões focadas aprovadas.
2. Offscreen associado, logs reais de STT e TTS disponíveis e correlacionáveis, cobertura e lacunas honestas.
3. STT conclui e insere texto nos dois modos sob o mesmo estímulo, sem diferença operacional indevida demonstrada; TTS mantém o percurso observado.
4. Consulta e exportação do novo percurso funcionam, com autorização/privacidade preservadas.
Se faltar algum critério, registrar a causa comprovada ou limite de evidência, o que foi corrigido e o impedimento remanescente. Não declarar pronto se houver bloqueio essencial. Limitações de Gemini real, instalação ativa, MV3 sob carga prolongada, quota física e desempenho prolongado continuam explicitamente não verificadas; não transformá-las em novos gates para uso local controlado quando os ensaios essenciais passarem.

## Entrega única
Relatório integral local OBSERVABILIDADE-05-CONCLUSAO-FUNCIONAL.md: causa dos três pontos, alterações e hashes, testes/comandos, comparação desligado/ligado, amostra estrutural sanitizada de eventos e exportação, critérios atendidos, evidências, limitações e recomendação objetiva de uso local controlado. Publicar versão sanitizada em relatorios/OBSERVABILIDADE-05-CONCLUSAO-FUNCIONAL.md no repositório de orquestração, inclusive em caso parcial ou bloqueado. Confirmar publicação. No chat somente status, correções, contagens, link e bloqueios. Não iniciar outra etapa.
