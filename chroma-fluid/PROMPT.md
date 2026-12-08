## 02 · Vespera
> A silver morning lake that you pour dye into: wherever the dye spreads through the still water, the same view turns into its vivid evening, and a small clock runs from morning to night as the page fills.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for "Vespera", a lake house, where the cursor pours dye into still water and the dye reveals an evening photograph under a morning one. It runs a real-time 2D Navier-Stokes fluid in plain WebGL2 and loads two pixel-registered photographs from assets/: lake-day.webp and lake-dusk.webp (both 3200×2000). Fonts from Google Fonts: Instrument Serif (regular and italic) and Geist 400/500.

LOOK
- Full-viewport WebGL canvas showing the morning photograph, cover-fitted with 3% overscan (so the refraction never shows an edge), plus a soft vignette: colour × (1 - 0.18·smoothstep(0.35, 0.95, length((uv - 0.5)·(aspect/1.6, 1)))). Page background #0E1114. No borders, boxes, pills or glows.
- Top left, 34px from the top and 44px from the left: "Vespera" in Instrument Serif 30px, line-height 1, letter-spacing -0.01em.
- Top right, 44px inset: a row of four text buttons, gap 30px, Geist 500 13px, opacity 0.78: "Rooms", "Shore", "Evenings" (active), "Stay". Hover and the active item go to opacity 1 and draw a 1px currentColor underline 5px below that scales in from the left (0.45s, cubic-bezier(.2,.8,.2,1)).
- Bottom left, 44px from the left and 50px from the bottom, max-width 560px, colour #F6F3F7: the heading "Stay until / the water turns." (line break after "until", "turns." in italic) in Instrument Serif 74px, line-height 0.98, letter-spacing -0.018em, text-shadow 0 1px 24px rgba(10,12,20,0.22). Below it, 18px gap, max-width 330px, Geist 14px/1.5 at 78% opacity: "Nine rooms and one jetty on the Vesper shore. Silver mornings, and evenings that arrive slowly."
- Bottom right, 44px inset, 52px from the bottom, right-aligned, #F6F3F7 with a soft shadow: a clock in Instrument Serif 34px with tabular numerals (starts at "06:40"), and under it "Pour to bring the evening" in Geist 12px at 80% opacity.
- The cursor is a 22px ring (1.5px white border, soft drop shadow) with a 4px white centre dot. The system cursor is hidden over the canvas.
- Adaptive type: "Vespera" and each nav word sit on the sky, which is pale in the morning and violet in the evening. Each of them reads the dye coverage under its own box and blends its colour from rgb(22,27,32) (morning) to rgb(244,242,245) (evening), eased with k²(3-2k).

ASSETS
- assets/lake-day.webp, 3200×2000: the morning, overcast and silver, a still mountain lake with a timber boathouse and a mirror reflection.
- assets/lake-dusk.webp, 3200×2000: the same frame, pixel-registered, at dusk: afterglow sky, purple ridges, near-black forest, lit boathouse window and door.
Both are uploaded with mipmaps (LINEAR_MIPMAP_LINEAR) and MIRRORED_REPEAT. See the asset prompts below. The two images must line up exactly, or the reveal shows ghosting.

