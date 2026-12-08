## 10 · Alpenbahn Press
> A pale engraved-paper footer for an alpine press: a copperplate steam train with turning wheels and working rods crosses a seven-arch stone viaduct under stippled ink steam. Move the pointer to set its speed, click to blow the whistle.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework, one Canvas 2D canvas plus HTML/CSS, Newsreader and Inter from Google Fonts) for "alpenbahn", the footer of Alpenbahn Press. A copperplate-engraved steam locomotive, tender and two coaches cross a seven-arch stone viaduct, trailing stippled ink steam, in an endless 7.4 s loop. It loads two transparent WebP line engravings from assets/: alpen_viaduct.webp and alpen_train.webp. Spokes, rods, crosshead and steam are drawn in code with seeded randomness (mulberry32).

LOOK
- Full viewport, no scroll. Outer sheet #F4F6EF. Inside it a "plate" inset clamp(12px, 1.3vw, 24px), fill #EFF2E8, radius 1.5px: the pressed plate mark of an intaglio print. Outer shadow -1px -1px 0 rgba(255,255,255,.85); an ::after with inset 0 0 0 0.5px rgba(27,42,34,.11), inset 1.5px 1.5px 1.5px rgba(27,42,34,.075), inset -1px -1px 0 rgba(255,255,255,.75), inset 0 0 48px rgba(27,42,34,.035).
- Ink #1B2A22, secondary #33433A, tertiary #5E6C63. One ink on one paper; tone comes only from line density.
- Masthead, centred, top padding clamp(34px, 6.1vh, 62px):
  - a 34px compass-wheel emblem in SVG, 15px gap;
  - wordmark "alpenbahn", Newsreader 470, clamp(46px, 4.15vw, 64px), optical size 72, line-height 0.96, letter-spacing -0.03em, 13px gap;
  - tagline "The scenic route to enduring craft. Survey, draft, and deliver across every pass." Newsreader italic 400, clamp(16px, 1.32vw, 19px), optical size 18, line-height 1.42, #33433A, 25px gap;
  - nav "Timetables", "Cartography", "Monographs", "For Studios", "For Archives", "About", "Journal", "Contact": Inter 13.5px, letter-spacing 0.012em, #33433A, padding 3px 14px, between them 2.5px dots in #5E6C63 at 70%. Hover: ink colour and a 1px underline growing from scaleX(0.3) to 1 (0.35 s, cubic-bezier(0.16, 1, 0.3, 1)). Below 720px: 12.5px, padding 3px 9px, no dots;
  - imprint "© 2026 Alpenbahn Press AG, Chur", Inter 11.5px, letter-spacing 0.05em, tabular numerals, #5E6C63, 17px above.
- Scene width = max(W, min(0.75·H, 1.8·W)), centred (so tall phones crop both sides). The viaduct spans it, parapet top at max(71.5% of plate height, the height at which the piers still run off the bottom). The train strip is 60% of the scene width and stands on the parapet.
- A paper grain covers everything with mix-blend-mode: multiply.

ASSETS
- alpen_viaduct.webp, 3841×1281, RGBA: ink-only engraving of the viaduct, parapet top at y 348.3.
- alpen_train.webp, 3840×816, RGBA: coach, coach, tender, 4-4-0 locomotive facing right. Ink lines over a #EFF2E8 body silhouette, with a transparent ring cut inside every wheel between hub boss and tyre. Rail line at y 806.1, smokestack mouth (3494.1, 24).
Both are vector-traced from generated images (see the asset prompts), so lines stay sharp at any size.

