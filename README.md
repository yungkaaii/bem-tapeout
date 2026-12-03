# BEM × TapeOut 生态系统 — static site (Netlify-ready)

Faithful static copy of the live web artifact `ekosistem-bem-x-tapeout`
(build `797ea645`, Dec 3 2026). No server, no database, no build step.

## Files

- `index.html` (2.0 MB) — the whole page, self-contained: all 5 images
  (hero + 4 NFT gallery images) are inlined as base64 WebP, exactly as on
  the live page. Default language is English; the EN / 中文 toggle
  translates the whole page. No Indonesian anywhere.
- `images/` — the same 4 gallery artworks as standalone original files
  (sources for reference / reuse):
  - `ryan-1.png` — Ryan's TapeCode-Test1 #1
  - `blonskr-avatar.jpg` — Blonskr's X avatar (not his Test1 #9271)
  - `yungkai-8993.png` — Yungkai's TapeCode-Test1 #8993
  - `test1-8407.png` — TapeCode-Test1 #8407 (community pick)

## Deploy to Netlify (free)

- Drag-and-drop this folder into Netlify Drop, or
  `netlify deploy --dir=. --prod`.
- No build command. Publish directory is this folder (`index.html` at root).
- The page's only external request at runtime is Google Fonts
  (Sora + IBM Plex Mono); everything else is local. If fonts are blocked,
  the page falls back to system fonts and still renders correctly.

## Notes

- All stats are a Dec 3 2026 snapshot as on the live page (max supply
  21,000,000; emission 7,199.99 BEM/day; 21,118 miners; 644,624 BEM mined).
- Contracts, links and the BEM ≠ TAPEOUTX warning are byte-for-byte from
  the live page — do not edit numbers without re-checking the source.
