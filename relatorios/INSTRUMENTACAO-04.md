# INSTRUMENTAÇÃO-04 — Reconstrução de perdas textuais

**Verificado nos cenários controlados.** A trilha registra a projeção de réplicas idênticas em uma opção do Decision, a origem do resultado, as hipóteses antes e depois do acúmulo, o destino textual do bloco e o prefixo removido em sobreposição. A inspeção da inserção usa a região confirmada pela sessão em controles elegíveis.

Seis ZIPs da Central passaram na verificação independente de integridade e correlação. Os cenários cobriram aceitação, repetição legítima, rejeição com retranscrição aceita, descarte após duas rejeições de candidatas idênticas, fallback local após erro HTTP e supressão por sobreposição. O verificador distinguiu o código vindo do modelo da definição local do critério e da condição de fallback. O modelo simulado não forneceu justificativa livre.

Após a última alteração, passaram 67 testes Node e 21 cenários Chrome da trilha. Os seis ensaios usaram provedor e dados sintéticos em perfis temporários. A supressão por sobreposição foi exercitada por chamada focal ao método real e exportada pela Central. Transformação por agente, todos os destinos de editor, interferência de edição manual e desempenho comparativo ficaram fora da validação executada. A extensão ativa não foi recarregada.

## Revalidação

Os 67 testes Node, 21 cenários Chrome e seis exportações foram repetidos sobre a mesma versão instrumentada. A fixture de retranscrição devolveu uma hipótese diferente na segunda rodada. Exclusivamente pelo ZIP, o verificador confirmou a rejeição da hipótese original, a inclusão da nova hipótese na segunda requisição, a aceitação e sua correspondência com o texto consolidado e inserido. O verificador passou a tratar cópias idênticas do mesmo evento em páginas diferentes como uma única evidência, exigindo igualdade entre cópias. Os seis ZIPs passaram na leitura final. O código da extensão permaneceu na mesma versão.
