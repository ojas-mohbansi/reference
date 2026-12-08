## 02 · Swatch Coil
> A textile studio page where forty stitched fabric swatches lie wound in a flat coil around a wooden spool; pull the end and the tape unrolls across the table in an S-curve, tap the spool and it snaps back.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for an invented cloth studio called "Ravel". It renders with plain WebGL2 (three small shader programs, no library) and loads two images from assets/: swatches.webp (a 2048x1280 atlas of 40 fabric squares) and spool.webp (a 512x512 top-down wooden spool flange with alpha). Fonts come from Google Fonts: Newsreader 400/500 (display serif) and Inter Tight 400/500.

LOOK
- Light, calm, top-down still life on a cool grey cutting table. Page background #E6E9EC under a fixed layer "radial-gradient(75% 70% at 28% 22%, #F3F5F7 0%, #E8EBEE 55%, #DCE0E4 100%)" (light from the upper left) plus a 5% multiply SVG fractal-noise grain. Ink #14181D, muted text #5E6670 / #6B737C. No boxes, no pills, no borders.
- Header, padding 30px 48px: brand "Ravel" in Newsreader 28px, letter-spacing -0.01em. Right nav in Inter Tight 13px #5E6670, 32px gaps: "Library", "Mills", and "Order the sample box" in ink with a 1px rgba(20,24,29,.35) underline.
- Bottom left (left 48px, bottom 44px, max-width 560px): h1 "The Spring Cloth Library" in Newsreader 42px, one style, one line, line-height 1.04, letter-spacing -0.02em, ink colour. Below it, 12px gap, Inter Tight 14px/1.5 #5E6670, max-width 380px: "Forty cloths from six mills, stitched onto one roll. Pull the end to unroll it, tap the spool to wind it back."
- Bottom right (right 48px, bottom 44px), right aligned: a live length reading in Newsreader 44px tabular numbers, e.g. "1.98" followed by a 22px grey "m", and below it Inter Tight 13px #6B737C: "of 3.00 m unrolled". Each swatch counts as 7.5 cm, so the value is U / 64 * 0.075 m.
- Hover label: a 1px rgba(20,24,29,.55) hairline leader (34px) that leaves the lifted swatch across the tape, then the cloth name in Newsreader 22px and below it Inter Tight 12.5px #5E6670, e.g. "Cotton velvet, 340 g/m²". On a level run of tape the leader goes up (down if the swatch is above y 250 in the design frame); on a steep run it goes sideways, away from the nearest tape. It draws its line length and fades in with the hover spring.
- The cloth: 40 square swatches of 64 design px, sewn edge to edge into one tape. Both long edges are pinking-shear zigzags (9 teeth per swatch, amplitude 4.2% of the width plus a 1.2% inset), and the two raw ends of the tape are pinked too. Each seam has a 1.4px dark line, a faint raised ridge just after it, and a running stitch 5.2px from the seam: dashes at 8 per swatch width in thread #575E6B on light cloth or #E0E3E8 on dark cloth, with a faint stitch shadow 1px beside it.
- Lighting is one light from the upper left, L = normalize(-0.45, -0.60, 0.66). Every swatch is shaded from its real normal; silk has a sharp sheen (power 24, strength 0.5), velvet a broad one (power 6, 0.22) and darkens as its pile tilts, denim and linen a trace, wool none. Edges darken 14% (curl) and soft cross folds ripple along the free tape.

ASSETS
- swatches.webp: 8 columns x 5 rows of 256px cells. Row 0 linen, 1 wool, 2 velvet, 3 denim, 4 silk; eight colours per row (see the asset prompt). Each swatch samples its cell inset by 4px.
- spool.webp: the round top of a turned ash-wood spool with a brass ferrule, cut out to a perfect circle.

