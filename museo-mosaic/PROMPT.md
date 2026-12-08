## 07 · Museo Slice by Slice
> A stamp-framed portrait mosaic built from five aligned oil studies cut into a 5×6 grid: hover a tile and it flips in 3D to the same piece of another painting, click and the whole face turns to the next study in a ripple that spreads from your cursor.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that shows one large portrait made of five aligned oil-painting studies, cut into a 5-column by 6-row grid of square tiles that flip in 3D. Use plain Canvas 2D (one full-screen canvas, alpha: false), Google Fonts (Cormorant Garamond 400/500/600, Inter 500/700/900, JetBrains Mono 400/500/600) and five images from assets/: study24.jpg, study25.jpg, study26.jpg, study27.jpg, study28.jpg.

LOOK
- Document title "MUSEO — Slice by Slice". Body #08080A, text #F5F3EE, no scroll, user-select none.
- Postage-stamp frame: viewport #08080A; a paper card #F2EFE8 inset by margin = round(min(W,H) × 0.026); circles of radius r = max(3.6, min(W,H) × 0.0054) in #08080A punched along all four card edges every ~3.05r (evenly divided, at least 16 across, 10 down); inside, inset round(2.1r), a matte near-black grain field. Only a thin bitten paper rim shows.
- Mosaic: cell = min(innerH / 6, innerW × 0.58 / 5), so the grid runs the full inner height, vertically centred, right edge at innerRight − max(112, innerW × 0.11). Tile edges snapped to device pixels; no gaps, borders, shadows or glow. Some cells are empty (grain shows), a few are flat cobalt or gesso tiles.
- Top left, padX = innerX + innerW × 0.036, padY = innerY + innerH × 0.052: "MUSEO." Inter 700 at round(max(13, W × 0.0115)) px, rgba(246,244,238,0.88); "SLICE" Inter 900 at big = round(min(W × 0.072, 102)) px, #F7F5F0, at (padX − 4, padY + big × 0.22); "BY SLICE." like "MUSEO." at padY + big × 1.16.
- Bottom left, ending at footY = innerBottom − innerH × 0.046, JetBrains Mono 600 at round(max(11, W × 0.0085)) px: "FIVE PAINTINGS, ONE FACE." (alpha 0.86) over "HOVER A TILE · CLICK TO TURN THE PAGE" (alpha 0.46), 1.9 × mono apart (mono = round(max(10, W × 0.0074))).
- Right label column at gridRight + max(16, innerW × 0.016): the study number ("24") in Cormorant Garamond 400 at round(min(W × 0.066, 94)) px, #F7F5F0, top at padY − 8; under it "PORTRAITS" (Mono 500, mono px, alpha 0.56) and a 14 × 1 px rule. At the column foot, ending at footY, line height 1.6 × mono: "STUDY NO. 24" (Mono 600, alpha 0.9), then the medium (Mono 500, alpha 0.56).
- Studies: 24 OIL ON PANEL, 25 OIL ON CANVAS, 26 OIL ON PANEL, 27 OIL ON CANVAS, 28 OIL ON CANVAS.

ASSETS
- study24.jpg to study28.jpg, each 1400×1680 (5:6, every tile exactly 280×280 source px): five original portraits with one face geometry. Pupils at the centres of cells (row 2, col 1) and (row 2, col 2), 0-based, i.e. 30% and 50% across, 41.7% down; lips inside row 3. Same eye line and face scale in every portrait, so any tile drops into any other study and the face still reads as one. See the asset prompt below.

HOW IT RENDERS
- DPR = min(devicePixelRatio, 2); canvas W·DPR × H·DPR, setTransform(DPR).
- All randomness comes from a seeded integer hash (murmur3-style finaliser to [0,1)).
- Materials painted at load, per pixel: base RGB + near-gaussian grain (two LCG uniforms, ± fine) + tileable value noise at 64 px (× mottle) and 16 px (× 0.45 mottle) + optional 4 px noise (× mid) + rare fibre flecks (+2.4 fine) + optional weave (sin(1.21x)·sin(1.21y)·0.5 + sin(0.61x + 0.07y)·0.5) × weave. Field: 512 px, (20,19,20), fine 6, mottle 3, mid 5, a repeating pattern scaled 1/DPR so one texel is one device pixel. Cobalt: 720 px, (33,70,138), fine 5.5, mottle 4.5. Gesso: 720 px, (205,188,168), fine 5, mottle 4, weave 1.6. A material tile samples a seeded cell-sized window of its texture.
- Layouts: three 5×6 maps picked by base % 3. '.' empty, 'g' gesso, 'b' cobalt, 'B' the base study's own cell, '1'-'4' the same cell of study (base + n) % 5:
  A  ..BBg / .BBBB / b3BB. / .BB1B / .BBBB / g.BBb
  B  .gBB. / .BBBb / .B1BB / bBBB. / .3BBB / ..BBg
  C  ..BB. / gBBBB / .BB2B / .B4Bb / bBBB. / .gBBB
