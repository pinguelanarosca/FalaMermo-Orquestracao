# FalaMermo | 01.3A | Checkpoint e identificação da base

## Objetivo
Preparar referência recuperável da árvore local antes da implementação da arquitetura aprovada. Não modificar código nem implementar.

## Autorizações
O operador fornece no prompt os caminhos absolutos da origem (somente leitura), do diretório externo de checkpoint e do relatório (escrita restrita). Pode criar o diretório de destino quando expressamente autorizado. Sem permissão necessária, registrar bloqueio e encerrar.

## Requisito arquitetural incorporado
A seção 8 da arquitetura aprovada estabelece, como pré-condição: identificar o snapshot exato da extensão local e da build a homologar; criar checkpoint anterior às mudanças somente com autorização; preservar os arquivos locais relevantes, inclusive não rastreados, sem descartar alterações; registrar identidade dos arquivos e referência recuperável. O checkpoint de código é independente do checkpoint diagnóstico MV3. A integração futura permanece desativada por padrão até homologação.

Esses requisitos estão integralmente operacionalizados nesta instrução para a etapa de checkpoint. Não é necessário localizar ou ler o relatório completo de arquitetura nesta etapa. A identificação da instalação ativa, quando não verificável com as permissões concedidas, permanece NÃO VERIFICADO. Não iniciar implementação.

## Operações autorizadas
1. Confirmar diretório, versão do manifesto, identidade da árvore e build/dist existente. Distinguir Git da extensão de Git ancestral; hash ancestral não identifica a árvore. Não inspecionar perfil pessoal Chrome; instalação ativa sem evidência é NÃO VERIFICADO.
2. Verificar espaço necessário e disponível. Se insuficiente, interromper sem limpar, mover ou comprimir dados existentes.
3. Copiar integralmente a árvore em subdiretório único externo autorizado, preservando arquivos rastreados e não rastreados, ocultos, permissões, links simbólicos como links e dist. Não seguir links externos; não copiar repositório pai, perfil Chrome ou bancos externos. Não expor credenciais. Restringir acesso ao checkpoint.
4. Gerar manifesto de integridade externo à cópia: caminhos relativos, tipos, tamanhos, SHA-256 dos arquivos regulares, permissões e links. Comparar origem e cópia e detectar alterações concorrentes. Divergência ou erro impede declarar verificado; preservar evidências e interromper.
5. Documentar reversão preservando alterações locais e checkpoint, sem executá-la. Identificar material para comparação futura.

## Proibições
Não editar projeto, testar, gerar build, instalar dependências, abrir Chrome, capturar áudio, consultar Gemini, corrigir falhas ou iniciar etapa seguinte. Não fazer commit/push no repositório de código, reset, checkout, clean ou stash. Não elevar privilégios nem ampliar acesso. Não repetir inventário ou arquitetura.

## Entrega
Relatório local integral OBSERVABILIDADE-03A-CHECKPOINT.md: identidade da base, checkpoint e manifesto, contagens, volume, comparação, limitações e reversão. Distinguir EXECUTADO, VERIFICADO, NÃO VERIFICADO e BLOQUEADO. No chat somente status, caminho do relatório/checkpoint e bloqueios.

Após concluir o checkpoint, se autorizado pelo operador, publicar exclusivamente uma versão sanitizada do relatório em relatorios/OBSERVABILIDADE-03A-CHECKPOINT.md neste repositório de orquestração. Essa publicação é a única operação de rede/escrita remota autorizável nesta etapa; não enviar a cópia, manifesto integral, segredos ou caminhos pessoais. Se a permissão de publicação não estiver disponível, informar o bloqueio de publicação sem perder a entrega local. Encerrar.
