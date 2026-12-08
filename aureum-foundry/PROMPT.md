## 10 · Vell Calibre
> A hand-wound watch movement assembles itself as you scroll: wheels drop in, bridges land, blued screws turn home, rubies set, the balance goes in, and then it starts to tick.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that scroll-assembles a mechanical watch movement in real 3D, using three.js 0.170.0 from a CDN as an ES module (https://unpkg.com/three@0.170.0/build/three.module.js). It loads no image files: every surface finish is drawn into canvas textures at load time.

LOOK
- Full-viewport fixed stage, no page scroll. Body background: radial-gradient(ellipse 62% 70% at 61% 50%, #1B212A 0%, #12161C 46%, #0B0D11 100%). The WebGL canvas is transparent on top of it.
- Fonts (Google Fonts): Instrument Serif (regular + italic), Geist 400/500, Geist Mono 400/500. Text colour #E6E9EE / #EEF1F5, secondary #8C95A1, gold accent #C9A86A / #D2B47A.
- Top bar, 84px tall, 56px side padding, 3-column grid: left wordmark "Vell" (Instrument Serif 30px); centre nav "Calibres", "Atelier", "Journal" (Geist 13px, #9AA2AD, 34px gap); right "Reserve a piece" followed by an 18×1px gold line.
- Bottom-left block (left 56px, bottom 60px, 460px wide): h1 "Assembled" / "by one hand." in Instrument Serif 76px, line-height 0.96, letter-spacing -0.018em; the second line italic in #D2B47A. Under it (26px gap) one stage line that crossfades: a bold Geist 500 name then the description in 14.5px #8C95A1:
  Main plate — Nickel silver, perlaged by hand, ring over ring.
  Going train — Four gilded wheels carry the barrel's force.
  Bridges — Geneva stripes, held by heat-blued screws.
  Jewels — Rubies set wherever steel would wear.
  Balance — The wheel and its blued hairspring go in last.
  Running — Wound and released. Five beats a second.
  Below it a 1px hairline (rgba(255,255,255,.10)) whose gold fill scales from 0 to 100% with assembly progress.
- Bottom-right block, right-aligned: "Calibre V.07" (Instrument Serif italic 24px), then Geist Mono 11.5px rows: "Hand-wound, 30 mm", "18,000 vph" with a 5px gold dot before it that flashes on every beat, "72 h reserve", "Jewels N" where N counts 0 to 21 as the rubies set.
- "Scroll to assemble" centred at the bottom with a 26px fading vertical line above; it fades out in the first 1/6 of progress.
- No pills, badges, step numbers or boxes.

THE MOVEMENT (units: main plate radius 1)
- Main plate: extruded disc, depth 0.064, bevel 0.008, top face at y=0. Top material: metal 1, colour #BCC1C8, roughness 0.40 with perlage as colour, roughness and bump map (bump 0.6). Bevel/sides: polished rhodium #D4D8DD, roughness 0.12. A steel winding stem (r 0.022) sticks out of the edge at about ten o'clock.
- Positions (x,z): barrel (-0.33,-0.24), centre wheel (0,0), third (0.20,-0.29), fourth (0.47,-0.19), escape (0.59,0.03), pallet lever pivot (0.56,0.235), balance (0.45,0.44), crown wheel (-0.58,0.03).
- Wheels are ExtrudeGeometry from a gear outline: teeth sampled 18 points per tooth, rounded tooth profile, spoke windows cut as holes (4 or 5 spokes). Gilded wheels: #D9B26A, roughness 0.30 with a circular-graining texture centred on each wheel; polished gold sides #E6C27E. Each wheel has a dark steel pinion (10 leaves) and a steel arbor. Sizes: barrel R 0.36 (84 teeth) with a gold drum r 0.29 and lid; centre R 0.30 (80) at y 0.10; third R 0.235 (75) at y 0.048; fourth R 0.20 (70) at y 0.072; escape wheel R 0.14, 20 club teeth, polished steel, at y 0.035.
- Pallet lever: steel, a smooth-union outline with two arms to the escape wheel (each holding a small ruby pallet stone) and a fork towards the balance staff.
- Bridges: outlines built as a smooth union (k 0.06) of discs and tapered capsules and traced by casting 420 rays from a centre point; extruded 0.03 with a 0.009 polished bevel. Barrel bridge and train bridge sit at y 0.13; pallet bridge at 0.065; balance cock at 0.19. Bridge tops: #BFC4CB, roughness 0.36 with Geneva stripes (world-aligned, so stripes run continuously across all bridges, bump 0.12). Each screw lug has a rhodium pillar down to the plate.
- On the barrel bridge: a steel ratchet wheel R 0.25 (64 teeth) and crown wheel R 0.12 (32 teeth) with a sunburst finish.
- Screws: lathe heads with a dark slot, heat-blued #1D3F9C, metalness 0.85, clearcoat 1. Seven bridge screws, a 3-slot ratchet screw, a crown screw and a cock screw.
- Jewels: gold chatons (ring r 0.042, 0.05 on the cock) holding a domed ruby (#9C0C26, roughness 0.05, clearcoat 1, ior 1.76, faint red emissive) with a dark centre hole and two tiny blued screws.
- Balance: gold ring R 0.27, three arms, 14 gold timing screws around the rim, steel staff, roller with a ruby impulse pin; a blued hairspring above it as a TubeGeometry along an 11-turn Archimedean spiral from r 0.04 to 0.17 (tube radius 0.0028, 2400 segments).

HOW IT RENDERS
- WebGLRenderer with antialias, alpha, preserveDrawingBuffer; pixel ratio min(devicePixelRatio, 2); ACES filmic tone mapping, exposure 1.08; sRGB output; PCF soft shadows.
- Environment: a small scene of emissive panels pre-filtered with PMREMGenerator (sigma 0.035): dim ceiling #8A929E ×1.7, a back-left key box ×3.6 and a front fill ×2.0 that both use a radial falloff texture (so flat metal shows a gradient, not a white sheet), a cool right strip ×3.6, a warm left strip ×2.2, a floor bounce #2A2F37.
- Lights: directional key #FFF6EA 2.1 from (-2.2, 4.2, 1.4) with a 2048 shadow map; cool rim light 0.7; a ShadowMaterial ground (opacity 0.5) and a radial ambient-occlusion disc under the plate.
- Canvas textures (1024²): perlage = staggered overlapping rings of concentric strokes (32px pitch); Geneva stripes = 6 bands of fine overlapping arcs with a dark-light-dark band gradient; sunburst = 1400 radial strokes; circular graining = concentric rings. Colour variants are lifted so they darken by at most ~22%.
- Camera: 28° FOV, view offset shifted so the movement sits right of centre. With eased progress u: elevation 64°→46°, azimuth -30°→0°, distance 5.3→4.8; once running, it pushes 0.6 closer and drifts towards the balance over 2.2 s.

INTERACTION
- Wheel, touch drag, arrow keys, PageUp/PageDown, Space, Home/End drive a target progress 0..1 (wheel: deltaY × 0.00045); displayed progress follows with 1 − exp(−6·dt).
- The original detail: a "loupe lamp". A warm point light (#FFE7C4, intensity 0.6, distance 3.2) follows the pointer: the pointer is raycast onto the plane y = 0.28 and the lamp sits 0.7 above that point, springing after the cursor (1 − exp(−9·dt)). Moving the mouse rakes a soft glint across the perlage, stripes and gilding. The pointer also tilts the camera by up to ±4° azimuth and ±2.5° elevation.

MOTION
- Each part has a progress window: barrel 0.02–0.13, centre 0.07–0.19, third 0.12–0.24, fourth 0.17–0.28, escape 0.21–0.31, lever 0.25–0.34, barrel bridge 0.33–0.43, train bridge 0.37–0.47, pallet bridge 0.41–0.49, ratchet 0.45–0.53, crown 0.48–0.56, bridge screws from 0.47 every 0.022, ratchet screw 0.58–0.67, jewels from 0.61 every 0.024, balance 0.75–0.86, cock 0.82–0.90, cock screw 0.87–0.94, cock jewel 0.90–0.965.
- Drop: fade in over the first 30% of the window, fall from 0.6–0.7 above with (1 − land)³ (land = u/0.82), spin to rest with (1 − land)², then a 0.006 settle dip. Screws fall 0.32 with ease-out, then turn about 2.2 full turns while seating the last 0.03.
- Running starts at progress > 0.985. Ratchet winds (ease over 0.7 s, crown counter-rotates), the balance is released 0.55 s later: angle = 1.75 · (1 − e^(−5t)) · sin(2π · 2.5 · t). The escape wheel advances 1/40 turn per beat (5 beats/s) with a 0.16-beat snap and small recoil; the lever flips ±0.13 rad each beat; fourth, third, centre and barrel follow through their pinion ratios. The hairspring turns 0.18 × the balance angle and breathes ±2.5%. Six transparent copies of the balance arms at sub-frame angles (within 1/60 s) act as motion blur.

RECORDING MODE
- ?capture=1 adds body.is-capture (shows a scripted white arrow cursor; it is hidden without that class). window.__ready() is true after fonts load and every shader is compiled. window.__seek(t) renders frame t: progress = 0.035 + 0.965·(0.72u + 0.28·easeInOutCubic(u)), u = t/4.6; running time = t − 4.7. The cursor (and loupe lamp) glides through (0.70,0.33) at 0 s, (0.60,0.42) 1.4 s, (0.48,0.38) 2.6 s, (0.66,0.56) 3.8 s, (0.74,0.62) 5.0 s, (0.71,0.66) 7.0 s. Clip length 7 s at 60 fps.

QUALITY BAR
- 60 fps at DPR 2; no shader compile hitch when parts first appear.
- Metals must read as real: rhodium, gilded brass, polished steel, heat-blued screws, rubies, with contact shadows from every part onto the plate.
- The balance must look like it swings, not strobes. Keep the dark, calm layout; no extra UI chrome.
```

### Asset prompts

#### No image files
The page ships only index.html. Perlage, Geneva stripes, sunburst and circular graining are drawn into 1024×1024 canvases at load time, and all parts are three.js geometry (extruded gear outlines, ray-traced bridge outlines, lathes and a spiral tube), as described in the build prompt.
