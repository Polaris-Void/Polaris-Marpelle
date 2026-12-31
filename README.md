# Polaris Marpelle

**3D Snakes & Ladders (مارپله)** — a fully offline, single-file, bilingual (English / فارسی) 3D board game for 2–4 players, with a free-orbit camera and animated snakes that actually bite your pawn. It opens straight into the game (you vs 3 bots) in the Polaris Mench / Chess design language; match setup and preferences live inside the game.

**▶ [Play online](https://polaris-void.github.io/Polaris-Marpelle/#lang=en)** · **⬇ [Download Polaris-Marpelle.html (V6)](https://github.com/Polaris-Void/Polaris-Marpelle/releases/download/V6/Polaris-Marpelle.html)**

![Polaris Marpelle](PREVIEW.png)

![Dark and light themes](PREVIEW-THEMES.png)

## Play

Download `Polaris-Marpelle.html` from the V6 release above (or open `index.html` from this repository) in any modern browser. No installation, no internet, no account — everything (including the Vazirmatn font) is embedded in the one file.

## Features

- **Modes:** play against 1–3 bots, or local multiplayer with 2–4 humans on one device.
- **Bot difficulty:** Easy / Normal / Hard changes only bot luck (bots roll low numbers more often on Easy, high numbers more often on Hard). Your dice are always fair.
- **Bilingual:** English by default, one tap switches to فارسی with full RTL layout. Everything follows the language, including the numbers printed on the board squares (Persian digits ۰۱۲۳… in فارسی, Latin digits in English); the winding path itself keeps its classic direction.
- **Dark & light themes**, remembered between visits, plus a sound toggle (WebAudio effects, no audio files).
- **Full 3D board:** numbered colored tiles, slithering animated snakes with heads, eyes and forked tongues, 3D ladders, classic Mench-style pawns in 4 colors, a solid gold trophy on a pedestal at square 100, trees, clouds and sparkles — all alive with idle animation.
- **Free camera:** drag to orbit, scroll or pinch to zoom, right-drag to pan; the camera button cycles Overview / Top / Side / Close-up, with recenter, fullscreen, game-speed and auto-rotate controls in the top bar.
- **Animations:** 3D dice toss, pawn hopping square by square, ladder climbs rung by rung, and the snake **bite** — the snake rears up, lunges, grabs your pawn in its jaws and drags it down its body to the tail. Winning brings fireworks and 3D confetti.
- **Responsive & smooth:** phone, tablet and desktop layouts with Android-stable viewport handling, capped pixel ratio, adaptive quality and shadows; keyboard Space rolls the dice.
- **Private by design:** zero network requests, no tracking; only language/theme/sound preferences are stored locally.

## Rules

Pawns start off the board at **GO** (square 1). Roll the dice and move along the winding path (1 → 10, then back 11 → 20, …) to reach **exactly square 100** (WINNER).

- **Ladders 🪜** take you up instantly: 2→23, 6→45, 10→29, 20→59, 52→69, 57→96, 71→92.
- **Snakes 🐍** slide you down: 43→17, 50→5, 56→8, 74→15, 78→39, 84→58, 87→49, 93→36, 98→40.
- **Rolling a 6** grants an extra turn — but **three 6s in a row** forfeit that roll and your turn passes.
- **Overshoot:** if a roll would pass 100, your pawn stays put; you need the exact number.
- **Sharing:** several pawns may share a square — there is no capturing in Marpelle.

The board layout (snake and ladder positions and colors) recreates a classic wooden Marpelle board: pink snakes at 98 and 93, the long green snake from 50 down to 5, the tall ladder from 57 to 96, and more.

## License

Apache License 2.0 — see [LICENSE](LICENSE). The embedded Vazirmatn font is used under the SIL Open Font License 1.1.
