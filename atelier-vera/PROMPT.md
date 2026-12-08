## 03 · Atelier Vera Gallery
> A white point-cloud sculpture stands on a plinth in a dark museum hall: sweep the cursor through it and the grains stretch out like taffy and fall back, scroll or press a pill and the Monolith flows into an Amphora.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that stands a lit particle sculpture of 393,216 points on a plinth inside a photographed museum hall; the cursor drags ribbons out of it and scrolling morphs it from MONOLITH into AMPHORA. Use plain WebGL2 (point sprites plus full-screen passes, no libraries), Inter and JetBrains Mono from Google Fonts, and one background image, assets/gallery.jpg.

LOOK
- Body #080A0C, text #F2F4F7, Inter. A fixed full-screen div shows gallery.jpg with background "center 52% / cover", transform scale(1.18) and filter brightness(0.90) contrast(1.08). Over it sits a fixed full-screen transparent WebGL canvas (premultiplied alpha), z-index 4.
- Top bar (top 24px, left and right 34px, space-between), JetBrains Mono 10.5px, letter-spacing 0.18em, uppercase, rgba(255,255,255,0.54). Left: "ATELIER VERA · ARCHIVE HALL", with "ATELIER VERA" in weight 500 at 0.92 alpha. Right: "01 / 02 · SCROLL TO MORPH" (becomes "02 / 02 · SCROLL TO MORPH").
- Callout at left 61.5%, top 34.5%, 14px gap: a 72×1 px leader line, gradient rgba(255,255,255,0.22) → 0.78, with a 6 px ring at its left end (1px rgba(255,255,255,0.92) border, #0B0D10 fill). Title in JetBrains Mono 20px, weight 500, letter-spacing 0.22em, white, padding 2px 5px: "MONOLITH" or "AMPHORA", with a solid white block over it that wipes in from the left and back out when the name changes. Subtitle 9.5px, 0.16em, rgba(255,255,255,0.50), 5px below: "SERIES I · ARCHITECTURAL STUDY" or "SERIES II · CLASSICAL VESSEL".
- Two pills centred 24px from the bottom, 10px apart: "01 Monolith" and "02 Amphora". JetBrains Mono 10px, 0.16em, uppercase, padding 7px 14px, fully rounded, background rgba(14,17,22,0.75), 1px rgba(255,255,255,0.16) border, text rgba(255,255,255,0.70), backdrop blur 10px. Active or hover: rgba(255,255,255,0.18) fill, 0.55 border, white text.
- The sculpture reads as fine white stone made of grains, warm-keyed from the upper front-left and rim-lit cool from the back-right, grounded on the plinth by a light pool, a contact shadow and a faint floor reflection, with dust motes falling through the spotlight cone.

ASSETS
- assets/gallery.jpg, 2560×1440 JPEG: the empty archive hall in one-point perspective with a black plinth under a ceiling spotlight (asset prompt below). Measured on it: plinth top centre at image (1279, 977) and 402.7 image px per sculpture unit. Re-measure both if you regenerate the image.

HOW IT RENDERS
- Sculpture space is in units, y up, standing on y = −0.70. Plinth top back and front edges at −0.70 ± 13/402.7, plinth bottom at −0.70 − 76/402.7, half width 192/402.7, lamp at −0.70 + 683/402.7.
- Fit to the photo: s0 = max(W/2560, H/1440), offX = (W − 2560·s0)/2, offY = (H − 1440·s0)·0.52. Push the plinth point away from the screen centre by the same 1.18 as the CSS scale: ax = W/2 + (1279·s0 + offX − W/2)·1.18, ay likewise with 977; k = 402.7·s0·1.18 CSS px per unit; origin = (ax, ay − 0.70·k). Projection: persp = 2.85/(2.85 − z), screen = origin + xy·persp·k.
- Geometry is built once in JS with a seeded mulberry32(918273): 393,216 surface samples (64 bands × 6144), each with position, normal and baked ambient occlusion, shared between parts by surface area. Samples follow an R2 low-discrepancy sequence (1/1.32471795…) with jitter 0.75/√(n/m), split into m near-square chunks on long parts so the lattice never shows as stripes.
  MONOLITH: four cylinders, radius 0.088, from y −0.70 to 0.575 with domed caps 0.05 high, at x −0.405, −0.135, 0.135, 0.405 and z −0.045, 0.035, 0.035, −0.045; a capsule beam, radius 0.094, from (−0.53, −0.285, 0.15) to (0.53, 0.245, 0.15) across their front, with round ends. Pillar AO = 0.80 + 0.20·smoothstep(−0.70, −0.44, y), ×0.86 on sides facing a neighbour, ×(0.34 + 0.66·shadow), where shadow is the beam's cast shadow baked along the key light (smoothstep(0.8r, 1.7r) of the light ray's distance to the beam axis).
  AMPHORA: a surface of revolution, Catmull-Rom through these (y, radius) points with 48 steps per span: (−0.70, .150) (−.688, .157) (−.672, .150) (−.655, .112) (−.630, .090) (−.590, .098) (−.520, .150) (−.420, .226) (−.290, .300) (−.140, .355) (0, .386) (.100, .392) (.190, .374) (.262, .334) (.322, .262) (.362, .195) (.388, .150) (.422, .128) (.480, .120) (.540, .124) (.575, .140) (.596, .158), plus turned beads of +0.007·exp(−((y − 0.268)/0.010)²) and +0.005·exp(−((y + 0.600)/0.008)²). A rolled-rim torus at y 0.598, R 0.150, tube 0.024. Two loop handles: tubes of radius 0.029 swept along a cubic Bézier in the (radial, y) plane through (0.282, 0.212), (0.485, 0.300), (0.425, 0.590), (0.128, 0.505), at azimuths −0.42 and π − 0.42 rad. Body AO = 0.66 + 0.34·smoothstep(−0.70, −0.44, y), darkened 18% in a band around y 0.36 under the handles; handle AO = 0.92 − 0.30·(how much the normal faces the axis).
  Pairing: sort each shape into 64 equal-count height bands and each band left to right; the k-th monolith particle flies to the k-th amphora particle, so the morph moves as sheets and ribbons, not a random spray. Each particle gets a random vec4 seed. The amphora's brightness is scaled by its area over the monolith's so both read equally bright.
