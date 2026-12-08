## 05 · Kilo Audio
> A black mastering-studio page where thick polished chrome coins float and spin in the hero, tilt toward your cursor, drop into a paragraph as tiny spinning inline coins while the words light up, and one returns as the centrepiece of a stats section.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for "Kilo Audio.", a precision mastering studio. It uses three.js r170 imported as an ES module from https://unpkg.com/three@0.170.0/build/three.module.js, Google Fonts (Instrument Serif regular + italic, Inter 400/500/600), and no image files: every texture is drawn in code.

LOOK
- Pure black page. One fixed transparent WebGL canvas (z-index 12, pointer-events none) draws every coin above the DOM stage.
- Fixed top bar (top 20px, 36px side padding): "Kilo Audio." (Inter 15px/500); a centred pill nav (rgba(18,18,21,.86), inset hairline rgba(255,255,255,.08), 16px blur) with "Overview", "Curves", "Studio" (11.5px/500, #9496A0); the active one is a #F3DF74 capsule with #0B0B0C text. Right: "96 kHz / 32-Bit" (10.5px, 0.1em, uppercase, #62646D).
- The stage has a CSS mask (transparent 0–64px, opaque from 150px, fading out over the last 34px), so text under the nav dissolves instead of being cut.
- Hero: copy bottom-centred (padding-bottom clamp(34px, 5.4vh, 56px)). Headline "Sound Holds. Learn / the Curve" ("Curve" italic) in Instrument Serif clamp(48px, 5.4vw, 80px), line-height .96, -0.022em. Below: "PRECISION MASTERING FOR MODERN RELEASES" (Inter 10px/500, 0.24em, #9C9EA8), "Analog headroom, calibrated loudness and transparent phase alignment for records that last." (13px/1.6, #8A8C95, max 380px), and a #F3DF74 pill button "Enter Studio" (12.5px/600, 11px 26px).
- Above the copy, a row of four large coins: diamond cut-out, hexagon cut-out, four-point star cut-out, 2×2 grid of rounded squares. Radius R = min(14.2vw, 22.5vh, 240px), centres at vw/2 ± 0.17vw and ± 0.51vw (the outer two are half off-screen), y = max(118 + 0.95R, 33.5vh).
- Manifesto: centred block, max-width 20.6em, Instrument Serif clamp(30px, 2.9vw, 44px), line-height 1.2, -0.012em, left-aligned: "Sound shapes the weight of every record, yet hearing balance with clarity is a craft you can learn. Understand where your mix breathes [coin] and build headroom that lets each transient bloom. A room tuned for [coin] and a little restraint can turn raw stems into a record that lasts. Learn the curve, shape the space, and put your sound to work." Each word is a span starting at rgb(52,53,58); each [coin] is an inline-block slot 1.2em × 1em (vertical-align -0.16em) holding a live 3D coin.
- Stats: a 3-column grid (minmax(250px,330px) | 1fr | minmax(250px,330px), max-width 1180px, column gap clamp(28px,3.4vw,56px)). Left: "Shape every decibel." (13px, #A9ABB4); "−14.0" in Instrument Serif clamp(64px, 6vw, 92px) with a top-aligned "LUFS" (Inter 12px/500, #8A8C95); "Integrated loudness, streaming master" (12px, #5E6069); four hairline rows (rgba(255,255,255,.12), 12.5px): Short-term max −11.2 LUFS, Loudness range 6.8 LU, Crest factor 11.8 dB, Analog headroom +6.0 dB. The empty centre column (clamp(260px, 38vh, 360px) tall) holds the star coin. Right: three metrics 30px apart: caption row (12px #A9ABB4, note 11px #5E6069), serif number clamp(36px, 3.2vw, 48px) with a sans unit, and a 6px LED meter of 4px cells with 2px gaps (repeating-linear-gradient over a #1B1C21 track). True peak ceiling / Streaming safe / −1.0 dBTP / gold #F3DF74 to 78%; Transient lift / Per bus / +3.2 dB / #D8DAE1 to 54%; Master sample rate / 32-bit float / 96 kHz / #5D5F69 to 100%. Use real minus signs and correct unit casing.
- Newsletter, bottom-centred: "Acoustic notes, in your inbox." (Instrument Serif clamp(38px, 3.6vw, 54px)), "One short letter a month on loudness, headroom and the rooms we master in." (13px, #8A8C95), and a 440×52px pill form (#0C0D10, inset hairline) with an input "you@studio.fm" and a gold "Subscribe" button.

ASSETS
None. The studio environment, softbox gradient, gel gradient and thin-film thickness map are canvases drawn at load (see notes below).

HOW IT RENDERS
- Renderer: antialias, transparent, pixel ratio min(devicePixelRatio, 2), ACES Filmic at exposure 1.0. A 30° camera at z = (vh/2)/tan(15°) makes 1 world unit = 1 CSS pixel at z = 0, so a coin at screen (x, y) sits at (x − vw/2, vh/2 − y, z), scaled by its radius in pixels.
- Coin geometry is built by hand (not ExtrudeGeometry) so the mirror shading stays smooth. Unit radius 1, thickness 0.30. Outer rim: 384 points on a circle. Each cut-out is a 2D signed distance field: a 45°-rotated rounded box (half-size 0.40, corner 0.06); a rounded hexagon (inradius 0.44, corner 0.07); a four-point star built from four arcs (tip 0.615, arc centres at (±0.635, ±0.635), rounding 0.032); and four rounded squares (half-size 0.168, corner 0.05) centred at (±0.272, ±0.272). Trace each outline by radial bisection (2048 rays), resample to 420 points (200 per grid square) by arc length + 0.42 × turning angle so corners stay dense, snap to the zero set, and take normals from the SDF gradient.
- Sweep a round-over profile (quarter circle of 12 steps, straight wall, quarter circle; bevel b = 0.062 on the rim, 0.046 in holes) along every outline: offset −b + b·cosθ along the solid-to-void normal n, z = ±(0.15 − b) + b·sinθ, normal (n·cosθ, sinθ). Flat caps at z = ±0.15 (normal 0,0,±1) are triangulated with THREE.ShapeUtils.triangulateShape. Caps are group 0, walls group 1 (UV u along the outline, v across the profile).
- Materials (one pair per coin): faces use MeshPhysicalMaterial (color #f2f4f8, metalness 1, roughness 0.075, clearcoat 1, clearcoatRoughness 0.04, iridescence 0.32, IOR 1.45, thickness 120 to 260 nm). Walls use metalness 1, roughness 0.06, clearcoat 1 at 0.03, iridescence 0.9, IOR 1.6, thickness 120 to 760 nm read from the thickness map, envMapIntensity 1.15. The walls' max thickness animates as 700 + 80·sin(0.8t + 1.7i) + 110·hover, so the oil-slick bands drift.
- Environment: PMREMGenerator.fromScene (size 512) of a light-free scene: a back-side sphere with a vertex gradient (0.005,0.007,0.010) → (0.022,0.040,0.056) upward, plus emissive planes facing the origin (MeshBasicMaterial colour × intensity as HDR); direction, size, intensity:
  key softbox (−0.42,0.22,0.88) 18×11 ×2.3, softbox gradient, distance 10;
  gel wall (0.52,−0.38,0.76) 15×8 ×2.0, cobalt→violet→pink gradient, distance 9.5;
  top strip (0,1,0.12) 22×1.1 ×7; left strip (−1,0.06,−0.12) 1.2×16 ×6; right strip (1,−0.04,0.22) 1.3×16 ×5;
  floor strip (0.15,−1,0.35) 9×1 ×2.6; back softbox (−0.35,0.24,−1) 8×4 ×1.3;
  pink #ff3d9a (0.95,0.38,−0.25) 3.2² ×1.6; gold #F3DF74 (−0.92,−0.42,0.1) 2.4×1.1 ×1.4; cyan #41d4ff (0.42,0.7,−0.45) 4×1.4 ×2.
  Key and gel meet right behind the lens, so face-on coins split white/blue and every turn sweeps across them.
- Inline coins: measure each slot relative to its section once (after fonts, on resize); screen y = local y + the section's translateY. Radius 0.49 × slot height; they fade with smoothstep(64, 150, y), matching the mask.

INTERACTION
- Wheel adds clamp(deltaY, ±140) × 0.00056 to a target progress p in [0, 1]. Touch drag adds 0.0013 per pixel. Arrow/Page keys step by 0.12; Home/End jump. The live p eases toward the target with 1 − e^(−7·dt).
- Hover (hero coins, and the stats coin once it lands): influence = smoothstep(1.22R, 0.62R, cursor distance). The coin turns its face toward the cursor (x tilt = clamp(dy/R)·0.5, y tilt = clamp(dx/R)·0.55, springs k 130, damping ratio 0.56). It grows 5%, moves 34px toward the camera, and gets a 3.2 rad/s wobble kick on entry (spring k 38, damping ratio 0.3) that settles back. The cursor becomes a pointer.
- Clicking a coin adds a full ±2π flip (spring k 60, damping ratio 0.78).
- Nav: Overview → p 0, Curves → 0.43, Studio → 0.8 (also "Enter Studio"); the active pill follows p (<0.2, <0.63). Subscribing shows "Subscribed".

MOTION
All section positions are monotone cubic (Fritsch–Carlson) tracks of p, in vh units:
- Hero copy lifts 0→−0.3 over p 0.03–0.17 and fades over p 0.05–0.15. The coin row rises 0→−1.0 over 0.03–0.26 with per-coin parallax 1.22/1.08/1.08/1.25. As it rises, the row tips back in formation (X +0.9 to +1.3 rad), spreads 5% outward and shrinks 10%.
- The idle motion is a slow Y spin (0.42, −0.22, 0.24, −0.44 rad/s), an X sway of 0.07 rad, and a 5px bob, plus 1.6 rad of extra spin over the full scroll.
- Dive: the hexagon and star lift out of the row (aside: 7vw outward, 7vh up, half size, tipping back and turning face-on) over p up to 0.15. Over 0.13–0.29 they drop into their slots with exponential size interpolation, one extra full turn, a 30px side arc and 70px of z lift. The hexagon goes to the first slot and the star to the second, so their paths never cross.
- Manifesto rises from 0.78vh at p 0.03 to 0 at 0.30, drifts −0.025 until 0.56, and exits to −1.05 by 0.755. Words light up over p 0.29–0.55: lit = smoothstep(i/N − 0.035, i/N + 0.045, r), from rgb(52,53,58) to white. Inline coins spin at 2.6 and −2.3 rad/s with a −0.2 rad X tilt.
- Over p 0.57–0.78 the star leaves its slot and blooms into the stats centre (radius min(0.4 × column width, half its height, 176px)) with one counter-turn, a 64px arc, 120px z lift and a 0.55 rad tip. Stats rise from 1.05vh (p 0.55) to 0 (p 0.77). The meters fill over 0.66–0.84 in whole cells. From 0.82 to 1.0 the stats lift so their top sits at 112px (and always clear the newsletter), and the star shrinks 12%. The newsletter rises from 0.6vh and fades in over 0.80–0.90. In the stats, the star swings ry = −1.02 + p + 0.8·sin(0.8t − 2.55), with rx = −0.14.

RECORDING MODE
?capture=1 adds body classes capture-mode and is-capture (shows a 40px black-and-white arrow cursor) and disables CSS transitions. window.__ready() is true after fonts load and the coins are built. window.__seek(t), for t in 0..7.4 s, sets p = track(0:0, 1.7:0, 2.95:0.30, 4.55:0.56, 5.75:0.84, 7.05:1, 7.4:1). The cursor path, as viewport fractions, is (0.80,0.80) at 0 s → (0.385,0.405) on the hexagon at 1.0 s → (0.285,0.275) at 1.6 s → (0.74,0.73) at 2.4 s → hold until 5.35 s → (0.565,0.36) on the stats coin at 6.15 s. Hover springs are replayed from t = 0 in fixed 1/60 s steps, so every frame is deterministic.

QUALITY BAR
- 60 fps at DPR 2 on a laptop. One renderer, four coin meshes; no per-frame layout reads.
- Coins must read as heavy machined chrome: smooth bevels with no faceting, mirror faces showing broad softbox gradients and the blue gel, oil-slick colour only on rims and cut-out walls, and pure black through the holes.
- Nothing clips: text dissolves under the nav, coins never cross the headline, the inline coins sit inside the line.
- No extra chrome: no badges, glows, borders or labels beyond the copy above.
```

### Asset prompts

The page loads no image files. These textures are drawn on canvases when the page loads:

#### softbox (512×512, canvas)
Key and back softbox texture: a #4a4d55 fill, then a radial gradient (white → #eceef3 at 35% → #9a9ea8 at 70% → #55585f) in a rect inset 4%, plus a vertical bright band (55% white) at 60% of the width. Gives flat chrome faces a real falloff instead of a flat white.

#### gel (512×64, canvas)
Horizontal gradient #1336ff → #3a2cff (45%) → #8f2bff (75%) → #ff3fb4 (100%), used on the gel wall behind the camera.

#### thin-film thickness map (512×16, canvas, repeat-wrapped)
Greyscale value 0.5 + 0.28·sin(2π·2u + 1.3 + 2.2v) + 0.16·sin(2π·5u + 0.4) + 0.06·sin(2π·11u + 4v), clamped to 0..1. It is periodic along the outline, so the rainbow bands on each rim join with no seam.
