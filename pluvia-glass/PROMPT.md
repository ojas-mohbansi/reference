## 09 · Pluvia Sanctuary
> A spa newsletter footer behind a fogged, rain-covered conservatory window, where real refracting drops grow, merge and run in wandering lanes; hover to loosen the drops with a warm breath, press and drag to wipe the glass clear and watch it fog back over.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) in plain WebGL2 with a DOM newsletter and footer on top: rain running down a fogged window over a twilight conservatory. It loads assets/pluvia_conservatory.mp4 (the room behind the glass), assets/pluvia_conservatory_poster.jpg (its first frame) and assets/pluvia_stone.jpg (the soap stone photograph). Fonts: Cormorant Garamond (400, 500) and Geist (300, 400, 500) from Google Fonts.

LOOK
Full viewport, no scroll, body #0B1C2C. A grid with rows 52fr / 48fr.
Top: the rain panel. A WebGL2 canvas fills it. A radial scrim over it keeps text legible: ellipse 34% 62% at 50% 54%, rgba(5,13,22,.36) → .15 at 55% → transparent. The newsletter is centred in one column:
- Heading "Stay still. Quietly." in Cormorant Garamond 400, uppercase, clamp(26px, 2.25vw, 34px), letter-spacing .16em, colour #F3F6F9, text-shadow 0 1px 18px rgba(3,10,18,.45), 18px below. Add margin-right -.16em so the tracked caps centre optically.
- Copy "We never send noise. Only slow letters — rain notes, new botanicals, small-batch soap stones and the quiet rituals worth waiting for." in Geist 300, clamp(13.5px, 1.04vw, 15.5px), line-height 1.62, rgba(234,240,246,.86), max-width 34em, text-wrap balance, 38px below.
- Form, width clamp(300px, 31vw, 452px). A borderless input (placeholder "Email address", Geist 400 14px, rgba(240,245,249,.74), .42 on focus) and a 22×12 line arrow (stroke 1.15) on a 1px rgba(255,255,255,.40) hairline 11px below. A white 1px line over it scales from the left, scaleX(var(--focus)), .6s cubic-bezier(.16,1,.3,1); :focus-within sets --focus 1. The arrow slides 4px right on hover. A status line 12px under the form reads "Please leave a valid email address." or "Thank you. We write only when it rains."
- No pills, no boxes, no button chrome.
Bottom: two columns, 51% / 49%.
- Left: a white #FFFFFF panel, padding-top clamp(56px, 9.4vh, 94px), padding-left clamp(56px, 8.8vw, 130px). Three max-content columns, gap clamp(48px, 6.6vw, 104px):
  - Sanctuary: Soap stones, Rituals, Rainwater, Shop.
  - Care: FAQ, Shipping & returns, Track an order.
  - Letters: Instagram, Journal, Stockists.
  Geist 13px: headings 500 #15181C (14px below), links 400 #5A6068 on 27px lines, #0E1013 on hover. At the panel bottom, "Privacy policy" and "Terms & conditions", 12px #8A9098, spread across 452px.
- Right: the soap stone photo, object-fit cover at 54% 46% over #14191D, with "hello@pluvia.studio" and "© 2026 Pluvia Sanctuary" (12px, white .82) along its bottom, inset clamp(28px, 3vw, 48px).
- Below 760px the stone panel is hidden.

ASSETS
- pluvia_conservatory.mp4: 1280×448, 24 fps, a muted 7.17 s loop (no visible seam) of the twilight conservatory (a woman resting at the left, candles at the right). Only ever seen through the glass shader.
- pluvia_conservatory_poster.jpg: 1280×448, frame 0 of the loop. Shown until the video plays; no-WebGL fallback.
- pluvia_stone.jpg: 2048×1280, a macro photo of the carved PLUVIA soap on wet basalt.

