# Box Office (Fuzzywumpets POS) — UI hand-off for Claude Design

`index.html` is the **Box Office** point-of-sale UI, packaged as a **standalone, self-contained preview** so it can be restyled to Fuzzywumpets brand standards ("Center Stage") without a backend.

## How it works

The real app (`fuzzywumpets-pos` Cloudflare Worker) serves this same markup and hydrates it from `window.__BOOT__` + `GET /api/boot`. For this hand-off, a single `<script id="design-preview-shim">` at the top of `index.html` fakes both, so the page renders **fully populated with mock data** when opened directly — no server needed.

**To get back the exact production file, delete that one `<script>` block.** Everything else is byte-for-byte the deployed `public/index.html`.

## Brand standards (summary — full list is in the comment at the top of `index.html`)

- Page bg Ivory `#FFFFFF` · Cart rail Marquee Blue `#D9E8FF` · Utility strip Backstage Black `#000000`
- Headlines: Playfair Display 900, Curtain Call Blue `#2086BA`
- Eyebrows (CART / CUSTOMER / SUBTOTAL): Inter 900, all-caps, Backstage Black
- Body/buttons: Inter 400/700
- Lime Light `#9BBC0E` **only** on Charge button, line prices, running total (green = money, never a success state)
- Errors `#990000` · Success = Curtain Call Blue (not green)
- Microcopy: empty cart "Ready for the next star." · charge success "Standing ovation. Receipt sent."

## Rendered preview

Open via raw.githack: <https://raw.githack.com/fuzzyalex84/fww-pos-design-handoff/main/index.html>