- Particle vertex shader:
  Morph m: delay = 0.24·clamp((0.62 − y0)/1.32) + 0.05·seed.z (the top leaves first); s = clamp((m − delay)/0.71); e = s³(s(6s − 15) + 10); burst = sin(πs). Position = mix(A, B, e). While burst > 0: flow = smoothstep(burst); twist around y by flow·(0.70 + 0.40y) rad; three steps of curl-noise advection q += curl(1.45q + (0, −0.32t, 2.3))·0.017·flow; lift y by 0.07·flow². Curl comes from three offset samples of a 3D simplex-noise gradient.
  Loose grains: 1% of particles (seed.z > 0.990) on the camera side drift off along their normal by up to 0.06 and rise 0.045 on a slow loop, fading in and out with sin(π·phase), so the form still reads as particles at rest.
  Drag: 16 trail samples (x, y, strength) of the cursor over the last 0.80 s. Per particle w = exp(−46d²)·strength and wb = exp(−15d²)·strength; D = Σw·(cursor − sample)/max(1, Σw), Db the same with wb. disp = D·(1 − 0.80·seed.x^1.6), so some grains lag into a fringe. When |disp| > 0.003: amp = smoothstep(0, 0.45, |disp|); add curl noise at scale 2.1 (×0.030·amp) and 3.4 (×0.010·amp), push toward the camera by 0.20·|disp|·(0.55 + 0.45·seed.y), jitter ±0.005·amp. Then add Db·0.075 as a broad soft follow.
  View: idle yaw of sin(0.55t)·0.20 rad around y.
  Light: key direction (−0.6198, 0.5499, 0.5599), colour #FFF9F1, wrap diffuse (n·L + 0.22)/1.22, Blinn-Phong specular power 26 at 0.55. Rim direction (0.8003, 0.2801, −0.5302), colour #CCE0FF, fresnel (1 − n·v)^2.6 × clamp(n·Lr + 0.30, 0, 1.3) × 0.62. Ambient (0.34, 0.38, 0.46) × 0.10. Spot falloff mix(0.60, 1.0, smoothstep(−0.70, 0.50, y)). Grain brightness 0.58 + 0.42·seed.w, plus 0.85 on about 2.8% sparkle grains. Multiply by smoothstep(−0.06, 0.14, n·v)·max(n·v, 0.09) to even out the denser limb. Shade both shapes with their own normals and cross-fade the colours by e; never blend the normals, which gives dark specks mid-morph. Free and dragged grains blend toward cool white (0.93, 0.95, 1.0).
  Size: (1.22 + 0.30·seed.y)·persp^1.6 CSS px, +25% when free, at least 2.4 device px. Colour and coverage are divided by size² (× DPR²) so the total light does not depend on point size. Global gain 6.2·262144/393216.
