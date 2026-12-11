# De Onde É?

Jogo diário e rápido de geografia do Brasil. O visual imita as placas verdes de estrada, e os pontos são "km rodados".

Público: geral. Teste inicial previsto com 5 a 10 conhecidos de fora da universidade. Hospedagem planejada no GitHub Pages, com manutenção própria.

## Estado em 11/12/2026

Protótipo jogável, publicado como artifact do Claude (privado) em 09/12/2026 e no GitHub Pages em 11/12/2026: https://silvamt.github.io/de-onde-e/ (repositório público https://github.com/silvamt/de-onde-e, branch `main`, pasta raiz). Para atualizar o site: commit e `git push`; o Pages republica sozinho em cerca de 1 minuto.

## Arquivos

- `index.html`: o jogo inteiro (HTML, CSS e JavaScript num arquivo só, sem dependências além da fonte Overpass do Google Fonts).
- `data.js`: os municípios, como `window.DATA = {...};`, carregado por `<script src="data.js">` antes do script do jogo. Os dois arquivos precisam ficar na mesma pasta. Funciona abrindo o `index.html` direto do disco (duplo clique), sem servidor.

### Formato do `data.js` (objeto `window.DATA`)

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

- Estrada em tela cheia e tela de início (feitos em 11/12/2026): o canvas `#road` é fixo atrás de tudo (pixel de 4 px, tamanho recalculado em `sizeRoad`); ao abrir, o carro fica parado e o botão "Iniciar viagem" (`#start`, `showStart`) libera a partida e o cronômetro. Falta conferir no celular em pé (testado só em janela de desktop). As regras, a escala de km e os créditos dos dados saíram da tela de jogo e ficam em "Como jogar" (`<details class="how">`) na tela de início.
- Movimento do carro (11/12/2026, velocidade aprovada no celular): na pergunta e no resultado o carro anda na velocidade mínima (constante `MINV`, hoje 0,08, em `roadFrame`; `MINV=0` volta ao carro parado). Ao tocar em "Próxima placa" (ou "Iniciar viagem") o cartão some e o carro corre (acerto 1,8 s acelerando; erro 1,3 s derrapando; início 1,3 s) e volta à mínima quando a placa nova surge. Na tela de início o carro fica parado. Função `drive`, variável `driveUntil`.
- Seta e distância dos chutes errados aparecem na placa verde (`#sHint`, montado em `guessUf`), não mais na mensagem de baixo (11/12/2026). A placa de UF não mostra mais o "??" nem a sigla do chute na dica, só seta e distância; a sigla errada fica na tecla vermelha.
- Áudio leve (11/12/2026, volume aprovado no celular), sintetizado com Web Audio, sem arquivos: ronco de motor muito baixo que acompanha a velocidade (`engineSound`), bipe suave de acerto (`sndOk`), de erro (`sndBad`) e de chute errado (`sndMiss`). Começa no clique de "Iniciar viagem" (regra de autoplay dos navegadores). Botão 🔊/🔇 no cabeçalho e na tela de início; a escolha fica em `store.mute`. Volumes ficam nas funções acima e em `engineSound`.
- Dois jogadores (11/12/2026), cada um no seu celular, P2P com PeerJS como no Cravou13 (sem servidor próprio): botão "2 jogadores" na tela de início; o anfitrião cria uma sala com código de 5 caracteres (id `deondee-<CÓDIGO>`), o outro entra com o código ou com o link `...#CÓDIGO`. Os dois jogam as mesmas 7 placas (mesma semente enviada pelo anfitrião), cada um no seu ritmo, e veem o placar do outro ao vivo (`#opp`); no fim, `#vs` mostra quem venceu. "Jogar de novo" (só o anfitrião) sorteia novas placas. Código em `duelHost`, `duelJoin`, `beginDuel`, `onDuelData`. O PeerJS é carregado do CDN jsdelivr só quando alguém abre o duelo; o modo solo continua sem internet. Limites: depende do servidor público de sinalização do PeerJS e não há TURN, então em algumas redes (por exemplo 4G de certas operadoras) a conexão pode não fechar. Não há proteção contra trapaça: cada celular informa a própria pontuação. No duelo a estrada mostra dois carros, cada um na sua faixa: o seu (amarelo, esquerda) e o do adversário (azul, direita). A posição do azul acompanha a diferença de km (`oppDepth` em `roadFrame`): com 60 km ou mais à frente ele sobe cerca de 11 pixels lógicos e fica 20% menor; atrás, desce até 6 e é cortado pela borda; some se o adversário sair. O deslocamento é curto de propósito: no celular só a faixa de estrada abaixo das teclas fica visível, e um carro que subisse mais ficava escondido atrás da placa e das teclas (defeito visto em 11/12/2026: só o carro de trás aparecia). No cartão de resultado de cada placa, depois que o jogador respondeu, aparece uma grade de UFs com as marcas dele (vermelho: erro; verde: UF certa) e as do adversário (contorno azul); nas placas de citar, aparece o município que o adversário citou (`oppMark`, `duel.rounds`, dados enviados em `prog` com `i`, `g`, `mi`, `pts`). Nada disso aparece durante a pergunta, para não entregar a resposta ao jogador mais lento; se o adversário ainda não respondeu, o cartão diz isso e atualiza quando a resposta chega. Decisão do Marcus (11/12/2026): as marcas do adversário só aparecem depois da resposta, não durante a pergunta. Testado com duas abas do mesmo navegador; falta testar entre dois celulares.
- **Pontuação a equilibrar (Marcus, 11/12/2026: "acho que precisa melhorar/equilibrar", sem ter certeza do problema).** Medido com os dados reais, sem mudar nada:
  - Placas de citar (B): os 5 maiores municípios de cada estado valem só 10 a 12 km (piso). A mediana de um município sorteado ao acaso vale 38 km e a média 41; 37% dos municípios valem 50 km ou mais. Citar uma cidade conhecida quase não pontua.
  - Placas de UF (A): o município é sorteado de forma uniforme entre os 5.571, então 45% dos sorteios têm menos de 10 mil habitantes e só 5,7% têm mais de 100 mil. MG sai em 15% dos sorteios, SP em 12%, RS em 9%. Acertar de primeira vale 40 a 100 km (tempo), de segunda 20 a 50, de terceira 10 a 25.
  - A pesa mais que B: 4 das 7 placas são A (até 100 km cada) e 3 são B, que para quem cita cidades conhecidas rende 10 a 20 km.
  - [INFORMAR: decisão do Marcus sobre o que mudar. Opções levantadas: subir o piso de B (por exemplo 20 em vez de 10); sortear os municípios de A com peso pela população para reduzir cidades minúsculas; ou os dois.]
- App ainda longe de pronto (Marcus, 11/12/2026). A velocidade da estrada da animação estilo Enduro foi aprovada no celular; o resto da animação e do jogo segue em aberto. Existem: estrada em pixel art (canvas `#road`, `roadFrame`), céu por placa (`SKY`), hodômetro (`setKm`), placa que se aproxima (`.sign.in`), respeito a `prefers-reduced-motion`.
- [INFORMAR: o que falta para o app ficar pronto, segundo o Marcus]

## Ideias para depois

- Ranking diário, semanal e mensal.
- Fazer o teste com conhecidos.

## Para retomar com o Claude

Peça para ler este README e o `index.html` antes de mudar qualquer coisa. Mudanças de pontuação ficam nas funções `tierOf` (placas de citar) e `guessUf` (placas de UF); o número de placas e o tempo estão nas constantes `T`, `ROUNDS` e `PLAN` no início do script. O mapa de resultado é desenhado na função `draw`, e a tela de cada placa em `showRound`: é aí que entraria a animação.
