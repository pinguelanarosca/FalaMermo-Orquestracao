# 01.3B-T2A | Desbloqueio do harness Chrome

## Insumos
- [Resultado da execução T2](../relatorios/OBSERVABILIDADE-03B-T2-RESULTADOS.md).
- [Inventário dos testes T1](../relatorios/OBSERVABILIDADE-03B-T1-TESTES.md).

## Objetivo
Diagnosticar e corrigir exclusivamente o impedimento de inicialização do harness Chrome. Os 16 testes Node aprovados não precisam ser repetidos. Os 21 cenários Chrome continuam sem resultado, não constituem falhas funcionais comprovadas.

## Operações autorizadas
1. Ler o log local de T2 e os arquivos novos de harness/fixtures diagnósticos de T1. Identificar a linha, o contexto de execução e a primeira causa demonstrável de `TypeError: Cannot read properties of undefined (reading 'sendMessage')`. Conferir carregamento da extensão, ID retornado pelo CDP, URL efetiva, target/contexto de avaliação, prontidão da página e runtime e erros de inicialização. Não presumir que seja apenas uma corrida de inicialização. Consultar código de produção em leitura somente se necessário para distinguir defeito do harness de defeito da extensão.
2. Investigar também o `ENOTEMPTY` da limpeza. Garantir encerramento e espera dos processos próprios antes da remoção, com retry limitado e confinamento ao diretório temporário exclusivo. Não matar processos pessoais nem remover outros diretórios.
3. Se a causa for do harness, aplicar a menor correção nos arquivos auxiliares novos de testes Chrome da T1. Preservar todos os 21 cenários, suas asserções, entradas e oráculos. Não criar mocks para substituir APIs reais exigidas nem mascarar erros de produção. Se a causa estiver na implementação, registrar evidência e bloquear a correção de produção.
4. Usar somente sondas de inicialização focadas em perfil temporário novo, sem executar a bateria funcional completa. Demonstrar que a página correta possui runtime, que uma consulta de estado pela API esperada chega ao destinatário e que o encerramento limpa apenas o próprio perfil. Limitar tentativas ao necessário para confirmar a causa e a correção. Caso o harness não ofereça modo de sondagem, permitir um modo de preflight separado, sem executar os cenários.
5. Documentar comando exato para a próxima execução dos 21 cenários, preservando a interface de execução anterior sempre que possível.

## Permissões e limites
Código de produção, testes Node existentes, asserções funcionais, checkpoint e dist somente leitura. Escrita exclusivamente nos arquivos auxiliares de harness/fixtures Chrome novos em T1, em perfil temporário exclusivo e em relatório/evidências no diretório autorizado. Confirmar isolamento antes de iniciar Chrome; a página de teste pode apagar o banco diagnóstico do perfil em que roda. Manter resolução externa bloqueada. Não instalar dependências, elevar privilégios, acessar perfil pessoal, bancos pessoais, microfone, Gemini ou credenciais reais. Não corrigir infraestrutura de produção, ampliar cobertura, repetir Node, executar a regressão completa, build, lint ou implementar unidades 4–8. Não fazer commit no projeto. Não alterar testes para acomodar falhas. Se houver impedimento concreto, registrar e encerrar.

## Entrega
Relatório local integral OBSERVABILIDADE-03B-T2A-HARNESS.md, incluindo causa comprovada ou indeterminada, evidências antes/depois, arquivos alterados, isolamento, resultado do preflight, limpeza e comando de retomada. Distinguir correção do harness de validação da infraestrutura. Publicar apenas versão sanitizada em relatorios/OBSERVABILIDADE-03B-T2A-HARNESS.md no repositório de orquestração. Não publicar logs brutos, caminhos pessoais, código ou segredos. No chat somente status, causa em uma frase, link e bloqueios. Encerrar sem iniciar a bateria seguinte.
