# 01.3B-T5 | Regressão Chrome após correção do isolamento

## Insumos
- [Correção T4](../relatorios/OBSERVABILIDADE-03B-T4-CORRECAO-HARNESS.md).
- [Sondagem T3A](../relatorios/OBSERVABILIDADE-03B-T3A-SONDAGEM.md).
- [Resultados T2B](../relatorios/OBSERVABILIDADE-03B-T2B-RESULTADOS-CHROME.md).

## Objetivo
Executar a bateria corrigida de 21 cenários Chrome. Verificar o isolamento efetivo da fixture e da extensão completa e a regressão dos casos 3, 4 e 9, sem modificar código ou testes.

## Execução autorizada
Na raiz do projeto:
1. Conferir os SHA-256 dos dois arquivos de teste alterados e do escritor preservado contra o relatório T4. Verificar espaço disponível e isolamento do harness: perfil temporário exclusivo, origens distintas, módulo real copiado byte a byte, CDP por pipe, resolução externa bloqueada e limpeza limitada aos próprios processos/diretórios. Se houver divergência, documentar e interromper.
2. Executar `node tests/diagnostics-trace-chrome.cjs --preflight`. Registrar resultado e separação efetiva das origens. Se falhar, não executar a bateria.
3. Com preflight aprovado, executar uma vez `node tests/diagnostics-trace-chrome.cjs`. Registrar todos os resultados, código de saída, duração, stdout e stderr. O cenário 3 deve demonstrar deduplicação parcial sem fechar o buraco; o 4 deve preservar o evento original e registrar conflito; o 9 deve exigir FENCED, ausência de efeitos parciais e escrita pelo novo proprietário.
4. Confirmar encerramento e limpeza dos processos/perfis próprios e integridade dos arquivos conferidos. Não repetir falhas funcionais. Uma nova tentativa somente por impedimento ambiental concreto resolvido sem modificar código ou ampliar privilégios, preservando ambas as saídas.

## Permissões e restrições
Projeto, testes, checkpoint e dist somente leitura. Escrita somente em ambiente temporário próprio, evidências e relatório externo autorizado. Não usar perfil pessoal, áudio real, Gemini ou credenciais reais. Não executar Node novamente (16 resultados históricos aprovados, testes Node e produção inalterados conforme T4), build, lint, benchmark, suíte geral ou testes adicionais. Não corrigir falhas, alterar asserções, instalar dependências ou fazer commit no projeto. Não iniciar instrumentação.

## Entrega
Relatório local OBSERVABILIDADE-03B-T5-REGRESSAO.md e logs em diretório externo autorizado. Registrar identidade dos arquivos, preflight, isolamento, resultados individuais, contagens aprovados/falhos/ignorados/sem resultado, evidências dos casos 3, 4 e 9, limpeza e limitações. Distinguir aprovações atuais dos 16 resultados históricos Node. Não declarar homologação integral: ainda faltam cobertura de MV3 real, autorização, concorrência, limites, ACK no IPC, sigilo persistido e comparação operacional. Publicar versão sanitizada em relatorios/OBSERVABILIDADE-03B-T5-REGRESSAO.md, inclusive em caso de bloqueio. Não publicar código, logs brutos, caminhos pessoais ou segredos. Confirmar publicação. No chat somente status, contagens, link e bloqueios. Encerrar.