HOW IT RENDERS
Canvas = panel size × min(devicePixelRatio, 2). A CPU droplet simulation (CSS px, fixed 1/60 s steps) feeds a WebGL2 pipeline.
Simulation (use a seeded mulberry32 and seeded value noise, never Math.random):
- Impacts: 40/s per 1440×468 px, radius 1.15 + 5.25·u^2.6 px. Resting drops grow 0.05 px/s.
- Each spot has a pin radius of 6.4·(0.675 + 0.65·noise(x·0.024, y·0.024)). A drop larger than it slides at target speed max(0, r − 0.6·pin)·26·(0.7 + 0.04r) px/s, approached at rate 5 (speeding up) or 9 (slowing); a drop stalled for 0.3 s rests again.
- Sideways wander = shared noise(x·0.011, y·0.0072) plus the drop's own noise(seed, y·0.019), so neighbours never run in parallel.
- A sliding drop picks up fog water (r³ += 0.32·r·dy, capped at r 11). It sheds a residual drop of 0.2–0.33r every 9–26 px. About every 5 px it leaves a tiny bead (r 0.55–1.4) that evaporates at 0.075 px/s.
- Merge (spatial hash, 16 px cells) when the distance is under 0.84(r1 + r2): volumes add (r = cbrt(r1³ + r2³)), the survivor moves 0.8 of the volume-weighted way with a visual offset decaying at rate 26, and the absorbed drop shrinks into it over 0.09 s.
- At most 2600 drops. Simulate 26 s before t = 0 so the pane starts wet.
- A sliding drop records a trail point (time, kind) every 2.2 px with radius 0.82r·(0.74 + 0.5·noise), so lanes vary in width.
WebGL2 passes per frame:
1. Water map at device resolution: RGBA16F with EXT_color_buffer_float, or RGBA8 with scale uniforms. Instanced quads, additive, metaball kernel (1 − d²/2.25)², which reaches 1.5r. Sliding drops (v > 6 px/s) stretch 14% taller and add four tapering tail kernels behind them, at offset 0.6r·k with radius r(0.6 − 0.11k).
2. Clear map at CSS resolution, MAX blend, one channel per kind (R lanes, G wipes, B breath): one soft disc per trail point, recomputed from its age every frame, so trails fog back over. Drop trails fade over 0.8–6 s. Wipes (softness 0.58, a wide ramp) fade over 1.7–8.4 s. Breath (strength 0.36) fades over 1.5 s. Resting drops over 1.3 px clear a halo of radius 1.6r + 1.2 into R.
3. Blur pyramid of the graded room (9-tap linear-sampled Gaussian): 1/2 resolution, one H+V pass; 1/4 resolution, two H+V rounds at spread 1.8; 1/10 resolution, a veil.
4. Composite:
   - Water: threshold T = (1 − 1/2.25)², fwidth anti-aliasing, height sqrt(f − T), central-difference normals.
   - Wipe edge, so no edge is ever straight: read G through a domain warp (noise at 84 / 23 / 7 px, amplitudes ±20 / ±6.5 / ±1.5 px). Cut it at a noisy threshold of 0.24–0.66 with a ±0.15 feather, and multiply by mix(0.62, 1, ramp) so the edge is soft. As a wipe ages the fog creeps back in patches.
   - Ridge: a noise-broken band just outside the cut grows a fourth bead layer (cell 3.4 px, r 0.42–1.25).
   - Lanes: read R through a ±2.5 px warp and cut at a noisy 0.2–0.6.
   - Fog: 0.80 + 0.20·(low-frequency noise) + 0.08 toward the bottom, multiplied by (1 − clear).
   - Fogged glass = mostly the 1/4 blur, 38% veil and a cool lift, so nothing behind it reads crisply; cleared glass = sharp room with faint finger smears.
   - Beads: three procedural layers on rotated grids, cells 4.4 / 8.6 / 16.5 px with radii 0.3–0.95 / 0.6–2.05 / 1.1–3.1. They grow only where there is fog.
   - Refraction: an inverted offset of slope × mix(8, 24) px, sharp vs blurred samples blended by drop size. The rim darkens to ×0.45 at steep slopes. Add a bottom-edge glow and two speculars (cool pow 170, warm pow 80).
   - Finish: lens vignette 0.42 and ±1.6/255 grain.
   - Grade: desaturate 18%, push blue (×0.86, 1.0, 1.24), keep the candle warmth, then ×1.3.
