# De Onde É?

Jogo diário e rápido de geografia do Brasil. O visual imita as placas verdes de estrada, e os pontos são "km rodados".

Público: geral. Teste inicial previsto com 5 a 10 conhecidos de fora da universidade. Hospedagem planejada no GitHub Pages, com manutenção própria.

## Estado em 11/12/2026

Protótipo jogável, publicado como artifact do Claude (privado) em 09/12/2026. Ainda não está no GitHub Pages.

## Arquivos

- `index.html`: o jogo inteiro (HTML, CSS e JavaScript num arquivo só, sem dependências além da fonte Overpass do Google Fonts).
- `data.json`: os municípios. O jogo carrega esse arquivo com `fetch('data.json')`, então os dois precisam ficar na mesma pasta e ser servidos por um servidor web (abrir o `index.html` direto do disco pode bloquear o `fetch`). Para testar localmente: `python3 -m http.server` nesta pasta e abrir http://localhost:8000.

### Formato do `data.json`

- `U`: 27 UFs, cada uma `[sigla, nome, região, latitude, longitude]`.
- `M`: 5.571 municípios, cada um `[nome, índice da UF em U, latitude, longitude, capital (1/0), DDD, população, campo extra não usado pelo jogo]`.

Fontes: municípios, coordenadas e DDD do projeto aberto kelvins/municipios-brasileiros; população do Censo 2022 (IBGE) via pacote municipios-br (CC0).

## Como o jogo funciona

- 7 placas por partida, 25 segundos cada.
- Placas ímpares (tipo A): aparece um município, o jogador acerta a UF em até 3 chutes. A cada erro, o jogo mostra a distância e a direção até o município. Pontos: 40 a 100 km conforme o tempo, cortados pela metade a cada erro. Municípios com nome repetido em mais de uma UF aceitam qualquer uma delas.
- Placas pares (tipo B): aparece um estado (nunca o DF), o jogador cita um município dele. Quanto menor a população dentro do estado, mais km: 10 km para a capital, até 100 km para o menor. Estados com poucos municípios valem menos (peso pelo log do número de municípios).
- Modos: Treino (sorteio livre, guarda o recorde) e Diário (mesmas placas para todos no dia, semente pela data, número do dia contado a partir de 09/12/2026).
- Fim de partida: resumo, recorde, botão de copiar resultado com emojis.
- Dados salvos no navegador em `localStorage`, chave `deondee-v2`.
- Teclado: digitar a sigla da UF (duas letras) responde nas placas tipo A.

## Decisões já tomadas

- Nome: "De Onde É?".
- Dinâmica inspirada no Krillion: alternar acertar a UF de um município com citar municípios raros de um estado.
- Manter o jogo simples por enquanto.

## Pendências

- **Animação, como no Krillion, com cara de Enduro (Atari).** O jogo hoje não tem animação. A ideia do Marcus: algo que lembre o Enduro do Atari 2600, combinando com o tema de estrada e "km rodados". Sugestões para quando for implementar:
  - Uma faixa de estrada em perspectiva, em pixel art, com as faixas laterais correndo, por trás ou abaixo das placas.
  - Um carrinho que acelera ao acertar e derrapa ou perde velocidade ao errar.
  - O hodômetro dos km girando a cada placa, no estilo do contador do Enduro.
  - As cores do céu mudando ao longo das 7 placas (manhã, tarde, pôr do sol, noite, neblina), como os ciclos de dia do Enduro.
  - Cada nova placa verde surgindo ao longe e crescendo até a tela, como se o carro se aproximasse dela.
  - Usar só CSS e canvas, sem imagens copiadas do jogo original (visual próprio, apenas inspirado).

## Ideias para depois

- Ranking diário, semanal e mensal.
- Publicar no GitHub Pages e fazer o teste com conhecidos.

## Para retomar com o Claude

Peça para ler este README e o `index.html` antes de mudar qualquer coisa. Mudanças de pontuação ficam nas funções `tierOf` (placas de citar) e `guessUf` (placas de UF); o número de placas e o tempo estão nas constantes `T`, `ROUNDS` e `PLAN` no início do script. O mapa de resultado é desenhado na função `draw`, e a tela de cada placa em `showRound`: é aí que entraria a animação.
