# Prabhanshu — VHS Tape Deck Portfolio

A single-page portfolio styled as a VHS/CRT tape deck, inspired by the visual language of
[arcmarumo.com](https://www.arcmarumo.com/).

**Live:** https://theprabhanshu-dev.github.io/

## Stack

- One self-contained `index.html` — inline CSS + JS, no build step, no frameworks.
- Fonts: Google Fonts `Anton` + `JetBrains Mono`.
- No third-party assets are hotlinked; the tape cards, grain, scanlines and logo are all CSS/inline SVG.

## Features

- 3D arc of seven tape cards (your GitHub projects) with arrow-key, wheel and touch-swipe navigation.
- Caption block that swaps project name, description and discipline on every move.
- CRT scanlines, RGB-split text, film grain, vignette and a loader that counts 0 to 100.
- Live `HH:MM:SS` counter, IST clock, B&W switch (persisted in `localStorage`), pointer-following cursor caption.
- Profile and Contact panels, responsive down to 390px, honours `prefers-reduced-motion`.

## Edit the deck

Projects live in the `#deck` section of `index.html`. Each `article.tape` carries
`data-name`, `data-year`, `data-color`, `data-desc`, `data-disc` and `data-url`.

## Publish

Push to `main` of this repository; GitHub Pages builds the root automatically.
`.nojekyll` disables Jekyll processing.