The room is cover-fitted at zoom 1.03.

INTERACTION
- Hover the glass: a warm breath clears a soft 48 px patch that fogs back over 1.5 s. Drops within 48 px fall to 55% of their pin radius, so they break loose and run.
- Press and drag (outside the form): a wipe of radius 40·(0.78 + 0.44·noise along the stroke), with a visible edge near 0.73R, clears the fog. Drops within 0.78R + 0.3r are swept into the finger. That water, plus 0.11·R per px of fog, comes back as drops of r 2.6–6.2 every 27 px on the stroke's lower lip (at 0.76R) and as tiny ridge beads at 0.70–0.84R on both sides. Release leaves one big drop. These run down through the clear area. Wipes fog back over 8.4 s.
- The room drifts with the pointer through a low-pass filter at rate 2.2.
- Form: validation and the two status messages. Enter or the arrow submits.

MOTION
- Reveal with cubic-bezier(.16,1,.3,1), opacity plus rise: heading .25 s (0.95 s, 14 px), copy .40 s, form .55 s (12 px), footer columns .80 / .92 / 1.04 s, legal row 1.16 s, stone credits 1.24 s (10 px).
- The canvas fades in over 0.9 s once the poster or the video is ready.
- Live: at most 4 sim steps per frame; the video frame is uploaded every frame.

RECORDING MODE
- ?capture=1 adds is-capture to body and swaps the system cursor for a drawn arrow.
- All 172 video frames are decoded up front to ImageBitmaps and cross-blended to 60 fps (frame t·24, mix = fraction).
- window.__ready() is true once fonts, stone photo and frames are loaded; window.__seek(t) steps the sim to t (from the warm-up snapshot when seeking back) and renders.
- Script, 7.4 s:
  - 0.3 s: the cursor enters.
  - 1.0–2.66 s: it presses and scrubs six slanted strokes across the woman (left third, 22–70% height). The turns are staggered and the last stroke runs down-left.
  - 2.66–4.25 s: it hovers down and back up; drops loosen under it.
  - 4.25–5.51 s: four slanted strokes with staggered turns wipe across the candles on the right.
  - 5.6–6.55 s: it glides to the email field, clicks at 6.72 s; the focus line sweeps in over 0.62 s.
  - By the end, the first wipe is fogging back over.

QUALITY BAR
- 60 fps at DPR 2. In capture mode every frame is a pure function of t.
- Drops read as water lenses, never flat blobs or cartoon shapes.
- Running drops wander, stall and merge; trails are clear lanes that fog back over.
- Every wipe edge is soft, ragged and rounded. No straight runs, no corners.
- Text stays legible over the moving room; the soap photo is sharp at 2x.
- No pills, badges, glows or neon. No extra copy.
```

### Asset prompts

#### pluvia_conservatory.mp4 (1280×448, H.264, 24 fps, 7.17 s loop)
The moving room behind the glass: an image-to-video clip made from one still, cropped to a wide band and looped. The page shows it only through fog and drops.

```text
Seamless 7.17 s loop, 1280×448, 24 fps, H.264 (CRF 20, GOP 12, no audio). Made from an 8 s image-to-video clip
whose start and end frame were the same still; the band y = 104–552 of the 1280×720 clip was kept and the last
18 frames were cross-faded into the first 18 so the loop has no seam. The poster is frame 0 of the loop.
The page only ever shows it behind fogged, rain-covered glass.

