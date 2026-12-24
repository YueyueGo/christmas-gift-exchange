# 🎄 Secret Santa — Christmas Gift Exchange

A single-file Secret Santa drawing page: enter the list of participants, press **Start the draw**, and each person's gift is randomly delivered to someone else.

English | [简体中文](README.md)

## Features

- Names can be separated by line breaks, commas, Chinese enumeration marks (、) or spaces; duplicates are removed automatically
- At least 2 people are needed to draw; purely random and fair matching
- Two rules can be switched at the top-right of the list panel (switching clears the results but keeps the names):
  - **Rule 1**: the first click on "Start the draw" works out all matches at once; then each click reveals one "A gives to B" via "Reveal next" until every pair is shown
  - **Rule 2**: each click draws one participant's name (name only), in the order drawn, until everyone has appeared
- Confetti bursts every time a new result appears
- Guaranteed: everyone gives one gift, everyone receives one gift, and **nobody draws themselves**
- Editing the list automatically clears the previous results
- Creamy white background with a Christmas tree, a gift snow globe, falling snow, confetti and other festive touches; works on mobile
- Chinese / English switch in the top-right corner (the choice is remembered)
- On a desktop landscape screen (e.g. 16:9 full screen) the whole page scales to fill exactly one screen with no scrollbars

## Usage

Open `index.html` directly in a browser — no installation or dependencies, and no data leaves your browser (everything runs locally).

Live demo: https://yueyuego.github.io/christmas-gift-exchange/
