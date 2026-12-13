# OBSERVABILIDADE-03B-T4 — Correção do isolamento do harness

**EXECUTADO:** alteração localizada no controlador Chrome e na fixture direta; diff inspecionado estaticamente. Os cenários 3 e 4 e as demais asserções foram preservados. Produção, manifesto original e testes Node não foram modificados.

O controlador prepara uma extensão temporária mínima, sem service worker, com cópias verificadas byte a byte do escritor e esquema reais e da fixture. A bateria direta é destinada à origem dessa extensão, com IndexedDB real. As verificações de integração permanecem na extensão completa com o service worker real. O controlador exige IDs e origens distintas, identifica extensões e targets e interrompe a execução em caso de divergência. Preflight, perfil exclusivo, CDP por pipe, resolução externa bloqueada e limpeza própria foram mantidos. Não há transferência de banco.

No cenário 9, o oráculo foi ampliado para exigir erro `FENCED`, ausência de alterações parciais em segmentos, eventos, recibos e confirmações, e escrita pelo novo proprietário com a sequência rejeitada ainda ausente.

SHA-256 após alteração: controlador `7f9b5046b05315579c2131ec54a474bcafac9efbac32e3ed3b166d2f1437a84b`; fixture `ddbbeb4a3e1af01b4b2def4bb87aec8aeaea5fabb7c981c28529ccde5aae21fd`; módulo de produção preservado `1ac84395f2846221a9f716c100b43b41cfa2a133eaf373fcdd01dd7f723ee046`.

**NÃO VERIFICADO:** comportamento dinâmico do isolamento, preflight, limpeza e 21 cenários após a alteração. Nenhum Chrome, teste, regressão, lint, build ou benchmark foi executado nesta etapa. A cronologia histórica de T2B continua indeterminada.

Regressão futura: `node tests/diagnostics-trace-chrome.cjs`. Preflight futuro: `node tests/diagnostics-trace-chrome.cjs --preflight`.