HOW IT RENDERS
- Everything is laid out in a 1440x900 design frame, scaled by S = min(W/1440, H/900) and centred. Canvas size = CSS size x min(devicePixelRatio, 2). A vertex shader maps design px to clip space with a slight top-down perspective: q = c + (p - c) * 1800 / (1800 - z), c = (720, 450), z = height above the table in px.
- The tape is one material coordinate s from 0 (inner end, under the spool) to L = 40 x 64 = 2560. The spool centre is (360, 405), flange radius 112, flange height 30.
- Wound part: an Archimedean spiral r = 104 + B*theta, B = (64 + 7) / 2pi (7px gaps between loops). theta(s) comes from a 1px arc-length lookup table built at load. A point at s sits at angle a = phi - theta(s); the coil angle phi = pi/2 + theta(L - U) + kick, so the tape always leaves the coil at its bottom, heading right, and the whole coil (and the spool image) turns as it unwinds.
- Free part: the last U px of tape follow a path made of a cubic bridge from the departure point (along the spiral tangent) to a fixed anchor (600, 716), then a Catmull-Rom S-curve through (600,716) (800,716) (930,640) (985,468) (1036,292) (1150,206) (1266,262) (1310,432) (1336,612) (1420,738) (1560,786), sampled 40 points per span. The bridge is rebuilt every frame because the coil shrinks. Points and tangents are looked up by arc length (binary search, tangents by +/-2.5px central differences).
- Each frame the CPU writes a mesh of 40 swatches x 12 segments x 2 sides (15 floats per vertex: position + height, normal, uv, atlas cell, material + end flags, fold amount, s, tangent). Height z(s, w): a 3.2px hump over the first 90px where the tape leaves the coil; the held end lifts by 24 x hold x exp(-(U - d)/150); fast motion lifts the free tape up to 5px; a hovered swatch lifts 17 x hover x gaussian(width 0.78 swatch) and domes across its width (0.74 + 0.26 cos). Normals come from finite differences of z along and across.
- Shadows: two triangle strips under the tape (one row every 8px), a tight contact layer (blur 1.4 + 0.3z, alpha 0.42) and a soft layer (blur 7.5 + 0.95z, alpha 0.17, offset x1.3), both shifted by (0.50, 0.68) x z and fading with height (alpha / (1 + z/34)). The fragment shader feathers them across the width with a smoothstep. The soft layer pools into the gaps between loops. Shadow colour rgb(0.07, 0.09, 0.13), premultiplied alpha blending.
- The spool flange is a rotated textured quad at height 30 with a slight rim darkening, over a large soft shadow (radius x1.12, offset 0.5/0.68 x 36) and a tight contact shadow.

