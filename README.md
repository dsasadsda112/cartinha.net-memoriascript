# cartinha.net-memoriascript

Script para o console do navegador que joga o jogo da memória do [cartinha.net/memoria](https://cartinha.net/memoria) sozinho: vira as cartas, memoriza as frentes e fecha os pares até revelar todas.

## Como usar

1. Abra o jogo: https://cartinha.net/memoria
2. Aperte **F12** (ou **Ctrl+Shift+J**) e vá na aba **Console**.
3. Cole o comando abaixo e dê **Enter**:

```js
import('https://cdn.jsdelivr.net/gh/dsasadsda112/cartinha.net-memoriascript@main/memoria.js')
```

> Se o Chrome pedir, digite `allow pasting` e dê Enter antes de colar.

## Comandos

| Comando | O que faz |
|---|---|
| `pararScript()` | Interrompe o script no meio da execução |

O script para sozinho quando todas as cartas forem reveladas, ou se deixar de avançar por 3 voltas seguidas.

## Ajustes

Se o jogo tiver animações lentas e o script se confundir, aumente a constante `ESPERA` (em milissegundos, padrão `900`) no código-fonte e ofusque o arquivo de novo.

## Problemas comuns

| Sintoma | Causa provável |
|---|---|
| Erro 404 ao rodar | O jsDelivr ainda não atualizou o cache. Abra `https://purge.jsdelivr.net/gh/dsasadsda112/cartinha.net-memoriascript@main/memoria.js` e tente de novo |
| Erro citando *Content Security Policy* | O site bloqueia scripts externos. Cole o código direto no console |
| "0 cartas encontradas" | O script não reconheceu as cartas da página (a estrutura do site pode ter mudado) |
| Todas as cartas parecem iguais | O script não conseguiu ler a frente das cartas |

## Aviso

Projeto feito por diversão e para fins de estudo. Use apenas para jogar sozinho, sem prejudicar outras pessoas. O autor não tem ligação com o cartinha.net.
