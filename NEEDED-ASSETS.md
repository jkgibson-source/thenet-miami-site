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

---

# Handoff: finishing this in Claude Code Web

This branch (`feat/website-v3`) already holds the finished markup. The Code
Web session is being seeded from the Claude Design project via
**"Send to Claude Code Web"**, so it will have the real `landing/img/` and
`fonts/` files that could not come through the design MCP.

## Steps in the Code Web session

1. **Work on this branch, not `main`:**

       git fetch origin && git switch feat/website-v3

   `main` still serves the old 11.5 MB bundled page. Do not start from it.

2. **Copy the assets in from the seeded design project:**

       cp <design-project>/landing/img/*  img/
       cp <design-project>/fonts/*.ttf    fonts/

3. **Check nothing is missing** — both commands must print nothing:

       { grep -oE "(img|full):'[^']+'" index.html | sed "s/.*:'//;s/'//"
         grep -oE 'url\("img/[^"]+"\)' index.html | sed 's|url("img/||;s|")||'
       } | sort -u | while read -r f; do [ -f "img/$f" ] || echo "MISSING img/$f"; done

       grep -oE 'url\("fonts/[^"]+"\)' colors_and_type.css \
         | sed 's|url("fonts/||;s|")||' | sort -u \
         | while read -r f; do [ -f "fonts/$f" ] || echo "MISSING fonts/$f"; done

   The image check reads **two** sources on purpose: the JS `img:`/`full:`
   fields (30 files) *and* the CSS `url("img/...")` in the inline `<style>`
   (`origins-cover-v3.jpg`). Checking only the JS fields silently passes
   while the story-section cover is still missing. Expect 31 and 28.

4. **Verify in a browser** before merging. Expect 15 neighbour cards, 15 hero
   tiles, 3 levels, working level filters and lightbox, and Orbitron actually
   rendering in the wordmark — if it falls back to a plain sans, the fonts
   did not land.

   **Do not verify by looking for 404s.** Cloudflare Pages serves `index.html`
   with **HTTP 200 and `content-type: text/html`** for any path it cannot
   find, so a missing image produces no 404 at all — the browser just fails
   to decode it and renders nothing. Verified against the preview deployment:
   `GET /img/shade-v2.jpg` returned `200 text/html` while that file did not
   exist. Check the content-type per asset instead:

       BASE=https://thenet.miami   # or the preview URL for a pre-merge check
       { grep -oE "(img|full):'[^']+'" index.html | sed "s/.*:'//;s/'//"
         grep -oE 'url\("img/[^"]+"\)' index.html | sed 's|url("img/||;s|")||'
       } | sort -u | while read -r f; do
           ct=$(curl -sI --max-time 15 "$BASE/img/$f" \
                 | awk -F': ' 'tolower($1)=="content-type"{print $2}' | tr -d '\r')
           case "$ct" in image/*) ;; *) echo "BAD img/$f -> ${ct:-none}";; esac
         done

   Silence means all 31 are really images. Run the same shape against
   `fonts/` expecting `font/*` or `application/*`.

5. **Ship:**

       git checkout main && git merge feat/website-v3 && git push

   Cloudflare Pages auto-deploys `main` in ~60s.

## Content decisions

### Ages — SETTLED: 12–18. Do not change.

The page says **12–18** in three places (hero lead, stats row, mission
terms). This is correct and deliberate.

The 2026-05-29 launch journal records an earlier decision to narrow to
**12–16**, reasoned through cohort coherence and the mentor framework
landing harder for 12–14. JBird confirmed on 2026-10-21 that the v3 design
**supersedes** that journal entry. The journal is a historical record of
what was decided that day; it has not been rewritten, and it is not the
current spec.

If a check flags the mismatch against the journal, the journal is the stale
side. Leave the page at 12–18.

### Still open

- **Scale and price.** The page moves from 4 mentors to **15 neighbours**
  and states **$90 per laptop**. Both are public-facing claims and have not
  been explicitly reconfirmed.

## Note on pushing this branch

Cloudflare Pages creates **preview deployments** for non-production branches
by default. Pushing `feat/website-v3` may publish a preview at a URL like
`feat-website-v3.thenet-miami-site.pages.dev` showing the site with missing
images. It does **not** touch `thenet.miami`, which only ever serves `main`.
Turn it off under Pages → Settings → Builds & deployments → Preview
deployments if you would rather it stayed private.