INTERACTION
- Drag anywhere (mouse or touch, pointer capture): the tape end chases the pointer along the path. Each step the target length is the nearest path point to the pointer searched within +/-380px of the current length, clamped to 0..1720.
- Wheel or trackpad: scrolling down unrolls, up winds back (1.1 design px per wheel px). Arrow keys move 2 swatches; Space or Home winds back.
- Click or tap the spool (or a quick tap on the coil): the tape recoils to 0.
- Hover a swatch (hit test in each swatch's local frame, ignoring those under the spool): it lifts, its neighbours bulge with it, and the hairline label appears. The pointer cursor is grab, grabbing while dragging, pointer over the spool.

MOTION (fixed 1/60 s steps, accumulator capped at 0.2 s)
- Unrolled length U is a spring toward its target: dragging k 300, damping ratio 1.0; resting k 90, 0.9; recoil k 62, 0.42. When U would go below 0 it is clamped and bounces back with 28% of its speed, and the impact kicks the spool angle (spring k 140, damping ratio 0.22), so the coil overshoots and settles like a tape measure.
- Held-end lift: spring k 220, damping ratio 0.55 toward 1 while dragging, 0 after release, so the end drops with a small bounce.
- Hover: per-swatch spring k 190, damping ratio 0.52.
- Speed is smoothed (rate 7/s) and drives a sideways ripple along the free tape, amplitude up to 5.5px, phase 0.03*d - 0.03*U, plus extra fold shading.
- The canvas fades in over 0.5 s once both images are decoded; the HTML text paints first.

RECORDING MODE
- With ?capture=1 the body gets "is-capture", a white pointer cursor (#capCursor) is shown, and the timeline is a pure function of time: window.__seek(t) replays the simulation from frame 0 in 1/60 s steps (cached) and draws frame round(t*60); window.__ready() turns true after images and fonts load.
- Beats (7.0 s): 0-0.36 s the cursor moves to the tape end; 0.36-2.36 s press and pull 1690px along the path (cubic ease in-out), the coil spins and shrinks; 2.36 s release, the end drops; 2.56-2.98 s move to "Garnet Velvet" and hover until 3.62 s; move to "Houndstooth" and hover 4.02-4.46 s; 4.96 s click the spool, the tape whips home with bounces and the spool overshoots; the cursor drifts away to 7.0 s with the coil back as in frame 0, so the clip loops.

QUALITY BAR
- 60 fps at DPR 2 on a laptop; per-frame CPU work stays a few hundred vertices.
- The cloth must read as real fabric: visible weave, pinked edges, stitched seams, sheen on silk and velvet, and soft shadows that grow and drift when a swatch lifts.
- One light direction for shading, shadows and the spool.
- No gaps or kinks where the tape leaves the coil; the coil turns exactly as much as the tape unrolls.
- The label never covers the tape it describes; text stays inside the frame. No clutter, no badges, no beige.
- Headline in one style (no italic word), no arrow glyphs, no dot separators, no eyebrow or numbered labels, no mono caption lines.
```

### Asset prompts

#### swatches.webp (2048×1280, WebP)
Texture atlas of 40 fabric squares (8 columns × 5 rows, 256 px cells), cropped from five generated sheets of eight samples each (4 × 2 grid, 2048×1024): crop each 512 px grid cell inset by 34 px and resize it to 256 px. Row order in the atlas: linen, wool, velvet, denim, silk.

```text
Eight samples per sheet, one sheet per family:
- Linen: washed white linen (#EEF0EF), cool fog grey linen (#B9BFC4), slub sage green linen (#9AAE9B), deep indigo linen (#26355F); oyster grey herringbone linen (#CFCBC4), charcoal linen (#3E4247), soft lake blue linen (#7F9CB4), dark pine green linen (#2F4A3C). Coarse visible plain weave and slubs.
- Wool: navy wool flannel (#1F2A44), mid grey melange tweed (#8C9096), forest green donegal tweed with flecks (#33503F), oxblood burgundy boiled wool (#5E1F2A); light grey wool houndstooth (black and white small check), steel blue worsted twill (#4F6A8A), charcoal herringbone tweed (#4A4A4E), mustard ochre wool boucle (#B8892E). Fuzzy fibres, visible twill and tweed structure.
- Velvet (cotton and silk velvet with soft pile sheen and a gentle highlight gradient across each square): deep emerald (#0F5B4A), midnight blue (#16244E), plum aubergine (#4A1E45), garnet red (#7A1526); dusty teal (#2E6E73), graphite grey (#3A3D42), cobalt blue (#2440A8), olive moss (#55602C). Rich, lustrous, plush pile.
- Denim and canvas: raw dark indigo selvedge denim (#1C2B4B) with visible diagonal twill, mid-wash blue denim (#4E6D93), light bleached denim (#9DB3CC), black denim (#232427); grey overdyed denim (#5D6670), indigo chambray (#6E86AD), stone white canvas (#E3E4E1), rinse blue broken twill denim (#2D4570). Visible twill lines and slub yarn.
- Silk (liquid sheen and soft highlight bands): pearl white silk satin (#EDEEF0), silver grey silk dupioni with slubs (#AEB3BA), ice blue silk charmeuse (#BFD3E3), ink navy silk twill (#1E2541); jade green silk shantung (#5F9C86), deep teal silk satin (#14555E), lilac grey silk crepe (#A79FB7), black silk faille with ribbed texture (#1A1B1E). Smooth glossy fabric surfaces.

Composition: exactly eight square fabric samples arranged in a precise grid of 4 columns and 2 rows that fills the whole frame edge to edge, every square exactly the same size, separated by straight thin pure white gutters (about 1.5% of the width). Each square is a flat top-down macro photograph of one real cloth sample filling its square completely, the weave and fibres sharply visible, cloth lying perfectly flat. Lighting: soft even overhead daylight from the upper left, very gentle raking light just enough to show the weave, no hard shadows, no vignetting, no folds, no edges of the cloth visible, no stitching, no labels. Photographic, true-to-life textile colours, high detail. No text, no labels, no logos. 2048x1024.
```

#### spool.webp (512×512, WebP with alpha)
The spool flange at the centre of the coil; it turns as the tape unrolls. Generated on white, then cut to a circle and resized.

```text
A single turned wooden thread spool seen from directly above (perfect top-down orthographic view), showing only its round top flange: a disc of light ash wood with fine concentric lathe rings and straight grain, a softly bevelled rim, a small brass ferrule around a dark centre hole. Centered, filling about 80% of the frame, perfectly circular. Soft daylight from the upper left, gentle highlight on the bevel, no cast shadow. Photographic, high detail. no text, no labels, no logos. Plain white background, 1024x1024.
```