HOW IT RENDERS
- One canvas fills the plate, backing store = CSS size × min(devicePixelRatio, 2), alpha: false. Per frame: fill #EFF2E8, viaduct, chimney steam, then for each visible copy of the train its wheels, the train image and its rods, then drain-cock steam.
- On resize both images are pre-scaled once to their exact device size (halving with imageSmoothingQuality "high", then one final draw) and blitted 1:1 at integer device pixels.
- Wheels (image px) are drawn under the image and show through its rings. Drivers: x 2742.8 and 3015.8, y 668.3, R 137.65, ring 29.5 to 110, 12 spokes. Coaches (x 249.9, 744.4, 1224.0, 1713.5, y 719.2), tender (x 2099.7, 2381.7, y 722.4) and pilot truck (x 3327.6, 3552.5, y 723.5): R 81 to 87, rings about 19 to 61, 8 spokes. No strobing at 60 fps.
- Each wheel: clip to the ring, fill paper, horizontal hatching (2.45 px pitch, 1.3 px lines) above a frame line, then tapered spokes (half-width 6.6 to 4.3 on drivers, 4.6 to 3.1 otherwise) filled paper with ink edges: 1.75 px on the side away from a fixed upper-left light, 0.95 px on the lit side. Drivers add a crescent counterweight opposite the crank (±0.74 rad, 0.56 of the ring radius to the rim) hatched at a fixed 45° (3.1 px pitch), and a crank boss r 17. Then a hub collar and the tyre's inner ring. Widths are device pixels.
- Wheel angle = distance / R. Non-driver wheels get a factor k (under 1%) so their spokes repeat exactly each loop.
- Running gear (image px): crank throw 57.8. Coupling rod (half-width 7.2, bosses r 16) between the driver crank pins. Guide bars at y 582.7 ± 14.2, 6.2 thick, x 3036.5 to 3199.7, with a hatched yoke from the running board (y 524.1). A 39-wide crosshead slides at x = crankX + sqrt(385.6² − dy²), with a piston rod to the cylinder. Main rod, 385.6 long, from the rear crank pin to the crosshead, tapered 9.4 to 6.6, bosses 19 and 12.5. Each part is a union shape (stroke and fill in ink, then fill paper) so overlapping bosses share one outline; rods get a fluting line and two lower shadow lines.
- Steam: 40 puff templates, one per exhaust beat (10 turns × 4 beats). Each has 5 to 7 lobes of 300 × (radius/0.55)² dots, rejection-sampled on a lit sphere, light (−0.52, −0.62, 0.59): keep probability 0.03 + 0.97·dark^2.6, plus 0.22 on the shadow-side rim and 0.07 on the lit edge. Dots inside 0.9 of a nearer lobe are skipped, giving crisp cauliflower edges.
- Puff motion is closed form in age a, with U = train width/1000 and strength s (1.0/0.84 alternating, ±8%): x = sx + v(1 − e^(−2.7a))/2.7 − 16U·a with v the train speed (it leaves at train speed, drags to rest, drifts back); y = sy + vy(1 − e^(−2.6a))/2.6 − 5U·a, vy = −(170 + 40s)·U·s; R = U(6 + 39(1 − e^(−1.45a)) + 5a)(0.84 + 0.28s). Lobes orbit and spread, dots jitter by 0.035R(0.25 + a). Each dot has a survival threshold against a fade (in over 0.07 s, out from 30% to 100% of a 2.75 s life), so puffs thin dot by dot while dots shrink to 62%.
- Dots are batched into 4 Path2Ds at 25/50/75/100% alpha. Drain-cock puffs (70 dots, 1.05 s life, 78% alpha) spit from the two cylinder cocks on alternate beats. Dot size scales with clamp(W/1400, 0.8, 1.45), dot count with min(1, (U/0.864 × 1.0286/dotScale)²), so ink coverage holds at every size.
- Grain: one 512 px tile made at load: tileable value noise at 8, 32 and 128 cells (0.022, 0.016, 0.012), per-pixel tooth 0.016, rare flecks, 150 wrapped cotton fibres (rgba(40,56,46, 0.022 to 0.052), 0.45 to 0.9 px, 5 to 23 px long). Shown at 512/dpr CSS px.

INTERACTION
- Pointer x is the regulator: speed 0.6× at the left edge to 1.6× at the right, eased at 3.2 per second; leaving the window returns 1×. Reduced motion: 0.35×.
- Click or tap the scene: a whistle of 5 bigger puffs (strength 1.45), 70 ms apart, pausing 0.16 s after the third.

MOTION
- One loop = 7.4 s = exactly 10 driver turns (10·2π·137.65 image px = 1.35 plate widths, about 0.18 plate widths per second), so everything repeats seamlessly. The loop is shorter than plate + train, so draw the train at its wrapped nose position and again one loop ahead: the next locomotive noses in while the last coaches still cross, and the bridge is never empty. Both copies share wheel angles. The nose starts at 0.8 − 2.0 × speed (43.5%), centring the whole train at 2.0 s, and wraps to 15% off the left edge. Start angles: 0.35 rad on drivers, i × 0.7 rad on wheel i.
- Live: the clock advances by dt × speed (dt ≤ 50 ms).

RECORDING MODE
- ?capture=1 adds is-capture to body, stops the live clock and exposes window.__ready() (images decoded and pre-scaled, fonts and grain ready) and window.__seek(t), which renders t mod 7.4. Beats: 0 s train under a full plume, nose at 43% of the width; 0.9 to 3.1 s whole train on the bridge, centred at 2.0 s (thumbnail); locomotive gone at 4.2 s; next locomotive enters at 5.0 s while both coaches are still crossing; last coach leaves at 6.4 s; 7.4 s loops to frame 0.