HOW IT RENDERS
- Grids follow the window aspect: velocity, pressure, divergence and curl are 200 px tall (RG16F/R16F). Dye and birth coordinates are 1000 px tall (width = 1000 × aspect, at most 2400), RGBA16F, linear filtering. Rebuild them when the aspect changes by more than 2% (debounced 160ms).
- Dye texture: r = density, g = fuel (how much more the dye may still spread). Birth texture: rg = the screen uv where this water was when dye arrived, a = weight. It is advected with the flow and never fades, so noise sampled through it moves and stretches with the water.
- Splats are small quads around the point (half size sqrt(6.5·R)/aspect × sqrt(6.5·R)) blended into the current texture: velocity additive, vel·exp(-r²/R); dye additive, (w·amount, w·fuel); birth with ONE / ONE_MINUS_SRC_ALPHA, (uv·w, 0, w) with w = clamp(1.2·exp(-r²/R), 0, 0.9). Distances use r.x × aspect.
- Step at a fixed dt = 1/60: curl → vorticity confinement (strength 24, velocity clamped to ±6) → divergence (reflective walls) → pressure warm start ×0.8 → 22 Jacobi iterations → subtract gradient → advect velocity (dissipation 0.9/s) → advect birth (no dissipation) → advect dye.
- Dye advection is MacCormack-style, clamped to the min/max of the 4 bilinear texels around the back-traced point, then mixed 25% toward plain semi-Lagrangian. Then the bloom, which makes dye spread through still water: m = the maximum of 8 neighbours (2.6 texels on the axes, 1.84 on the diagonals). Noise nz = 4-octave value-noise fbm of the birth uv × (aspect, 1) × 9. Growth g = clamp(34 · m.g · smoothstep(0.30, 0.72, nz) · dt, 0, 0.6). Then density = mix(d, max(d, 0.982·m.r), g) and fuel = mix(f, max(f, 0.965·m.g), g). Fuel decays by exp(-0.6·dt). This grows the front in feathery lobes for a second or two after each pour, then stops. A clearing term subtracts clear·dt·(0.6 + 0.8·nz) from the density (clear = 0 normally, 0.32 while the page resets). Caps: density 1.4, fuel 1.2.
- Composite pass at device resolution (DPR capped at 2):
  ds = 9-tap smoothed density (taps 3.2 texels apart). grad = central difference of density at 9 texels.
  Pour rings: up to 10 rings (x, y, start time, amplitude). For each, age = time - start (alive 0–3.2s). Then front = 0.05 + 0.30·age - 0.03·age², width = 0.010 + 0.018·age, x = (r - front)/width, and h += amp·exp(-1.6·age)·exp(-x²)·sin(2.4x)·smoothstep(0, 0.08, age). The ring slope rg comes from finite differences (e = 0.0016). Ring offset ro = rg·0.00005, clamped to length 0.0018. The sample offset is ro·0.3 + grad·0.0009·(1 - smoothstep(0.35, 0.7, ds)), so the dye bends the light only at its moving front.
  Feathered front: noise nz = fbm(birth × 14), nzf = fbm(birth × 46 + 3). band = smoothstep(0.02, 0.30, ds)·(1 - smoothstep(0.40, 0.62, ds)). f = ds + (nz-0.5)·0.42·band + (nzf-0.5)·0.30·band. mask = smoothstep(0.28, 0.48, f), then smoothed once more with m²(3-2m). wash = smoothstep(0.02, 0.30, f)·(1 - mask).
  Colour: day and dusk are sampled at the offset uv. Ahead of the front, a rose pigment keeps the morning's luminance: tint = lum·(1.22, 0.74, 1.12) + (0.05, 0, 0.06), and col = mix(day, tint, 0.42·wash). Inside, the evening is pow(dusk, 0.88), and col = mix(col, evening, mask). The rim, 4·mask·(1-mask), darkens by 7%. Glint: the normal (-ro·160, 1), Blinn-Phong with the light at (-0.3, 0.45, 1), exponent 60, minus the flat-surface value, × 0.35, so only ring crests glint.
- Coverage: every frame in recording mode (every 4th frame live), draw smoothstep(0.28, 0.55, density) into a 48×30 RGBA8 target and read it back with readPixels. The average per text box drives the adaptive type (gain 1.6, clamped). The full average drives the clock: minutes = 400 + 810·min(1, coverage/0.72), rounded to 5 minutes, so it runs from 06:40 to 20:10.

INTERACTION
- Moving the pointer pours a thin stream: sub-dabs every 0.012 screen heights (1–6 per frame), each with a velocity push of 0.22 × cursor velocity at radius 3R, a small random cross-stream shear, and dye with amount 0.7·flow and fuel 0.75 at radius R·(0.8–1.2), with R = 0.0011·flow. Flow is 0.8 on hover and 1.25 while pressed.
- Pressing pours a drop: a dense core (radius 0.0024·size, amount 1.7, fuel 1) plus 7 radial jets at random angles 0.035·sqrt(size) out from the centre (velocity 0.55–0.95·size outward, radius 0.0006·size; dye 1.3 at radius 0.00045·size). The jets roll into mushroom plumes. Each drop also starts a ring. Holding pours another drop (size 0.7) every 0.45s. The cursor ring scales to 0.68 while pressed.
- The nav words pour a drop (size 1.1) at a set spot each: Rooms (0.30, 0.66), Shore (0.50, 0.52), Evenings (0.78, 0.22), Stay (0.62, 0.74), in screen fractions from the top left.
- After 4s without input, the water clears (clear = 0.32) back to morning. After 7s, once coverage is under 1%, the scripted choreography plays again. All randomness comes from an integer hash of a frame counter.

