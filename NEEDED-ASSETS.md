# Assets still required for the v3 site

The new site (`index.html` + `colors_and_type.css`) is staged and complete.
What is missing is binary assets, which **could not be pulled from the Claude
Design project**: the design MCP caps file reads at 256 KiB and returns
base64 into the model context, so every image came back `truncated: true`
and unusable (verified: `clover-card.png` decoded to 196,608 bytes with no
IEND terminator).

Drop the files below into `img/` and `fonts/` and the site is ready to ship.

## How to get them

Either is fine:

1. **Claude Design → "Send to Claude Code Web"** — seeds the real project
   files into a workspace, no size cap.
2. **Export / download the design project locally** and point me at the folder.

Both deliver images *and* fonts together, since the design project already
contains all of them.

## img/ — 31 files

Source in the design project: `landing/img/`

### Character cards + hero mosaic tiles (15)
shade-v2.jpg · echo-v2.jpg · kazm-v2.jpg · omega-v2.jpg · splice.png
flex.png · oriel.png · gauge.png · quick.png · sterling.png · eleven.png
sasori.png · jagg3r-term.png · clover-card.png · quinze-garden.png

### Lightbox artwork / turnaround sheets (15)
turnaround-shade.jpg · turnaround-echo.jpg · turnaround-kazm.jpg
turnaround-omega.jpg · splice-alt.png · flex-alt.png · oriel-alt.png
gauge-alt.png · quick-alt.png · sterling-alt.png · eleven-alt.png
sasori-alt.png · jagg3r-throne.png · clover-alt.png · quinze-apple.png

### Story section (1)
origins-cover-v3.jpg

## fonts/ — 28 files

Source in the design project: `fonts/`

All four families are open-licence (OFL), so they can also be rebuilt from
Google Fonts if the export is inconvenient — but note Orbitron now ships as
a variable font upstream, so the four static `Orbitron-*.ttf` filenames the
CSS expects would need either static instances or rewritten `@font-face`
rules. Taking them from the design project avoids that entirely.

- Orbitron: Regular, Medium, Bold, Black (4)
- Exo 2: Thin…Black + matching italics (18)
- Rajdhani: Light, Regular, Medium, SemiBold, Bold (5)
- Share Tech Mono: Regular (1)

## Deploy, once the assets are in

Cloudflare Pages auto-builds from `main` (no build command, repo root is the
web root), so:

    git checkout main && git merge feat/website-v3
    git push

Live in ~60s. Nothing else is wired to this repo.
