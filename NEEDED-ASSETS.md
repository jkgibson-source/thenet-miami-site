# The Net — site build notes

> Filename is historical: this started as a list of assets that were missing.
> They are all present now. Kept as the build record for this site.

**Status:** complete as of 2026-10-21. 31 images, 28 fonts, all verified.

## What this site is

A single static page served from the repository root by **Cloudflare Pages**,
which auto-deploys every commit to `main` (no build command, no build output
directory). Live at **thenet.miami**; `*.pages.dev` preview builds are created
for non-production branches.

- `index.html` — the whole page. Markup, styles and the neighbour data are
  inline; the 15 neighbours are rendered from the `N` array in the script at
  the bottom. Edit that array to add, remove or re-order neighbours.
- `colors_and_type.css` — canonical design tokens from The Net Design System.
  Font URLs are `fonts/…`, **not** `../fonts/…`: in the design project this
  file lives in `landing/`, but here it sits at the web root.
- `img/` — 31 files. Card/tile art plus the lightbox turnarounds and the
  Fracture Protocol cover.
- `fonts/` — 28 files. Orbitron, Exo 2, Rajdhani, Share Tech Mono, self-hosted.

Source of truth for the design is the Claude Design project
*The Net Design System* (`landing/` and `fonts/`).

## Verifying a deploy — read this before trusting a check

**Cloudflare Pages serves `index.html` with HTTP 200 and
`content-type: text/html` for any path it cannot find.** A missing image
therefore produces **no 404 at all** — the browser silently fails to decode it
and renders nothing. Verified directly: `GET /img/shade-v2.jpg` returned
`200 text/html` while that file did not exist.

Any check that counts 404s will pass with every asset missing. Check
content-type per asset instead:

    BASE=https://thenet.miami   # or a preview URL
    { grep -oE "(img|full):'[^']+'" index.html | sed "s/.*:'//;s/'//"
      grep -oE 'url\("img/[^"]+"\)' index.html | sed 's|url("img/||;s|")||'
    } | sort -u | while read -r f; do
        ct=$(curl -sI --max-time 15 "$BASE/img/$f" \
              | awk -F': ' 'tolower($1)=="content-type"{print $2}' | tr -d '\r')
        case "$ct" in image/*) ;; *) echo "BAD img/$f -> ${ct:-none}";; esac
      done

Silence means all 31 are really images. The image list must read **two**
sources: the JS `img:`/`full:` fields (30 files) *and* the CSS `url("img/…")`
in the inline `<style>` (`origins-cover-v3.jpg`). Reading only the JS fields
passes while the story-section cover is broken.

Deploys are **not instant**. Immediately after a push, expect a window where
some assets serve correctly and others still return the HTML fallback — 8 of
31 at 25 seconds, all 31 about half a minute later. Re-run until clean rather
than trusting the first result.

## Content decisions

### Ages — SETTLED: 12–18. Do not change.

Three places: hero lead, stats row, mission terms. The 2026-05-29 launch
journal records an earlier decision to narrow to **12–16**. JBird confirmed on
2026-10-21 that the v3 design **supersedes** that entry. The journal is a
historical record, not the current spec — if a check flags the mismatch, the
journal is the stale side.

### Still open

- **Scale and price.** 4 mentors → **15 neighbours**, and **$90 per laptop**.
  Public-facing claims, not explicitly reconfirmed.
- **One-pager says 11–18.** `One-Pager.html` in the design project carries a
  third age range. Not part of this site, but worth aligning if both reach
  funders.
- **Hero mosaic on mobile.** `.mosaic` has no mobile breakpoint, so all 15
  tiles stay 5-across at 375px (~67px each). Nothing overflows; it is a
  density question. A `@media(max-width:560px)` rule dropping to 3-across
  would fix it.

## Deploying

    git checkout main && git merge feat/website-v3 && git push

Live in roughly 60 seconds. Nothing else is wired to this repository.