MOTION
- Fixed-step simulation: real time is accumulated (frame time capped at 50ms), at most 2 steps per rAF, and every frame is rendered. The adaptive type and clock ease toward their targets at 0.12 and 0.08 per frame.
- Choreography (screen fractions from the top left). Drags are Catmull-Rom paths timed with 0.5 - 0.5·cos(πu). Between keys, the cursor glides with an ease-in-out cubic. The ring presses in, sin(π·(t - pour + 0.12)/0.42), around each pour.
  Pours: -1.05s (0.76, 0.17) size 1.7 · 1.28s (0.60, 0.81) 1.25 · 2.70s (0.36, 0.40) 1.05 · 4.05s (0.12, 0.14) 1.0 · 5.55s (0.80, 0.67) 1.3.
  Drags: -0.85→0.0 (0.76,0.17)→(0.70,0.22) · 0.10→1.15 (0.70,0.22)→(0.64,0.40)→(0.57,0.62)→(0.60,0.80) · 1.50→2.55 (0.56,0.80)→(0.44,0.72)→(0.38,0.56)→(0.36,0.42) · 2.90→3.90 (0.33,0.35)→(0.26,0.24)→(0.18,0.17)→(0.12,0.14) · 4.45→5.35 (0.86,0.28)→(0.89,0.44)→(0.85,0.56)→(0.80,0.66).
  The story: a sky bloom, a stream down into the water, an orange reflection, the boathouse lights up, the left sky turns, then a last drop on the right water.

RECORDING MODE
- With ?capture=1, add "is-capture" to body and use the ring as the scripted cursor (id "capCursor"). window.__ready() returns true once the fonts and both photographs are loaded. window.__seek(t) rounds to frame f = round(t·60). If f is earlier than the current frame, it clears everything and re-simulates 72 pre-roll frames (from t = -1.2s) up to frame 0. It then steps forward frame by frame to f, renders with ring time t, reads the coverage, snaps the type and clock, and places the cursor at cursorAt(t). Clip length 6.47s. Frame 0 already shows a sky bloom.

QUALITY BAR
- 60 fps at DPR 2 on a laptop. Both photographs stay sharp at 2880×1800.
- The reveal must look like dye spreading through water: soft feathered lobes, a faint rose wash ahead of the front, never a hard cut-out and never a dark stain.
- The two photographs must stay registered: no ghosting, no wobbling planks or marbled lines inside the dyed area. Rings glint softly and barely bend the image.
- The type stays readable over both worlds. No pills, tags, badges, neon or CSS blend modes.
```

### Asset prompts

#### lake-day.webp (3200×2000, WebP)
The morning photograph, shown full-bleed as the page's resting state.

```text
Photograph, 16:10 landscape, eye-level from a low wooden shore, across a perfectly still mountain lake on a calm overcast morning.
Composition: the far shoreline sits at 40% of the image height; above it a dark band of spruce forest and two soft grey mountain ridges, then a pale even sky filling the top 30%. Left of centre (x≈30–42%) a small dark-timber boathouse on stilts with a pitched roof and a short wooden jetty reaching toward the camera. The lower 60% is glassy mirror water reflecting the forest, mountains and boathouse almost perfectly, with only the faintest ripple lines; the lower left corner of the water is the darkest area (deep reflection of the forest).
Lighting: diffuse overcast daylight, soft, low contrast, no sun, cool and quiet.
Palette: silver sky #DCE2E6, slate water #6F8592, spruce #1F2E2C, mist grey #A9B6BC, timber #3A2F28.
Camera: 35mm full-frame, f/8, horizon perfectly level, sharp edge to edge, natural film-like grain, editorial landscape photography.
No people, no boats, no birds, no text, no labels, no logos, no watermark. Shown full-bleed as a website background.
```

#### lake-dusk.webp (3200×2000, WebP)
The evening version of the same frame, revealed wherever the dye spreads. Make it with an image model that accepts a reference image, passing lake-day as the reference, then check that the two line up.

```text
The exact same photograph as the attached reference, pixel-registered: identical camera, framing, horizon, shoreline, every spruce silhouette, both mountain ridges, the boathouse, the jetty and their reflections in exactly the same positions and sizes. Change only the time of day: vivid dusk, twenty minutes after sunset.
Sky: a deep afterglow gradient from violet #3B2A6E at the top through magenta-rose #C2457A to a hot amber-orange band #F29A4A just above the ridges, with a few thin lit cloud streaks. Mountains become layered dusky purple silhouettes #4A3460. The spruce forest is near-black #121018 with a faint rim of warm light. The boathouse window and the open door glow warm tungsten #FFB867, with a soft warm reflection. The still mirror water reflects the vivid sky and silhouettes, saturated but natural, darkening to deep indigo #1C1838 in the lower corners.
Same 35mm f/8 photographic look, natural grain, sharp edge to edge. No people, no boats, no birds, no stars, no text, no labels, no logos, no watermark.
```
