# cartinha.net-memoriascript

Um ajudante para o jogo da memória do [cartinha.net/memoria](https://cartinha.net/memoria). Conforme você vira as cartas, o script lembra de cada uma e coloca uma **borda colorida** nas cartas iguais que já apareceram. Cada par tem uma cor diferente, para você saber onde estão os pares sem confundir.

## Como usar

1. Abra o jogo: https://cartinha.net/memoria
2. Aperte **F12** e vá na aba **Console**.
3. Cole o comando abaixo e aperte **Enter**:

```js
import('https://cdn.jsdelivr.net/gh/dsasadsda112/cartinha.net-memoriascript@main/memoria.js')
```

Agora é só jogar normalmente: quem escolhe as cartas é você, o script só marca.

Para desligar, digite `pararScript()` no console.

## Nota de atualização

**Como funcionava antes:** o script jogava sozinho. Ele clicava nas cartas, memorizava cada uma e fechava os pares até revelar todas.

**Como funciona agora:** o script não clica mais em nada. Quem joga é você. Ele só observa as cartas que você vira e coloca uma borda colorida nas cartas iguais que já apareceram, mesmo quando voltam a ficar de costas.

Também mudou a proteção do código: agora o arquivo vai cifrado (AES-256), em vez de só embaralhado.

**Última atualização:** a borda ficou mais grossa e cada par de cartas iguais ganhou uma cor própria (antes todas eram verdes).

## Importante

Este script **não descobre cartas que ainda não foram reveladas**, e não existe nenhum bypass ou truque para isso. Ele só serve para achar as cartas iguais entre as que já foram viradas, usando apenas o que o próprio jogo mostra.

## Aviso

Feito por diversão. O autor não tem ligação com o cartinha.net.