- A painting tile at (r, c) draws source rect (c·w/5, r·h/6, w/5, h/6), imageSmoothingQuality high. The mosaic is clipped to the inner field.
- A turning tile is a flat card rotated by φ about its vertical (axis x) or horizontal (axis y) centre line, direction ±1. Draw it as 16 strips along the axis. Camera distance f = 3 × tile size; for a strip edge at offset u from the centre, k = f / (f + u·sinφ·dir), projected position u·cosφ·k; strip cross-size = tile size × mean k of its two edges; 0.35 px overlap hides seams. Then fill the projected outline with rgba(6,6,8, min(0.62, |sinφ| × 0.62)). Draw resting tiles first, turning tiles on top (they may overhang their cell).
- Per-cell luminance: draw each study once at 50×60 and average Rec.709 luma per 10×10 cell.

INTERACTION
- Hover: entering a new cell whose tile is not busy flips it (axis and direction by hash) to: the base study, 20% of the time (unless already showing it or empty); on rim cells, 12% of the time, a material tile (cobalt, or gesso if already cobalt); otherwise the same cell of another study whose cell luma is at least max(0.15, 0.62 × the base study's luma there), so the face never gets a hole (fall back to any other study). Empty cells fill on hover too. 34% of the time the left or right neighbour follows 0.07 s later, if not empty and not busy.
- Click anywhere (the point is clamped to the nearest grid cell): turn the page. base = (base + 1) % 5. Every tile flips to the next layout's content (skip cells empty before and after). Delay = distance in cells from the clicked cell × 0.052 s + hash × 0.02 s; axis x if |dc| ≥ |dr|, else y; direction = sign of the offset, so the turn ripples outward. The number and caption roll to the new study.
- Cursor: pointer over the grid, default elsewhere. Leaving the window clears hover.

MOTION
- Flip duration 0.36 s. Angle θ(p) = π·(1 + 1.55q³ + 0.55q²), q = p − 1: a snappy back-ease to π with a few degrees of settle. While θ < π/2 draw the old face at φ = θ; after that, the new face at φ = π − θ with direction reversed.
- A new flip on a turning tile starts at old start + 0.92 × 0.36 s, so flips chain. A tile is busy until start + 0.85 × 0.36 s (after a click: until its delay + 0.36 s).
- Label roll: 0.42 s easeOutCubic from 0.06 s after the click, clipped to a window. The old number moves up 0.9 × size at alpha (1 − e)³ while the new one rises into place at alpha e; the caption rolls the same way over two line heights.
- Idle shimmer: every 0.7 s one tile from the face core (rows 1-4, cols 1-3), not under the pointer, not busy, flips (up to 6 seeded tries). Paused for 0.9 s after a click.
- Live loop steps the simulation with the frame dt clamped to 0.05 s.

RECORDING MODE
- ?capture=1 shows a fake cursor: 40 px SVG arrow (path M5 3.5 L26 16.5 L16.5 18.8 L12.2 27.5 Z, fill #0B0C0E, 2.6 px white stroke, drop shadow 0 4px 10px rgba(0,0,0,0.52)), tip at the point.
- window.__ready() is true once the five images, the fonts and the grain pattern are ready. window.__seek(t) stops the live loop, resets the simulation at t = −0.6 s (pre-roll, so frame 0 is already moving; seeking backwards re-simulates from the reset), steps it in fixed 1/60 s steps to t, then renders.
- Cursor path in grid-cell units (x = column, y = row), cubic Hermite through timed keys [t, x, y] with tangents (k[i+1] − k[i−1]) / (t[i+1] − t[i−1]): [−0.60, 4.70, 1.15] [−0.25, 4.05, 1.85] [0.00, 3.45, 2.30] [0.42, 2.55, 2.55] [0.82, 1.55, 2.50] [1.18, 1.45, 3.40] [1.50, 2.05, 3.55] [1.70, 2.34, 3.18] [1.78, 2.38, 3.12] [1.98, 2.46, 3.10] [2.40, 2.95, 2.80] [2.80, 3.45, 2.25] [3.20, 2.65, 1.55] [3.60, 1.70, 2.20] [4.05, 1.25, 3.05]. It glides eye to eye to mouth, flipping tiles; clicks at 1.78 s (ripple to Study No. 25); then remixes the new face. Press scale 1 − 0.14 × clamp(1 − |t − tClick − 0.05| / 0.11, 0, 1). Record 4.0 s at 60 fps.

QUALITY BAR
- 60 fps at DPR 2 with several tiles turning at once.
- The face stays legible in every frame: one eye line, one scale, no dark holes.
- Tiles turn as stiff cards with perspective and darkening; no gaps, outlines, drop shadows or glow.
- Grain is locked to device pixels and never crawls. Same seek time, same frame.
- No extra chrome: no buttons, pills, badges or hover outlines.
```

### Asset prompts

#### study24.jpg – study28.jpg (1400×1680, JPEG)
Five original portrait studies that share one face geometry (same eye line, same face scale): generate study 24 first with any image model, then the other four with study 24 attached as the framing reference, then scale, shift and crop each to 1400×1680 so the pupils land at 30% and 50% across and 41.7% down (the centres of cells row 2, cols 1 and 2 of the 5×6 grid) with the lips inside row 3; the page swaps 280 px tiles between them, so any misalignment shows.

```text
Museum photograph of an original oil painting: a portrait study of [SITTER]. Background: [BACKGROUND]. This is an original sitter and an original composition, not a copy of any existing painting.
STRICT FRAMING (the image will be cut into a 5-column by 6-row tile grid and several portraits must line up feature for feature): vertical 2:3 canvas, head and shoulders, the face large in the frame. Head turned only slightly (about 15 degrees) toward the viewer's left, eyes looking straight at the viewer, head upright and level (no tilt). The bridge of the nose sits 40% of the width from the left edge. The eye line is level and sits exactly 40% of the height from the top edge. The two pupils are [PUPILS] of the image width apart. The centre of the mouth is [MOUTH] from the top, the chin [CHIN] from the top. Shoulders run off both side edges and off the bottom edge.
For every study after study 24, attach study 24 and add: keep exactly the same framing, head size, head angle, eye line, pupil spacing, nose position and mouth position as the attached reference image. Only the sitter, costume, background and palette change; the palette below overrides the reference palette.
Style: [STYLE], evenly lit museum photograph. Palette: [PALETTE]. No text, no signature, no frame, no border, no watermark. Highest resolution and finest detail possible. It is shown edge to edge as a large flipping-tile mosaic on a dark website.

VARIANTS

Study 24 (the framing anchor, generate first). Pupils 19%, mouth 52%, chin 60%, top of the hair about 16% from the top.
- Sitter: a young woman, painted on wood panel in the manner of a late fifteenth-century Italian panel portrait. She has auburn hair parted in the middle and softly bound back, pale warm skin, a calm closed-mouth expression, and wears an ochre and gold silk brocade gown with a sheer gauze veil at the neckline.
- Background: deep umber darkness behind the head, opening lower down into a soft hazy distant landscape of blue-grey hills and a few feathery dark trees beside her shoulders.
- Style: real oil paint on panel, fine craquelure, soft sfumato modelling, warm aged varnish, visible fine brushwork, deep rich shadows.
- Palette: umber #1A140F, ochre gold #B9832F, skin #E7C9A8, hazy blue #6E8796.

Study 25. Pupils 20%, mouth 54%, chin 61%.
- Sitter: a young woman in the manner of a seventeenth-century Northern European portrait. Dark brown hair pulled smoothly back from a centre parting, pale cool skin with rosy cheeks, calm closed-mouth expression, a small pearl stud earring, a wide crisp white lace millstone ruff fanning around her neck, a black-green silk velvet bodice.
- Background: plain deep olive-brown, slightly lighter behind her head.
- Style: real oil paint on fine linen canvas, crisp precise detail in the lace, smooth glazed skin, soft window light from the left.
- Palette: olive-brown #2A2A1E, velvet green #1E2F26, lace white #EDEAE2, skin #EBC9B3, pearl grey #CFCFCB.

Study 26. Pupils 20%, mouth 54%, chin 61%.
- Sitter: a young man in the manner of a sixteenth-century Italian court portrait. Short dark brown hair, clean shaven, olive skin, composed serious expression, a crimson silk velvet doublet with a high standing collar embroidered in gold thread.
- Background: deep bottle-green damask drapery with soft folds.
- Style: real oil paint on wood panel, fine craquelure, smooth enamel-like modelling, sharp contour of the face.
- Palette: bottle green #1D3329, crimson #7A1622, gold thread #C7A04A, skin #D9AE8C, deep brown hair #2B1C14.

Study 27. Pupils 20%, mouth 54%, chin 61%.
- Sitter: an old scholar in the manner of a seventeenth-century Baroque character study. Long silver-white beard that starts below the lower lip, so the lips stay visible, swept-back white hair, deeply lined forehead, weathered ruddy skin, thoughtful gaze, wrapped in a heavy deep ultramarine blue wool cloak.
- Background: warm dark brown with soft light falling from the upper left.
- Style: real oil paint on canvas, strong chiaroscuro, thick confident impasto in the beard and highlights.
- Palette: dark brown #1C1510, ultramarine #1F2F5E, beard silver #D8D4CC, ruddy skin #C98E6E.

Study 28. Pupils 20%, mouth 54%, chin 61%.
- Sitter: a young woman in the manner of an early nineteenth-century Neoclassical portrait. Dark brown hair gathered up with short soft curls framing the forehead and temples, porcelain skin, gentle closed-mouth expression, a high-waisted white muslin dress with a deep scarlet cashmere shawl draped over both shoulders.
- Background: smooth cool grey-green gradient, lighter behind the head.
- Style: real oil paint on canvas, smooth polished finish with no visible brushstrokes in the skin, soft diffuse light.
- Palette: grey-green #4E5A54, scarlet #8E1F1F, muslin white #ECE8E0, skin #EED3C2, hair #2E1F18.
```
