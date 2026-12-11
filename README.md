# Criptória: A Lâmina Primordial

Serious game de criptografia: um RPG 2D em pixel art em que o jogador gira rodas, encaixa runas, acende bits e forja cadeados RSA para vencer os guardiões de cada rota.

Trabalho da disciplina **Res. Discreta de Problemas** (CESUPA), prof. Pedro Girotto.

## Jogar

- **Online:** https://isacllr.github.io/criptoria/
- **No computador:** baixe o `index.html` e abra no navegador. Não precisa instalar nada.

Funciona no computador e no celular. O progresso é salvo no próprio navegador.

## O que o jogo ensina

| Rota | Técnica | Como o jogador aprende |
| --- | --- | --- |
| Floresta de César | Cifra de César e força bruta | Golpeia a Roda de César até ler o portão; o segundo portão não tem chave e exige testar as 25 posições |
| Templo de Vigenère | Cifra de Vigenère | Encaixa runas no altar; cada runa controla as letras de uma cor |
| Cripta do XOR | XOR, cifra simétrica e ataque de texto conhecido | Pisa em 8 placas de luz que formam a chave em bits |
| Torre RSA | Números primos e RSA | Minera primos, forja o próprio cadeado (n, φ(n), e, d) e abre uma mensagem com a chave secreta |
| Pergaminho Selado | Quebra do RSA pequeno | Fatora n = 3233 e recria a chave privada |
| Covil de Brutus | Tamanho da chave | Vence o dragão que tenta adivinhar uma chave de 2048 bits |

O Grimório, dentro do jogo, guarda a teoria completa de cada técnica.

## Controles

| Ação | Computador | Celular |
| --- | --- | --- |
| Andar | WASD ou setas | Direcional na tela |
| Atacar | J ou Espaço | Botão vermelho |
| Interagir | E ou Enter | Botão azul |
| Grimório | G | Botão Grimório |
| Atributos | P | Botão Atributos |

## Equipe

- Isac Lopes
- Manoel Folha
- Raphael Almeida
- Theo Jordy

## Tecnologia

HTML5, CSS e JavaScript puro em um único arquivo, sem engine e sem bibliotecas. Gráficos em Canvas 2D gerados por código, sons sintetizados com Web Audio e contas do RSA com BigInt.
