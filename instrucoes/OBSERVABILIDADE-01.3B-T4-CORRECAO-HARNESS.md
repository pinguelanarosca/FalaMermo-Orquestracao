# 01.3B-T4 | Correção do isolamento da bateria IndexedDB

## Insumos
- [Sondagem T3A](../relatorios/OBSERVABILIDADE-03B-T3A-SONDAGEM.md).
- [Diagnóstico T3 e oráculos](../relatorios/OBSERVABILIDADE-03B-T3-DIAGNOSTICO.md).
- [Resultados T2B](../relatorios/OBSERVABILIDADE-03B-T2B-RESULTADOS-CHROME.md).

## Objetivo
Corrigir a interferência demonstrada na T3A: a fixture direta e o SW adquiriram gerações no mesmo banco, e a guarda rejeitou legitimamente a fixture obsoleta. A cronologia histórica de T2B permanece indeterminada. Não corrigir o fencing de produção, não suprimir FENCED e não alterar a arquitetura.

## Operações autorizadas
1. Ajustar exclusivamente o harness Chrome novo da T1 (tests/diagnostics-trace-chrome.cjs e, se indispensável, seus auxiliares novos de fixture) para executar a bateria direta do escritor em origem isolada, sem coordenador de produção nessa origem. Usar o módulo de produção real, idêntico em bytes, com IndexedDB real. Uma extensão de fixture mínima com ID/origem distinto é uma opção; se usada, criá-la exclusivamente no diretório temporário próprio do harness, com manifesto mínimo sem SW de produção, sem modificar o manifesto original. Verificar a separação efetiva das origens/IDs e preservar a fixture direta.
2. Manter as verificações de integração na extensão completa, com seu SW real e banco próprio. Não desativar a recuperação do coordenador real, nem substituir IndexedDB por mock. Não transferir bancos entre origens. Manter os 21 cenários, seus oráculos, dados sintéticos e distinção entre bateria direta e integração.
3. Preservar os cenários 3 e 4 integralmente. No cenário 9, de fencing deliberado, fortalecer exclusivamente a asserção já identificada como insuficiente no T3: exigir rejeição especificamente FENCED e verificar ausência de efeitos parciais da escrita rejeitada e possibilidade de escrita pelo novo proprietário. Não alterar as demais asserções para acomodar falhas. Documentar essa ampliação do oráculo separadamente.
4. Preparar comando de regressão dos 21 cenários. Manter o preflight, isolamento por perfil temporário exclusivo, CDP por pipe, bloqueio de resolução externa, encerramento e limpeza restritos aos processos e diretórios próprios. Se houver mais de uma extensão temporária, identificar explicitamente seus IDs/targets. Falhas de origem ou isolamento devem impedir execução, não gerar aprovação.
5. Conferir estaticamente o diff e registrar hashes dos arquivos alterados e do módulo de produção preservado. Não executar testes nesta etapa; a regressão será delegada separadamente.

## Restrições
Produção, checkpoint, dist, testes Node e evidências anteriores somente leitura. Escrita somente nos arquivos de teste Chrome novos da T1 necessários à correção, e no relatório externo autorizado. Não modificar código de produção, banco operacional, manifesto original, dependências, testes preexistentes ou mecanismo de fencing. Não executar Chrome, testes, lint, build ou benchmark. Não instalar dependências, elevar privilégios, acessar perfil pessoal, áudio ou Gemini, nem fazer commit no código. Não iniciar instrumentação. Registrar necessidade de correção fora do escopo se encontrada; não improvisar.

## Entrega
Relatório integral local OBSERVABILIDADE-03B-T4-CORRECAO-HARNESS.md e versão sanitizada em relatorios/OBSERVABILIDADE-03B-T4-CORRECAO-HARNESS.md. Descrever arquivos alterados, isolamento por origem, preservação do módulo real, oráculo fortalecido do cenário 9, comando exato da regressão, limitações e bloqueios. Comportamento dinâmico permanece NÃO VERIFICADO até regressão. Publicar apenas relatório sanitizado, sem código, logs brutos, caminhos pessoais ou segredos. Mesmo se houver bloqueio, publicar o resultado disponível e confirmar publicação. No chat somente status, link, arquivos alterados e bloqueios. Encerrar.
