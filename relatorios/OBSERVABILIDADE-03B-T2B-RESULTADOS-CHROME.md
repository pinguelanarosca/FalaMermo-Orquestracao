# OBSERVABILIDADE-03B-T2B — Resultados Chrome

## Estado

**EXECUTADO:** uma execução de `node tests/diagnostics-trace-chrome.cjs`, sem repetir testes Node ou preflight e sem alterar código, testes, checkpoint ou dist.

**VERIFICADO:** o harness emitiu 21 resultados individuais: **19 aprovados, 2 falhos, 0 ignorados e 0 sem resultado**. Código de saída 1; duração externa 4,692 s; sem timeout; stderr vazio. A saída foi preservada integralmente em log local.

**NÃO VERIFICADO:** causa dos dois erros `FENCED`, funcionamento completo da infraestrutura e homologação. O erro foi capturado nos cenários que chamam a API do escritor diretamente; o resultado não demonstra a causa nem a camada responsável.

**BLOQUEADO:** nenhuma operação da etapa. A homologação integral permanece impedida por duas falhas e lacunas de cobertura.

## Ambiente e isolamento

Node v22.23.3 e executável local de Chrome disponíveis. Espaço livre no volume antes da execução: 2.429.427.712 bytes. A inspeção pontual do harness atualizado confirmou perfil temporário próprio, CDP por `--remote-debugging-pipe`, bloqueio de resolução externa e encerramento restrito ao grupo de processos criado. O comando terminou sem mensagem de erro de limpeza; verificação posterior não encontrou diretório temporário recente com o prefixo do harness nem processo associado. Não foi usado perfil pessoal, microfone real, Gemini ou credenciais reais.

## Cenários falhos

| Nº | Cenário | Evidência emitida | Classificação |
|---|---|---|---|
| 3 | deduplicação parcial não fecha buraco de sequência | `{"ok":false,"error":"FENCED"}` | Falha do cenário; origem exata não determinada |
| 4 | mesmo eventId com bytes distintos preserva original e registra conflito | `{"ok":false,"error":"FENCED"}` | Falha do cenário; origem exata não determinada |

Os outros 19 cenários emitiram `ok: true`. Não houve cenário ignorado ou sem linha de resultado. A lista integral de nomes e resultados está no log local.

## Limitações de cobertura

Permanecem as lacunas de T1: suspensão e reinício MV3 reais; associação de tarefas, escopo e autorização; concorrência de origens e superfícies; limites e pressão reais; ACK após `transaction.oncomplete` no IPC; canários persistidos em banco e logs; quarentena e índices; e comparação operacional com o checkpoint. Os resultados diretos do escritor não comprovam essas integrações. Nenhuma correção ou nova tentativa foi realizada.
