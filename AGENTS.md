# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Finalidade

"De Onde É?": jogo diário de geografia do Brasil, visual de placa de estrada, pontos em "km rodados". Regras do jogo, formato do `data.js`, decisões e pendências estão no `README.md`; leia-o antes de mudar qualquer coisa e mantenha-o atualizado.

## Estado da pasta

`index.html` (jogo inteiro: HTML, CSS e JS num arquivo) e `data.js` (27 UFs e 5.571 municípios) vieram do artifact privado do Claude publicado em 09/12/2026. Em 2026-12-11 o `data.json` virou `data.js` (`window.DATA`) porque o `fetch` é bloqueado ao abrir o `index.html` direto do disco; o conteúdo é o mesmo. O artifact é só uma cópia publicada: a fonte de trabalho é esta pasta, e mudanças aqui não chegam ao artifact sem republicar.

## Comandos

Não há build, lint nem testes. Para rodar, abrir o `index.html` direto no navegador (o `data.js` é carregado por `<script>`, sem `fetch`).

## Arquitetura

- Sem dependências além da fonte Overpass (Google Fonts) e, só no modo 2 jogadores, o PeerJS carregado sob demanda do jsdelivr (mesmo padrão do projeto `../cravou13`). Fora isso, manter assim: CSS e canvas para animação, sem bibliotecas nem imagens copiadas.
- Pontos de entrada no `index.html`: constantes `T`, `ROUNDS`, `PLAN` (tempo e número de placas), `tierOf` (pontuação das placas de citar município), `guessUf` (pontuação das placas de UF), `showRound` (tela de cada placa) e `draw` (mapa de resultado).
- Modo Diário: semente pela data, dia 1 = 09/12/2026. Mudar a semeadura ou a ordem de sorteio altera as placas de todos os jogadores no dia.
- `localStorage`, chave `deondee-v2`: mudar o formato salvo exige nova versão da chave.

## Publicação

- Site: https://silvamt.github.io/de-onde-e/ (GitHub Pages, branch `main`, pasta raiz). Repositório público: https://github.com/silvamt/de-onde-e.
- `git push` na `main` pode ser feito sem pedir confirmação (autorizado em 2026-12-11) e publica o site em cerca de 1 minuto. Tudo o que for commitado fica público: nada de dados pessoais, credenciais nem arquivos privados.
