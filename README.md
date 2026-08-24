# Ironridge Roofing & Exteriors — trade demo

**Live: https://elitanz.github.io/ironridge-roofing/**

A UI/UX demo build. **Ironridge is a fictional business** — the projects, reviews,
prices and address are written to show the design, and the photography is licensed
stock (Pexels). The phone number is Eli's agency line so every CTA is genuinely
tappable.

Companion piece to [feldspar-ceramics](../feldspar-ceramics/). The point of the pair
is **how far apart two demos can sit** — same standards, nothing reused.

## Distance from Feldspar

| | Feldspar | Ironridge |
|---|---|---|
| Mood | light, warm, editorial | dark, cold, industrial |
| Base | plaster `#EFEAE0` | slate `#0F1519` |
| Accent | glaze cobalt `#20408F` | safety yellow `#F2C230` |
| Display | Instrument Serif (400, roman + italic) | Big Shoulders Display (800, uppercase) |
| Body / label | Karla + DM Mono | IBM Plex Sans + IBM Plex Mono |
| Corners | pill buttons, sharp images | square throughout — **no pills anywhere** |
| Hero handoff | rounded panel lifts over | hard-edged yellow slab lifts over |
| Signature | pinned card→full-bleed, horizontal rail, cursor preview | sticky split-scroll, drag compare, live estimator, filter tabs |

## Interactions (all new — none shared with Feldspar)

1. **Sticky split-scroll services** — the left column pins while four service blocks
   scroll past it; the `01 / 04` counter tracks which one you're reading.
2. **Drag-to-compare materials** — asphalt vs standing-seam steel. Built on a real
   `<input type="range">` overlaid at `opacity:0`, so it's keyboard-operable and
   screen-reader labelled for free; the visuals are driven by
   `clip-path: inset(0 calc(100% - var(--p)) 0 0)` so neither image ever resizes.
3. **Live estimator** — sq ft × material × storeys → a ±12% range, updating on input.
   Verified: 4,000 sq ft / steel / three storeys → $52,800 – $67,200.
4. **Filterable project grid** — All / Roofing / Siding / Gutters, with `aria-pressed`
   and an empty state.
5. Scroll-driven **process timeline** whose progress line fills and lights each step.

## An honest omission

A trade site would normally lead with a **before/after slider**. I didn't build one:
an honest before/after needs the same house from the same angle, and stock photos
can't supply that. Presenting two different houses as one job's result would be
fabricating a result. The drag slider is used for a genuine **material comparison**
instead. If you want a real before/after, it needs photos from an actual job.

Prices are labelled as demo figures in the UI, not presented as quotes.

## Verified before shipping

Checked in real headless Chrome over CDP at actual scroll positions
(`../_tools/shoot.py`), at 1440 / 768 / 390px:

- **0 WCAG AA contrast failures**, 17/17 images load, no horizontal overflow
- All three interactions exercised programmatically, not just eyeballed
- Hero headline holds to 2 lines at 1440 and 1280
- Mobile menu measured at full viewport height, opaque, above every layer
- `prefers-reduced-motion`: 0 invisible elements, all 5 timeline steps pre-lit

### Bugs the checks caught
- **Bare `<button>`s rendered as solid grey boxes** — the global reset set `font` and
  `color` but not `background`, so the burger and menu-close inherited the UA's
  `buttonface`. Desktop never showed it; only the 390px pass did.
- **Yellow display type at 1.47:1 on the light bands.** `--yellow` is only legible on
  the dark bands; light bands needed a dark gold (`#7A5E00`).
- **Nav CTA lost its colour in light mode** — `.nav.light .nav-links a` (0,3,1)
  outranks `.nav-cta` (0,2,1). Same specificity trap as Feldspar, mirrored.
- Hero headline wrapped to 3 lines against the 2-line rule.
