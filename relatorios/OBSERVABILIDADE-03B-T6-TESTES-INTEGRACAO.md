# OBSERVABILIDADE-03B-T6 — Testes complementares de integração

**EXECUTADO:** criados dois arquivos novos de teste e fixture, com três cenários declarados. **NÃO EXECUTADOS / NÃO VERIFICADOS:** todos os testes novos; nenhum Chrome, teste anterior, build ou lint foi executado nesta etapa. Não houve alteração da implementação ou testes anteriores.

Cenários preparados: (1) terminação observável e reinicialização do SW com autorização de janela sem tarefa, seguida de recarga e verificação de invalidação; (2) janela apenas STT e corte em até três segundos sem origens; (3) recusa de remetente não privilegiado e Port sem vínculo de tarefa. Eles não cobrem vinculação positiva, concorrência ou conteúdo em trânsito. O suporte do CDP à terminação do SW e todo o comportamento dinâmico permanecem não verificados.

O controlador prepara perfis descartáveis independentes, extensão completa com SW real, CDP por pipe, bloqueio de resolução externa, identificação da extensão e do target antes das páginas, e limpeza restrita aos próprios processos e diretórios; preserva evidências individuais. A bateria direta anterior não é executada. Esses mecanismos ainda não foram exercitados.

**BLOQUEADO / PARCIAL:** os contratos lidos exigem tarefa ativa vinculada a documento e disponibilidade offscreen. Não foi identificada interface segura para criar essa condição sem acionar fluxos reais ou modificar produção. Faltam pontos controláveis de observação da fronteira de commit e perda de ACK. Permanecem pendentes: próxima tarefa consumida uma vez, tarefa ativa, vínculo positivo, revogação concorrente, canários no IPC/banco/logs, produtor-Port-coordenador-store, retry, múltiplas origens, quinta origem, pressão, reserva de controle e comparação operacional com checkpoint. São necessários pontos de teste sintéticos e observadores que preservem os componentes reais.

Também pendentes para homologação: todos os índices, quarentena completa, quota física, carga prolongada e fluxo operacional completo.

Comando futuro: `node tests/diagnostics-trace-integration-chrome.cjs`. Requer Node, Chrome compatível com CDP e extensões, Linux com `/proc`, diretório de evidências gravável e espaço para perfis temporários. `FALAMERMO_CHROME` e `FALAMERMO_INTEGRATION_EVIDENCE` permitem selecionar executável e diretório de evidências.

SHA-256 do controlador: `d8864c980d358f2bf13179cc65a08ab5b6ba6f194d2079dcd8b644fbc5d27933`; fixture: `e80538a6c3f53ba412797df1ad0bb571455927ef283871b3c5085345ba32edf5`.
