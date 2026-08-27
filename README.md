# Contador-de-Tela
**Nome:** Iale Moreira dos Santos

# Contador

Aplicativo Android de tela única desenvolvido em Jetpack Compose para praticar o gerenciamento de estado.

## Como o estado funciona

O contador é armazenado usando `rememberSaveable` e `mutableStateOf`, iniciando com o valor 0.
Quando o usuário toca nos botões, o valor do estado é incrementado ou decrementado.
O Jetpack Compose observa a alteração do estado e atualiza automaticamente o número exibido na tela.
Também foi utilizado `rememberSaveable` para preservar o valor durante a rotação da tela.

## Desafios opcionais

- D1 — O botão de subtrair é desabilitado quando o contador está em 0, impedindo valores negativos.
- D2 — Foi adicionado um botão "Zerar" para retornar o contador para 0.
- D3 — Foi utilizado `rememberSaveable` para preservar o valor do contador durante a rotação da tela.