- Passes every frame:
  1. Full-res accumulation target, RGBA16F when EXT_color_buffer_float exists (else RGBA8 with values ×0.25), with a 24-bit depth buffer. Depth pre-pass: points at 1.9× size, colour writes off, depth LESS, pushed back by 0.011, skipping free grains and back-facing points. Colour pass: additive (ONE, ONE), depth LEQUAL, depth writes off, round sprites weighted exp(−2.6r²). Only the front surface accumulates.
  2. Motes: 72 dust motes and 8 drops falling in a cone from just under the lamp to the plinth, radius 0.075 at the top to 0.56 at the bottom. Motes fall 0.035–0.095 units/s with a small sideways sway and a twinkle, 1.5–3 px; drops fall 1.1–1.6 units/s as 13 px vertical streaks. Colour (0.86, 0.92, 1.0), additive, no coverage.
  3. Bloom: 4-tap downsample to 1/2 res, separable 9-tap gaussian (0.2270270, 0.1945946, 0.1216216, 0.0540541, 0.0162162); downsample to 1/8 res and blur again with 1.5-texel steps.
  4. Composite into the canvas: hdr = full·0.74 + unblurred half-res·0.52 + blur½·0.20 + blur⅛·0.17, plus a floor reflection (both blurs mirrored about the plinth bottom, ×0.20, fading with distance below it); tone map 1 − exp(−1.28·hdr). Add a light pool on the plinth top (0.015 + 0.10·exp(−(x/0.26)²)), a thin sheen on its front edge, a soft spill down its face and a 0.05 floor glow, all cool white. A contact shadow (three taps of the half-res blur just above the base, up to 0.62 alpha) darkens the plinth top. Output alpha = max(brightest channel, shadow, solid), where solid = 0.97·smoothstep(0.60, 1.15, half-res coverage): the stone surface is opaque over the photo while glow adds like light.

INTERACTION
- Pointer move: store cursor positions in sculpture units with a smoothed speed (0.55 old + 0.45 new). Each frame sample the trail at 16 ages from 0 to 0.80 s; strength = min(1, speed/0.6)·(1 − smoothstep(0.34, 0.80, age)); speed decays by exp(−14Δt) once the cursor stops. A slow cursor barely marks the stone; a fast sweep tears off a ribbon that follows the cursor and sinks back into the surface as the trail fades.
- Wheel: accumulate deltaY; past +100 the target becomes AMPHORA, past −100 MONOLITH.
- Pills: click to set the target shape.

MOTION
- The morph value runs linearly toward the target at 1/1.38 per second and is shaped with smoothstep before it reaches the shader, so each change takes about 1.4 s.
- Label: the white block's scaleX = sin(π·clamp((m − 0.16)/0.32)); the title, subtitle, counter and active pill swap at m = 0.34, while the block covers the text.
- Idle: the yaw sway, loose grains and falling motes keep it alive.

RECORDING MODE (?capture=1)
- Hide the pills and show a fake cursor: a 40 px SVG arrow, fill #0B0C0E, 2.6 px white stroke, soft drop shadow. It follows a Hermite path (Catmull-Rom tangents) in sculpture units: 0.00 s (0.824, −0.971), 0.50 (0.436, −0.077), 0.80 (0.252, 0.165), 1.15 (−0.107, 0.356), 1.45 (0.024, 0.165), 1.72 (0.412, −0.138), 2.05 (0.752, −0.638), 2.50 (0.911, −0.956), 4.60 (0.951, −1.000). Each trail sample's strength is smoothstep(0.38, 0.58, τ)·(1 − smoothstep(1.78, 2.02, τ)) at its own time τ, times the age fade. Morph = smoothstep(2.30, 3.68, t). Beats: glide in, drag a ribbon up and back through the monolith, pull out and let it re-form, morph, amphora at rest.
- window.__ready() is true once gallery.jpg has loaded; window.__seek(t) draws the frame for t, using t as the noise time too. Record a 1440×900 viewport at DPR 2: 258 frames (4.3 s at 60 fps).

QUALITY BAR
- 60 fps at DPR 2 with all 393,216 points and every pass; geometry is built once at load.
- The sculpture looks solid and lit: no see-through back faces, no dark specks mid-morph, no stripes in the sampling.
- It sits in the photo: on the plinth, under the light cone, with its shadow and reflection, at the right size on any aspect ratio.
- The drag ribbon stretches and recovers; the morph flows top-down as coherent sheets.
- The HUD stays small and quiet: no glows, no extra panels or badges.
```

### Asset prompts

#### gallery.jpg (2560×1440, JPEG)
The hall photograph behind the canvas (cover, centred at 52%, scaled 1.18, slightly darkened); the plinth must sit in the centre under the spotlight cone. The prompt was written to re-render a rough draft of the same scene; without a draft, use it as a plain text-to-image prompt in any image model.

```text
Recreate the attached photo as a sharper, higher-resolution version of the SAME scene, same composition, same camera, same framing: a dark brutalist museum archive hall seen in one-point perspective straight down the centre aisle. Two rows of tall fluted dark concrete columns recede symmetrically left and right, each with a small warm amber uplight slot at its base (#C8893A glow). A coffered black ceiling grid in the top centre with one rectangular overhead spotlight fixture that throws a soft cool volumetric light cone (#B8C6D6) down onto a single low matte black stone plinth in the exact centre of the frame. Polished dark concrete floor with soft reflections of the columns and amber lights. Dark ferns in planters at the far left and right edges. Back wall is plain dark concrete. Palette: near-black #08090C to slate #2A3038, cool grey light, small warm amber accents only at column bases. Photoreal architectural photography, crisp fine detail on column flutes and concrete texture, low noise, no people, no sculpture on the plinth, no text, no labels, no logos. It is shown full-screen as the website background behind a glowing white particle sculpture that stands on the plinth.
```
