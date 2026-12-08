## 09 · Skerry Press
> A black press footer where a fine cream-on-soot engraving of a breaking sea and a lighthouse assembles from flying ink grains, then breathes with a living swell, sea spray and a sweeping engraved lighthouse beam that turns to follow your cursor.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for "Skerry Press", a maritime print studio, shown as a full-screen footer section. It uses plain WebGL2 (no libraries), Google Fonts Geist 400/500/600 and Geist Mono 400/500, and one image: assets/skerry_engraving.webp (a 3200×1600 greyscale engraving, see the asset prompt). Nothing scrolls; html and body are 100% high with overflow hidden.

LOOK
- Background #0C0C0D, solid and matte. One fixed full-viewport canvas (z-index 1) draws the engraving, beam and grains; the directory DOM sits above it.
- CSS variables: --m clamp(20px, 4.45vw, 76px) outer margin (64px at 1440), --inset clamp(16px, 2.78vw, 48px) column inset (40px), --top clamp(52px, 10vh, 108px) datum line (90px at 900 tall).
- Grid (pointer-events none): a dashed 1px datum line at --top (rgba(255,255,255,.085), 3px on / 5px off), dashed rules at 25/50/75% masked to fade out between 30% and 47% of the height, and five 11px plus marks (1px, rgba(239,235,226,.5)) on the datum at x = --m, 25%, 50%, 75%, 100% − --m.
- Directory: a 4-column grid of 25% each, top = --top + 46px. Column 1 padding-left --m, the others padding-left --inset so text hangs 40px right of its rule.
  - Brand: a 26px square mark (1.6px #F4F0E6 frame around a tiny lighthouse with two faint beam strokes and a sea line), 12px gap, "SKERRY" Geist 600 16px, letter-spacing .26em, #F4F0E6. Then "Maritime cartography & archival etchings." Geist 14px/1.55 #A4A198, max-width 15.5em (22px gap), and "© 2026 Skerry Press, Aberdeen" Geist Mono 11.5px #6F6C65 (24px gap).
  - Columns: heading Geist 500 13.5px #EFEBE2, 22px gap. "Editions": Soundings, Chartfolios, Woodcuts. "Press": Atelier, Apprenticeships, Contact. "Archive": Gazetteer, Catalog, Field Notes. Links Geist 14px/1.35 #8E8B83, padding 6px 18px 6px 0 and no gap, so each column is one continuous hit area. Each link holds a 7×1px #FBF8F1 dash (scaleX 0, origin left) and a text span.
- Click caption: Geist Mono 11px uppercase, .06em, rgba(239,235,226,.46), top right 30px above the datum, hidden until a link is clicked.
- Below 760px: 2 columns (brand spans both), all columns start at --m, the 25%/75% rules and marks hide.

ASSETS
- assets/skerry_engraving.webp, 3200×1600 greyscale, ink white on black. Landmarks in image UV (v down): lantern centre (0.780, 0.188), lantern box u 0.763–0.797 v 0.166–0.210, dome top v 0.128, horizon v 0.50, rock u 0.53–1.0 between v 0.43 and 0.75.

HOW IT RENDERS
- Canvas = viewport × min(devicePixelRatio, 2). Engraving rect: full width, height = width/2 (at least 56% of the viewport height, then shifted so the lantern sits at 68% of the width), bottom-anchored with 4.5% bleed but never above (directory bottom + 44px − 0.128 × height).
- Texture R8 with mipmaps, LOD bias −0.4 at DPR ≥ 1.5. ink = smoothstep(0.07, 0.80, lum); colour = mix(#0C0C0D, (0.933, 0.910, 0.851), ink), brightest foam lifted toward (0.985, 0.972, 0.935). Add ±0.5/255 hash dither against banding.
- Motion mask: 640×320 canvas, white water, the rock polygon and a tower box (u 0.744–0.816, v 0.115–0.475) black, two box blurs of radius 7.
- Pass 1, fullscreen triangle:
  - Swell in CSS px × mask × mix(0.30, 1, smoothstep(0.45, 1, v)): dep = smoothstep(0.45, 1, v), t' = t·mix(0.55, 1.25, dep), ph = 2π·valueNoise(uv·(3.1, 5.3) + (0.06t', −0.035t')) + 2.4dep; dy = 1.55 sin(10.5u − 1.05t' + ph) + 0.6 sin(23u + 9v − 1.73t' + 0.6ph) + 1.1 sin(4.3u − 5v − 0.61t' + 1.7); dx = 1.1 sin(13v − 0.83t' + 0.8ph) + 1.35(0.4 + dep) sin(2.1u + 6v + 0.47t'). Depth bands move at different speeds and phases, so it never reads as one rubber sheet.
  - Line breathing: shift both tone edges by (valueNoise(uv·(13, 21) + (−0.33t, 0.11t)) − 0.5) × 0.17 × mask.
  - Arrival field, shared by all passes: field = 0.90x + 0.20(0.80 − y) + 0.20(n − 0.5) (screen x, y 0..1, y down; n = two octaves of value noise on image UV); arrival = 0.52 + 1.6·field. Until 3.4 s: r = clamp((t − arrival + 0.10)/0.85), e = 1 − (1 − r)³, th = 1 − 1.2e, ink ×= smoothstep(th, th + 0.24, lum)·smoothstep(0, 0.3, r), so lines grow out from their cores.
  - Beam: two opposed beams with bearing φ. A: side sign(sin φ), length |sin φ|, facing cos φ; B: opposite side, 38% strength, facing −cos φ. Direction normalize(side, 0.042 tilt); cone half-angle mix(0.17, 0.052, length), edge smoothstep(0.12, 1.15 × half-angle); reach length × 0.92 width; falloff exp(−along/0.42 width). Draw it engraved: radial lines every 0.0036 rad, 0.42 CSS px wide, random length 45–100% and strength 45–100% (weight 0.36), smooth haze 0.022, and a fixed-pattern stipple where hash < haze·cone·0.55 (0.16). Facing weight 0.45 + 0.55((facing + 1)/2)². Light (1.0, 0.95, 0.855), brightening crossed ink by (1 + 1.4 ink).
  - Lantern: flash = max(cos φ, 0)²² (+0.6× for B). Dark glass fills with warm light (0.40 + 0.45 flash); halo exp(−d/26px)(0.03 + 0.09 flash) + exp(−d/90px)·0.035 flash; core exp(−d/6px)(0.05 + 0.20 flash) kept off the mullions; rim light on nearby ink exp(−d/34px)(0.06 + 0.30 flash); during the flash, an engraved starburst every 0.1309 rad from 9 to 18 + 70·flash px.
  - Live pointer ripple over water: sin(dist/8px − 5.2t)·exp(−dist/102px)·2.4px.
- Pass 2, ink grains (until 3.4 s): draw the image into a 1280×640 canvas, weight pixels by ((lum − 0.22)/0.78)^1.15 and emit about 92,000 grains (42,000 on small screens) with a seeded PRNG. Instanced capsules: arrival = field + (r0 − 0.5)·0.24; flight D 0.50–0.92 s (stone 0.40–0.70 s); p = clamp((t − arrival + D)/D); e = 1 − (1 − p)³ (stone 2.6); quadratic Bézier S → C → T. Sea grains start 0.04–0.13 width left and 0.02–0.10 height below and arc up 0.025–0.085 height; 6% are spray that overshoot right first; rock and tower grains (mask < 0.35) rise 0.035–0.095 height straight up, so the lighthouse is built bottom-up. Swirl 11px (stone 3px) × (1 − e)². Stretch along the one-frame velocity (half-length 0.30 × speed, max 16px), dimmed by area. Size 1.0–1.65 CSS px (×1.35 in flight); alpha smoothstep(0, 0.18, p)·(1 − smoothstep(arrival + 0.12, arrival + 0.95, t))·mix(0.42, 0.95, ink); near-white in flight, cream on landing; premultiplied blending.
- Pass 3, spray: 1,200 points (560 small) from crest pixels (bright foam with dark water 3 and 6px above, on water, below v 0.30): life 1.15–2.5 s, launch 12–58 px/s downwind and 28–92 px/s up, gravity 120 px/s², fade in 10% and out from 50%, size 1.1–2.3px, alpha 0.35–0.85, starting once the ink has arrived there.

INTERACTION
- Hover or focus a link: the text slides 13px right, the dash draws in, the colour goes from #8E8B83 to #FBF8F1, its siblings dim toward #5E5C56, and that column's registration mark brightens and turns 45° into a small ×. Live hovers ease with 1 − e^(−16 dt).
- Click a link: it stays lit and the caption shows its plate line (Soundings "Plate I · North Sea soundings", Chartfolios "Plate II · Folio charts, 1894", Woodcuts "Plate III · Copperplate woodcuts", Atelier "Aberdeen press · Rolling mill", Apprenticeships "Autumn fellowships · 2026", Contact "Harbour quay · Studio desk", Gazetteer "Coastal gazetteer · Index", Catalog "Catalogue raisonné · Vol. IX", Field Notes "Tidal logs & field notes").
- Move the pointer: the lamp turns toward it (bearing ±asin(min(|dx|/0.55 width, 0.985)), tilt dy/max(|dx|, 160) clamped −0.14..0.30, eased 1 − e^(−3.2 dt)); near the lantern it flashes. 2.6 s after the pointer rests the sweep resumes. Over the sea the pointer pushes a soft ring of swell.
- Click the SKERRY lockup to replay the ink assembly.
- prefers-reduced-motion: skip the assembly (start at 3.2 s) and run the swell and spray at 30%.

MOTION
- The live clock starts when the image has decoded. 0–2.4 s: the engraving assembles left to right, bottom rows a beat early; lines finish resolving by about 3 s and the grain pass stops at 3.4 s.
- DOM: datum scales in from 35% (0.9 s); rules grow down (easeOutQuint 1.0 s from 0.22 s, 70 ms apart); lockup at 0.12 s and brand text at 0.42 s (0.6 s easeOutCubic, rising 8px); column rows stagger from 0.60 s, 100 ms per column, 45 ms per row (0.55 s, rising 9px).
- Lamp ignites 2.12–2.72 s; bearing starts at −0.55π and turns once every 9 s: the beam crosses the sky to the left, flashes at the viewer near 4.6 s, then swings right. Swell and spray never stop.

RECORDING MODE
- ?capture=1 adds capture-mode and is-capture to body and shows a 40px scripted cursor (black arrow, white 2.2px stroke; a pointing hand over links). window.__ready() is true once fonts, image, textures, grains and the first frame are ready; window.__seek(t) renders time t as a pure function (seeded randomness, automatic beam sweep).
- Script: cursor fades in at 2.18 s from 150px right / 128px below Soundings; hovers Soundings 2.47–3.33, Chartfolios 3.43–4.25, Atelier 4.50–5.36 and Catalog from 5.62 to 7.4 s, gliding between them with a 12px arc. Hover ramps 0.18 s in, 0.16 s out. Good still: 3.8 s.

QUALITY BAR
- 60 fps at DPR 2; the grain pass stops once settled.
- Razor-sharp engraving at 2880×1800, no blur from the swell; rock and tower never wobble.
- The assembly reads as ink grains resolving into engraved lines, never a fade or grainy wipe.
- The beam looks engraved (lines and stipple), not a gradient wedge; the flash keeps the mullions legible.
- No pills, badges or neon; quiet type on the grid.
```

### Asset prompts

#### skerry_engraving.webp (3200×1600, WebP, greyscale)
The full engraved seascape. Generate at 2:1, upscale about 1.8× with Lanczos, unsharp-mask lightly (σ 1.1 px, amount 0.9), store luminance only; the page colours it and does the final tone curve. Any image model.

```text
A fine 19th-century copperplate / wood engraving of a stormy northern sea at night, wide panoramic 2:1 landscape, drawn as pure two-tone art: warm cream ink (#EDE6D2) lines on a solid pure black (#000000) ground. Nothing else: no grey wash, no gradients, no paper texture, no vignette, no border, no frame, no text, no numbers, no signature, no logos.

Composition (percentages of the image): the sky above the horizon is completely empty solid black (no clouds, no stars, no moon, no birds). The horizon is a calm far sea line at about 45% from the top, drawn with very fine horizontal hatching. On the right, a craggy faceted rock sea stack (skerry) spans about 63% to 92% of the width, rising from the sea to about 40% from the top; its faces are cut with crisp diagonal hatching and dark black clefts. On top of the rock stands a slender tapered stone lighthouse centred at about 77% of the width, with a gallery railing and a glazed lantern room and small dome; the top of the dome reaches about 15% from the top. The lantern is drawn with fine glass panes and mullions only: no light rays, no beams, no glow, no halo drawn anywhere. On the left, a large breaking wave curls to the right with its crest between 12% and 40% of the width, crest top at about 32% from the top, a deep hollow barrel of fine curved parallel lines, foam fingers along the lip and small scattered spray droplets. A second smaller curling wave sits around 40% to 56% of the width. Spray bursts against the base of the rock. The foreground (bottom 35%) is rolling swells built from dense, fine, parallel contour lines that follow each swell's form, with stipple dots in the troughs and white foam ridges, bleeding off the left, right and bottom edges.

Line quality: very fine, crisp, evenly weighted engraved lines (about 3 to 4 px wide at this size) with clean black gaps between them, crisp stipple dots, every edge razor sharp, uniformly sharp across the whole image, no blur, no smudge, no soft airbrushed areas. High detail but calm and legible, like a museum print.

How it will be shown: full-bleed across the bottom half of a dark website footer, cream lines on black, at 2880 px wide on a retina screen, so it must hold up at 1:1. Code will add the lighthouse beam and spray, so leave them out.
```