QUALITY BAR
- 60 fps at DPR 2, under 4 ms of render per frame.
- Engraving lines sharp at 2x: real hatching, no grey halftone, no scaling blur.
- Spokes, rods and crosshead in exact step with the train.
- Steam visibly made of dots, thinning to nothing.
- One ink on one paper. No gradients, boxes, pills or extra labels.
```

### Asset prompts

#### alpen_train.webp (3840×816, WebP with alpha)
The train strip: locomotive, tender and two coaches as one line engraving. The page draws the spokes and rods over it. Generated at 2172×724 by any image model, then vector-traced (see the note below the prompt).

```text
A 19th-century copperplate line engraving (burin engraving, as in an 1870s railway engineering atlas) of a short Swiss alpine passenger train in strict side elevation, facing right, camera perfectly side-on and level (orthographic, no perspective, no three-quarter view). From right to left: an American-type 4-4-0 steam locomotive (tall flared bonnet smokestack at the front, square headlamp box, sand dome and steam dome on the boiler, bell, wooden cab with arched windows, cowcatcher pilot, four-wheel leading truck, two large spoked driving wheels with crescent counterweights), its four-wheel coal tender heaped with coal, then two matching wooden clerestory-roof passenger coaches with panelled sides, rows of arched windows and open end platforms with railings. All vehicles stand on one level baseline with small even gaps at the couplers, the whole train spanning the full width with a small white margin at both ends.

Style: pure black ink lines on pure white paper. Bold confident outlines; all shading made only with parallel hatching and cross-hatching of clean, evenly spaced, tapered burin lines; curved contour hatching follows the boiler and smokestack; light from the upper left so the lower and right faces carry denser cross-hatching. Line density is medium-coarse, like an engraving meant to be printed small: every hatch line is clearly separated by white space at least as wide as the line itself. No grey tones, no wash, no halftone, no stipple dots, no smudges, no soft shading.

Wheels: draw every wheel complete as a clean spoked wheel with a plain circular tyre, fully visible, not hidden behind skirts. Do NOT draw any side rods, main connecting rods or crossheads (they are animated separately); the cylinder and its slide guides are drawn.

Nothing under the wheels: no rails, no ground, no shadow. Plain pure white background (#FFFFFF). No text, no numbers, no lettering on the vehicles, no logos, no border, no frame. Shown as a cut-out crossing a stone viaduct in an animated web footer.
```

After generation: upscale 2× (Lanczos), nudge the four vehicles onto one rail line, threshold at 150/255 and vector-trace (potrace, turdsize 3, alphamax 1.0). Render antialiased at 3840×816 with the ink as #1B2A22 and a #EFF2E8 silhouette filling the body, then cut a transparent ring inside each wheel between hub boss and tyre. Save as lossless WebP.

#### alpen_viaduct.webp (3841×1281, WebP with alpha)
The seven-arch stone viaduct, full-bleed across the bottom of the plate, as ink-only alpha. Generated at 2172×724 by any image model, then vector-traced.

```text
A 19th-century copperplate line engraving of a monumental Swiss alpine railway viaduct in strict front elevation: seven tall semicircular stone arches with dressed voussoirs and keystones, square brick-coursed piers with moulded imposts, a horizontal string course with a dentil row, and a flat stone parapet whose straight top edge runs perfectly level across the full width at about 15% from the top of the image (the area above it is empty white paper). Abutment towers at both far edges. Between and behind the piers, a rocky alpine gorge drawn in light open contour lines: steep scree slopes rising at the left and right edges, distant ridges seen through the arches. The piers continue down past the bottom edge of the image.

Style: pure black ink lines on pure white paper, crisp burin lines. Masonry courses drawn as clean individual stones with thin mortar lines; the arch soffits (the curved undersides inside each arch) are shaded with dense even parallel hatching and cross-hatching so they read darkest; the light comes from the upper left. Line density is medium: every line clearly separated by white space, no ultra-fine hatching. No grey tones, no wash, no halftone, no stipple dots, no smudges, no paper texture.

Plain pure white background (#FFFFFF). No train, no people, no birds, no clouds, no text, no numbers, no logos, no border, no frame. Shown full-bleed across the bottom of a web footer, at 2x, behind an animated train that runs along the parapet top.
```

After generation: upscale 2× (Lanczos), threshold at 150/255, vector-trace (potrace, turdsize 3, alphamax 1.0) and render antialiased at 3841×1281 as ink-only alpha in #1B2A22. Save as lossless WebP.
