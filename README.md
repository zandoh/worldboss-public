# worldboss-public

The public website for [worldboss](https://github.com/zandoh), an async communal
weekly world boss bot for Discord. This repo holds the marketing page plus the
privacy policy and terms of service that the Discord developer portal links to.

The bot's source lives in a separate (private) repository; nothing here runs the
game.

## What's here

| File | Purpose |
| --- | --- |
| `index.html` | Landing page — the game loop, features, and the Ghost King |
| `privacy.html` | Privacy policy (linked from the Discord portal) |
| `terms.html` | Terms of service (linked from the Discord portal) |
| `assets/` | Stylesheet, mascot SVG, self-hosted display font |

The site is fully static: no build step, no JavaScript, no third-party requests.
The one webfont (Grenze Gotisch, SIL OFL — see `assets/fonts/OFL.txt`) is served
from this repo.

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

Any static host works. For GitHub Pages: repo **Settings → Pages → Deploy from a
branch**, branch `main`, folder `/ (root)`.

## Accessibility

Treated as a feature, not a checklist: semantic landmarks and one `h1` per page,
a skip link, visible `:focus-visible` styles, keyboard-reachable everything (no
JS to trap focus in), decorative images hidden from assistive tech, and all
animation disabled under `prefers-reduced-motion`.

## Editing notes

- **The Ghost King is the mascot, not a boss.** He may appear as an *example*
  boss (the hero embed does this deliberately), but copy should never list him
  among the twelve bosses in the rotation.
- When a public invite link exists, add an "Add to Discord" button to the hero
  `cta-row` in `index.html`.
- Legal pages carry an effective date — update it whenever their content
  meaningfully changes.
