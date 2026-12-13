# OBSERVABILIDADE-03B-T5 — Regressão Chrome

## Estado

**EXECUTADO:** preflight e uma execução da bateria Chrome prevista, sem repetir Node e sem alterar código, testes ou asserções.

**VERIFICADO:** preflight aprovado e **21 cenários Chrome aprovados, 0 falhos, 0 ignorados, 0 sem resultado**. Ambos os comandos retornaram código 0, sem timeout nem stderr. As aprovações são desta execução. Os 16 resultados Node pertencem à execução histórica T2 e não foram repetidos.

**NÃO VERIFICADO:** homologação integral; permanecem lacunas de cobertura descritas abaixo.

**BLOQUEADO:** nada nesta etapa.

## Arquivos e isolamento

| Arquivo | SHA-256 antes e depois, igual ao T4 |
|---|---|
| `tests/diagnostics-trace-chrome.cjs` | `7f9b5046b05315579c2131ec54a474bcafac9efbac32e3ed3b166d2f1437a84b` |
| `tests/diagnostics-trace-browser.js` | `ddbbeb4a3e1af01b4b2def4bb87aec8aeaea5fabb7c981c28529ccde5aae21fd` |
| `diagnostics-trace-store.js` | `1ac84395f2846221a9f716c100b43b41cfa2a133eaf373fcdd01dd7f723ee046` |

Espaço disponível antes da execução: 2.153.172.992 bytes. Node v22.23.3 e Chrome local disponíveis. O harness usa perfil temporário exclusivo, CDP por pipe, bloqueio de resolução externa e encerramento limitado ao grupo de processos próprio. A extensão mínima copia os módulos reais byte a byte e verifica cada cópia; a fixture e a extensão completa tiveram IDs e origens diferentes nos dois comandos. O preflight confirmou páginas carregadas, runtime presente e resposta `success: true`, `phase: disabled` na Central. Nenhum perfil pessoal foi usado.

A limpeza do preflight emitiu `cleanup: ok`; sua pasta já não existia na verificação posterior. A bateria não emite confirmação de limpeza, mas terminou sem erro; a verificação posterior não encontrou pasta temporária recente com o prefixo do harness nem processo associado.

## Execuções

| Comando | Saída | Duração externa | Stdout | Stderr |
|---|---:|---:|---:|---:|
| `node tests/diagnostics-trace-chrome.cjs --preflight` | 0 | 4,434 s | 2.759 bytes | 0 bytes |
| `node tests/diagnostics-trace-chrome.cjs` | 0 | 5,666 s | 3.330 bytes | 0 bytes |

## Resultados individuais

| Nº | Cenário | Resultado |
|---:|---|---|
| 1 | commit/recibo e índice são visíveis ao resolver | aprovado |
| 2 | ACK perdido: retry idêntico devolve recibo original | aprovado |
| 3 | deduplicação parcial não fecha buraco de sequência | aprovado |
| 4 | mesmo eventId com bytes distintos preserva original e registra conflito | aprovado |
| 5 | blob ausente rejeita evento e não confirma conteúdo | aprovado |
| 6 | integridade de blob e leitura indexada por bloco | aprovado |
| 7 | corte commitFence exclui evento posterior | aprovado |
| 8 | abort e quota injetada não comprometem registros parciais | aprovado |
| 9 | fencing impede escritor antigo depois da aquisição por outro | aprovado |
| 10 | revogação antes do commit não deixa recibo nem evento | aprovado |
| 11 | TTL preserva tarefa ativa e pin finito | aprovado |
| 12 | exclusão bloqueada aguarda conexão e depois permite reabrir | aprovado |
| 13 | batchId repetido com conteúdo diferente mantém original | aprovado |
| 14 | redução de capacidade suspende novas escritas sem eliminar dados | aprovado |
| 15 | recuperação após origem perdida mantém confirmação e marca cauda incerta | aprovado |
| 16 | hash do blob detecta corrupção | aprovado |
| 17 | exclusão diagnóstica preserva outro banco isolado | aprovado |
| 18 | coleta desativada por padrão e controles visíveis | aprovado |
| 19 | superfície não privilegiada não consulta estado | aprovado |
| 20 | TTS exige autorização própria | aprovado |
| 21 | consulta desligada não cria contexto offscreen | aprovado |

Os casos 3 e 4 retornaram `ok: true` nesta execução. O caso 3 exige duplicado `[1,1]`, aceito `[3,3]` e intervalo confirmado com buraco; o caso 4 exige conflito, preservação do evento original e registro de lacuna. O caso 9 retornou `ok: true` e exige `FENCED` para o escritor antigo, ausência de efeitos parciais em segmentos/eventos/recibos/confirmações e escrita pela nova instância sem confirmar a sequência rejeitada. Estes são resultados dos oráculos existentes executados no IndexedDB real da fixture isolada.

## Limitações

A cobertura ainda não inclui suspensão e reinício MV3 reais, autorização e vínculo de escopo completos, concorrência operacional, limites e pressão reais, ACK no IPC após commit, sigilo persistido/canários em banco e logs e comparação operacional com o checkpoint. A bateria não homologa integralmente a infraestrutura nem o fluxo operacional.
