# 01.3B-T3A | Sondagem focal de geração do escritor

## Insumos
- [Diagnóstico T3](../relatorios/OBSERVABILIDADE-03B-T3-DIAGNOSTICO.md), especialmente a seção Sondagem única necessária.
- [Resultados T2B](../relatorios/OBSERVABILIDADE-03B-T2B-RESULTADOS-CHROME.md).

## Objetivo
Executar a única sondagem necessária para distinguir interferência entre fixture e service worker, mudança de conexão e erro de aquisição do escritor. Não corrigir nesta etapa.

## Preparação e isolamento
Projeto original, checkpoint, dist, testes existentes e evidências anteriores somente leitura. Criar cópia temporária exclusiva e fiel da extensão em diretório autorizado, após verificar espaço. Registrar hashes dos arquivos relevantes na origem e na cópia antes de instrumentar. Instrumentação e seleção dos cenários permitidas exclusivamente na cópia temporária; preservar lógica, asserções, condições, ordem e mecanismos de fencing. Não desativar o coordenador nem separar os bancos nesta sondagem: a coexistência é precisamente a hipótese investigada. Carregar a cópia com Chrome em perfil temporário novo, CDP por pipe, resolução externa bloqueada, sem perfil pessoal, Gemini, áudio ou credenciais reais. Usar o harness corrigido como referência. Manter Central fechada.

## Captura focal
Executar somente cenários 3 e 4, nessa ordem, com reset confirmado entre casos, uma rodada. Registrar uma cronologia correlacionável dos dois contextos, usando apenas identificadores sintéticos/efêmeros e campos técnicos:
- Cenário e subetapa setup/erase, openScope, register, append 1, append 2; lote, instância, conexão, contexto fixture ou SW, banco e escopo fictício.
- exists, início/fim de restore/recover; aquisição: época anterior, proposta, confirmada e conclusão da transação.
- Guardas: época esperada/persistida, conexão esperada/corrente, ramo de FENCED e linha; versionchange, exclusão, reabertura, abort/commit relevantes.
- Capturar ordem observável de commits e relações causais; não inferir ordem global de relógios monotônicos independentes. Evitar pausas, awaits adicionais no caminho crítico e coleta de payloads. Reconhecer que instrumentação pode alterar o escalonamento.

Classificar cada cenário separadamente. Aquisição confirmada pelo SW após a aquisição da fixture e antes da guarda divergente confirma a interferência naquela execução. Troca de conexão comprovada ou geração divergente com único escritor direciona o diagnóstico conforme o T3. Se não reproduzir, marcar hipótese não confirmada; não repetir em loop, fabricar concorrência para explicar o histórico ou declarar a causa original comprovada. Não aplicar correção, nem mesmo se a causa for demonstrada. Indicar correção mínima recomendada com base na evidência.

## Encerramento
Preservar cronologia e logs locais; encerrar somente processos próprios, remover exclusivamente os diretórios temporários criados nesta execução após confirmar ausência de processos; se a limpeza não for segura, preservar e informar. Conferir que os arquivos originais relevantes não foram alterados. Não executar outros cenários, Node, build, lint, benchmarks ou ampliar cobertura. Não instalar dependências, elevar privilégios ou fazer commit no projeto.

## Entrega
Relatório local OBSERVABILIDADE-03B-T3A-SONDAGEM.md e evidências no diretório autorizado. Incluir identidade das fontes, alterações temporárias, cronologia, resultados por cenário, ramo e ator quando demonstrados, limitações, recomendação focal e limpeza. Distinguir reprodução atual de atribuição retrospectiva. Publicar somente versão sanitizada em relatorios/OBSERVABILIDADE-03B-T3A-SONDAGEM.md neste repositório. Não publicar código, logs brutos, caminhos pessoais ou segredos. Mesmo se não reproduzir ou houver bloqueio, publicar relatório disponível. No chat apenas status, causa demonstrada ou indeterminada, link e bloqueios. Encerrar.
