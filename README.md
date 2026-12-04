# Chubby Bunny Digital

The landing page for Chubby Bunny Digital, an independent publisher of casual
and mini games. It is a single static page with no build step and no
dependencies.

## Project structure

```
.
├── index.html                 The page: hero, mission, showcase, why us, footer
└── assets/
    ├── css/
    │   └── styles.css         All styles, including responsive breakpoints
    └── images/
        ├── brand/
        │   └── rabbit.svg     Logo mark, also used as the favicon
        └── games/             Showcase covers, 1000 × 750 JPEG (4:3)
            ├── soda-night.jpg
            ├── sugar-tens.jpg
            ├── gravebreak.jpg
            └── pry-night.jpg
```

## Run locally

Serve the folder with any static file server, for example:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Showcase

| # | Game | Link |
| --- | --- | --- |
| 01 | Soda Night | https://sodanight.chubbybunny.site |
| 02 | Sugar Tens | https://sugartens.chubbybunny.site |
| 03 | GraveBreak | https://gravebreak.chubbybunny.site |
| 04 | Pry Night | https://prynight.chubbybunny.site |

### Adding a game

1. Export a 1000 × 750 JPEG cover to `assets/images/games/<game-slug>.jpg`.
   Keep the top-left corner free of important text: the "Play now" badge sits
   there.
2. Copy an existing `<a class="game">` card in the showcase section of
   `index.html`, then update the link, cover, alt text, number, title and blurb.
3. For a game that is announced but not playable yet, use
   `<article class="game game-upcoming">` with a "Coming soon" badge and a
   "Link coming soon" tag instead of a link.

## Deploy

Upload the repository contents as-is to any static host. `index.html` is the
entry point, and all paths are relative.

## License

© 2026 Chubby Bunny Digital. All rights reserved.
