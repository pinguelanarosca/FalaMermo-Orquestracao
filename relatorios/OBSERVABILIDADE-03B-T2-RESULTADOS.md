# OBSERVABILIDADE-03B-T2 — Resultados dos testes existentes

## Estado

**EXECUTADO:** os dois comandos previstos, em sequência, sem editar código ou testes. Saída padrão, erro padrão, código de saída e duração foram preservados separadamente.

**VERIFICADO:** 16 testes Node aprovados, 0 falhos, 0 ignorados, segundo o TAP emitido nesta execução.

**NÃO VERIFICADO:** os 21 cenários Chrome/IndexedDB e integração preparados em T1. O harness Chrome terminou antes de imprimir resultados por cenário. Não se atribui aprovação nem falha funcional a esses cenários. Não há homologação integral.

**BLOQUEADO:** conclusão da bateria Chrome por erro no harness/runtime ao consultar `chrome.runtime.sendMessage`; a limpeza interna do perfil temporário também terminou com `ENOTEMPTY`. Nenhuma causa profunda foi determinada e não houve nova tentativa.

## Ambiente e comandos

- Node: v22.23.3; executável local de Chrome disponível.
- Espaço livre no volume de evidências antes da execução: 2.604.933.120 bytes.
- Isolamento confirmado por leitura pontual do harness: cria diretório temporário próprio, usa `--user-data-dir` dentro dele, `--remote-debugging-pipe`, bloqueia resolução externa e carrega a extensão por `Extensions.loadUnpacked`. A limpeza visa apenas esse diretório. Não foi reutilizado perfil pessoal, porta ou processo pessoal.
- `node --test tests/diagnostics-trace-schema.test.cjs tests/diagnostics-trace-producer.test.cjs`: saída 0; duração externa 0,256 s; TAP: 16 aprovados, 0 falhos, 0 ignorados, 0 cancelados.
- `node tests/diagnostics-trace-chrome.cjs`: saída 1; duração externa 1,132 s; nenhuma linha de resultado por cenário em stdout. Stderr: `TypeError: Cannot read properties of undefined (reading 'sendMessage')` e `ENOTEMPTY` durante remoção do perfil temporário. Classificação observável: falha de harness/runtime Chrome; falha funcional dos cenários não demonstrada.
- Timeout: nenhum. O diretório temporário deixado pela limpeza interna foi removido depois que se confirmou ausência de processo da execução associado a ele.

## Cenários com resultado

Os testes Node aprovados foram os seis de produtor e os dez de esquema declarados no relatório T1. Seus identificadores e saídas individuais estão no log TAP local. Não houve cenário com falha de asserção no resultado emitido.

## Lacunas e limites

Permanecem as lacunas de T1: suspensão e reinício MV3 reais, escopo e autorização, associação de tarefas e remetentes, concorrência de origens e superfícies, limites e pressão reais, ACK após `transaction.oncomplete` no IPC, canários persistidos no banco e logs, quarentena e índices, e comparação operacional com o checkpoint. Os testes de produtor usam simulação; a rodada Chrome não forneceu resultado por cenário. Nenhuma causa de implementação foi inferida.