## Start (and end) frame — still image, 2560×1440
Cinematic still photograph of a Victorian glasshouse conservatory interior at blue-hour twilight, seen from just outside its glass wall at eye level, a clean clear view (no rain, no water drops, no condensation, no window frame in the foreground).
Inside: lush dark-green ferns, a large monstera, slender kentia palms and trailing ivy in old terracotta pots; slim black wrought-iron glazing bars and the pitched glass roof beyond, glowing deep twilight blue.
In the left third (centre around x = 24%), a calm woman sits in profile facing right on a low stone bench, eyes closed, head tilted slightly back as if resting, dark hair loosely pinned up, an off-white linen robe falling off one shoulder, completely still and serene.
On the right (x = 68–90%), a low stone ledge holds a cluster of lit ivory pillar candles at different heights; their small warm flames make soft round amber highlights, and a thin veil of warm steam drifts in the air.
Lighting: dominant cool blue twilight ambient from the glass roof, deep slate-blue shadows; warm candlelight rims the woman's face and the near leaves. Camera: 50 mm, f/2, focus on the woman, gentle shallow depth of field, soft film grain, photoreal.
Composition for a very wide crop: all subjects sit in the central horizontal band (y = 20–80%); the top 18% is dark glass roof and the bottom 18% is dark stone floor and foliage. The exact centre of the frame (x = 38–62%) is calmer and slightly darker: out-of-focus foliage and misty blue glass, no bright lights there.
Palette: shadows #0B1C2C, deep blues #0D2438, blue-grey mids #3F6D8E, mist #8FA9BC, candle amber #D99A55, leaf greens desaturated toward blue #1E3A36.
No text, no labels, no logos, no watermark, no people other than the one woman.
It will be shown as the moving background behind a fogged, rain-covered window, blurred, across a very wide 3:1 web panel.

## Video prompt — image-to-video, 16:9, 8 s, start frame = end frame = the still above
Locked-off tripod shot, absolutely no camera movement, no zoom, no pan. A calm, nearly still moment inside a candlelit Victorian glass conservatory at blue-hour twilight. The woman stays seated with her eyes closed and breathes slowly; only her shoulders rise and fall gently and a few loose strands of hair stir. The candle flames flicker softly and their warm glow breathes on the nearby leaves. Thin wisps of warm steam drift slowly upward and to the right. Palm fronds, ferns and trailing ivy sway very gently in a soft warm air current. The scene ends in the same pose it began. Photoreal, natural slow motion, no new objects, nobody enters, no text.
```

#### pluvia_conservatory_poster.jpg (1280×448, JPEG)
Frame 0 of the loop above, exported as a still. It shows until the video plays and is the fallback when WebGL is unavailable. No separate prompt: export the first frame of the finished loop.

#### pluvia_stone.jpg (2048×1280, JPEG)
The soap stone photograph that fills the right half of the footer.

```text
Macro product photograph of a hand-carved bar of solid soap, the shape of a smooth rounded river stone: a soft rectangular slab with eased, hand-filed edges, matte and slightly chalky, cool pale stone-white (#E4E4DF lit face, #B9BBB8 side bevel), its top face debossed with the word "PLUVIA" in a classical Roman serif capitals, cleanly carved and shallow, letters crisp and evenly spaced.
It rests at a slight counter-clockwise angle, filling the right-centre of the frame, on a bed of wet black basalt pebbles and a flat slate stone, all glistening with tiny water droplets and thin films of water; a few droplets bead on the soap's top edge.
Lighting: soft cool blue-grey twilight window light from the upper left, a gentle rim on the soap's far edge, crisp tiny white specular glints on the wet pebbles, deep cool shadows (#14191D) under the bar so it sits in the stones.
Camera: 100 mm macro, f/5.6, the soap fully sharp front to back, pebbles falling softly out of focus toward the frame edges; photoreal, high micro-detail in the soap's matte grain and the stone texture.
Palette: basalt #1A1F23, slate #2B3238, cool highlights #C9D3DA, soap #E4E4DF. No other text, no labels, no logos, no watermark, no hands.
It fills a 49% × 48% footer panel with object-fit: cover, shown at up to 1412×864 device pixels, so keep the soap within the central 70% of the frame.
```
