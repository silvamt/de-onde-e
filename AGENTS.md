# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Finalidade

"De Onde É?": jogo diário de geografia do Brasil, visual de placa de estrada, pontos em "km rodados". Regras do jogo, formato do `data.json`, decisões e pendências estão no `README.md`; leia-o antes de mudar qualquer coisa e mantenha-o atualizado.

## Estado da pasta

`index.html` (jogo inteiro: HTML, CSS e JS num arquivo) e `data.json` (27 UFs e 5.571 municípios) foram recuperados em 2026-12-11 do artifact privado do Claude publicado em 09/12/2026, com SHA-256 idêntico. O artifact é só uma cópia publicada: a fonte de trabalho é esta pasta, e mudanças aqui não chegam ao artifact sem republicar.

## Comandos

Não há build, lint nem testes. Para rodar localmente (o `fetch('data.json')` falha com `file://`):

```
python3 -m http.server   # nesta pasta, depois abrir http://localhost:8000
```

## Arquitetura

- Sem dependências além da fonte Overpass (Google Fonts). Manter assim: CSS e canvas para animação, sem bibliotecas nem imagens copiadas.
- Pontos de entrada no `index.html`: constantes `T`, `ROUNDS`, `PLAN` (tempo e número de placas), `tierOf` (pontuação das placas de citar município), `guessUf` (pontuação das placas de UF), `showRound` (tela de cada placa) e `draw` (mapa de resultado).
- Modo Diário: semente pela data, dia 1 = 09/12/2026. Mudar a semeadura ou a ordem de sorteio altera as placas de todos os jogadores no dia.
- `localStorage`, chave `deondee-v2`: mudar o formato salvo exige nova versão da chave.
