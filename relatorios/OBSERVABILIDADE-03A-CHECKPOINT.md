# OBSERVABILIDADE-03A — Checkpoint

## Estado

**EXECUTADO:** checkpoint integral da árvore local da extensão e manifesto de integridade externo à cópia.

**VERIFICADO:** a origem permaneceu estável nas duas leituras e a cópia correspondeu à origem em caminhos relativos, tipos, tamanhos, SHA-256 dos arquivos regulares, permissões e alvos de links. Nenhuma divergência encontrada.

**NÃO VERIFICADO:** identidade da extensão instalada/ativa no Chrome e homologação funcional da build. Nenhum teste, build ou acesso ao perfil Chrome foi realizado.

**BLOQUEADO:** nada nesta etapa.

## Identidade e volume

- Manifesto MV3, versão **1.0.9**.
- A árvore da extensão não possui repositório Git próprio; o repositório ancestral tem HEAD `ada32797f8ea5b9f40917bdb4a99722908526039`, que **não identifica esta árvore**. A extensão aparece não rastreada nele (0 arquivos rastreados).
- Identidade da árvore: SHA-256 `ac0689eaf50f5ae0bf7befdb98c653fed95f3fed781b67abb78b68e71c9425fe` sobre entradas canônicas do manifesto (JSON com chaves ordenadas, sem espaços, UTF-8).
- 255 entradas: 243 arquivos regulares, 12 diretórios, 0 links simbólicos e 0 outros tipos. Arquivos regulares somam **30.765.617 bytes**.
- `dist/` já existia: 2 arquivos, **6.332.167 bytes**. `build/` não existia. Nenhuma build foi gerada.
- Espaço disponível antes da cópia: **2.227.040.256 bytes** no volume de destino, acima do volume dos arquivos de origem.

## Comparação e preservação

A cópia incluiu arquivos ocultos e não rastreados e preservou as permissões. Não houve links simbólicos na árvore. O diretório de checkpoint tem modo `0700`; o manifesto externo tem modo `0600`. A comparação foi feita por varredura da origem antes e depois da cópia e por varredura do checkpoint. As três listas de entradas foram iguais.

O manifesto externo registra caminhos relativos, tipos, tamanhos, permissões, hashes SHA-256 e alvos de links. SHA-256 do arquivo de manifesto: `26a386dca02f806f104f4d27916f0c4788f9ade90496a125bbbbcb94c4cd8cc2`.

## Reversão documentada (não executada)

Antes de qualquer reversão futura, comparar a árvore ativa com este checkpoint pelo manifesto e preservar separadamente mudanças locais posteriores, inclusive arquivos não rastreados. Restaurar somente após decidir explicitamente quais diferenças reter; manter o checkpoint e seu manifesto intactos. A identidade da árvore acima e os hashes por arquivo são a referência para comparação. Nenhuma reversão foi executada.

## Limitações

Este checkpoint identifica arquivos locais, não o estado da instalação ativa, dados externos, armazenamento do Chrome nem o comportamento em execução. O hash do Git ancestral não substitui o manifesto da árvore.
