## 02 · Plié Fold
> Scroll and a real 3D 20-inch folding e-bike folds itself in four latched moves, with live dimension lines shrinking it from about 1,670 × 1,100 mm to 941 × 772 mm; scroll back and it unfolds.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for "plié", a 20-inch folding e-bike, using three.js 0.170.0 from unpkg as an ES module (importmap for "three" and "three/addons/"; uses RoomEnvironment, RoundedBoxGeometry and mergeGeometries). It loads no image assets: the whole bike is modelled in code from primitives.

LOOK
- Dark studio page. Body #0B0D10. Fixed backdrop: radial-gradient(70% 60% at 62% 70%, #171A1F, transparent 70%) over linear-gradient(180deg, #0C0E11, #0B0D10 58%, #0E1014). The WebGL canvas is fixed full-screen and transparent; only the shadows show on the floor.
- Fonts: Sora (300/400/500/600) for everything, IBM Plex Mono (400/500) for numbers. Ink #ECEFF2, muted #7D848E, dim #4A5059, hairlines rgba(236,239,242,.11), latch accent #FF6A2C (used only on the latch levers, the latch pulses and the rail dots).
- Header fixed at top 34px, left/right 6.2vw: wordmark "plié" (21px, 600, -0.035em); nav "Ride", "Fold", "Specs" (13px muted) and "Reserve" (ink, 1px underline at 35% opacity).
- Left column (left 6.2vw, top 25vh, width 27vw, min 330px): h1 "Built to" + line break + a slot word that rolls from "ride." to "carry." (clamp(52px,5.2vw,80px), weight 500, letter-spacing -0.05em, line-height 0.98; the roll box is 1.04em tall with overflow hidden, the second word is #AEB6C0; the two words also cross-fade). Lede (15px/1.6, weight 300, muted, max 31ch): "Plié 20 folds in four moves. Every hinge locks with a click you can feel, and the whole bike shrinks to the size of a carry-on." Readout (max 300px, rows with hairline borders, 13px padding): "Length" and "Height" with live mono 21px values plus "mm" in 11px dim, and "Weight 13.4 kg".
- Fold rail (fixed bottom 7.2vh, same column, 4-column grid, gap 6px): buttons "Frame", "Stem", "Saddle", "Pedals", each a 2px track (10% ink) with a fill (70% ink) scaled by that step's progress, and a 5px dot that turns #FF6A2C when the step's latch is shut. Bottom-right hint (12px muted): "Scroll to fold ↓" cross-fades to "Scroll up to ride ↑" when folded.
- No pills, tags, step numbers or glow.

THE BIKE (metres; +x = front, y up, -z = drive side facing the camera; a modern step-through folding e-bike, no brand marks)
- Key points: 20-inch wheels (tyre outer radius 0.255, tyre section radius 0.028), rear axle (-0.54, 0.255), front axle (0.56, 0.255), bottom bracket (-0.10, 0.29). Seat tube rises from the bottom bracket at 73 degrees (direction (-0.29, 0.957)), 0.36 long, seat post 0.30 out, so the saddle sits just behind the bottom bracket. Head tube (0.485, 0.60) to (0.445, 0.75), radius 0.032, with anodised headset cups. Main tube (radius 0.037 tapering to 0.031) sweeps from the head tube down through a frame hinge at (0.01, 0.405) to the seat tube just above the bottom bracket; the hinge axis is vertical and offset to z -0.09 (a graphite knuckle between two rounded hinge plates).
- Materials: frame = MeshPhysicalMaterial #C4CBD2, roughness 0.36, metalness 0.45, clearcoat 1 (roughness 0.05), with a 256 px seeded random normal map (repeat 24 × 6, normalScale 0.16) as a subtle metallic flake under the clear coat. Mudguards use the same paint (double sided). Black anodised parts #1B1E22 (metal 0.85, rough 0.32). Brushed alloy rims #C0C5CB (metal 1, rough 0.30, anisotropy 0.75). Steel spokes and rotors. Rubber tyres #151619 (rough 0.8) with darker sidewall rings and a thin reflective sidewall stripe. Saddle #18191C with sheen. Latches #FF6A2C clearcoated, with an emissive channel for the flash.
- Wheels: torus tyre with a canvas-drawn chevron tread bump map (2048 × 256, 128 blocks, bumpScale 2.2, offset 0.5 so the tread sits on the crown); a box-section rim from a LatheGeometry profile (radius 0.181 to 0.207); 28 laced spokes (radius 0.0011, crossed, merged into one geometry); rear: a 0.068 hub motor with alloy rings; front: a slim hub with flanges; 160 mm disc rotors with six arms on the +z side and calipers.
- Fork: crown plus two curved tapered blades (0.017 to 0.0105). Head lamp on the head tube with an emissive lens. Rear mudguard (arc 0.42 to 3.05 rad) with stays and a small tail light; front mudguard (arc 0.12 to 2.35 rad) with stays.
- Drivetrain: 44-tooth chainring (toothed extruded shape with five cut-outs) and 16-tooth cog sized from the 12.7 mm pitch, joined by a roller chain of alternating instanced inner and outer link plates placed along the two external tangents and arcs. Tapered anodised crank arms (0.17) parked level, platform pedals with pins.
- Rear triangle: tapered chainstays and seatstays meeting the seat tube, anodised dropouts, rear caliper.
- Battery inside the rear main tube: four lit charge dots and one dark one, plus a charge port, on the camera side.
- Cables (radius 0.0028): motor and rear brake under the main tube and along both chainstays; front brake down the fork; two loops from the bar clamp down the front of the handlepost.
- Handlepost: lower tube (radius 0.024) with an anodised collar and upper tube, a side-offset hinge block at the head-tube top (pivot (0.442, 0.765, 0.05)), bar clamp with a small display, and a 0.56 m bar split into two halves that pivot at the clamp; grips, end caps, brake lever bodies and blades.
- Four orange latches: a frame clamp lever across the hinge on the camera side, a handlepost clamp lever, a seat quick-release, and a small lock tab on the drive-side pedal.

HOW IT RENDERS
- WebGLRenderer antialias, alpha, preserveDrawingBuffer; pixel ratio min(devicePixelRatio, 2); ACES filmic; VSM shadows. Environment = PMREM RoomEnvironment at intensity 0.62. Key DirectionalLight 2.7 with a 2048 shadow map (radius 7, 16 blur samples), cool rim light #C9DAF2 1.5 from behind, hemisphere fill 0.35. Floor = ShadowMaterial opacity 0.55 plus three radial-gradient contact blobs (under each tyre, fading as a tyre lifts, and one wide blob under the bike).
- Camera: PerspectiveCamera 26 degrees with setViewOffset so the bike centres at 62.5% of the width. As the fold progresses (eased F/4) the target moves from (0.02, 0.54, 0) to (-0.30, 0.40, -0.09), distance 4.3 to 3.45, azimuth 0.18 to 0.55 rad, elevation 0.11 to 0.19 rad.
- Dimensions: every frame, project each mesh's bounding-box corners (and 48 points round each tyre) to world space to get the real bounding box. Draw in an SVG overlay: a length line on the floor 0.10 in front of the bike (offset 26px down, end ticks, mono 12px label such as "1,673 mm"), and a height line 0.10 behind the rear (label to its right). The readout shows the same numbers.

INTERACTION
- Native page scroll (scroller 520vh, scrollbar hidden). Scroll progress s maps to the fold value F in 0..4: step k runs over s = 0.04 + 0.24k to +0.20, leaving a short dwell at each latch. A critically damped spring (omega 9.5) follows the target, so trackpad scrolls feel smooth and reversible; scrolling back unfolds.
- The pointer leads the key light (extra detail): the light's azimuth is -0.35 - 0.75·x and its height 3.1 - 0.9·y (x, y in -1..1, eased), so highlights slide over the paint and the floor shadow swings as you move. The camera also drifts 0.05 rad with the pointer.
- Rail buttons smooth-scroll to the start or end of their step. Touch scroll works the same.

MOTION
- Each step uses local u in 0..1: the latch opens over u 0..0.14 (smoothstep), the motion runs on easeInOutCubic over u 0.12..0.86, and the latch snaps shut over 0.86..0.98 with a cubic ease plus a sin over-travel of 0.22.
- 1 Frame: the front half swings 180 degrees about the vertical hinge axis (toward the camera), lifted 0.04·sin(pi·m); the front wheel turns -2.2 rad; it lands beside the rear wheel.
- 2 Stem: the bar halves fold down 90 degrees (first 38% of the motion), then the handlepost folds 180 degrees about its offset hinge (from 30%), so the stem and the grips end up standing tidily beside the front wheel.
- 3 Saddle: the seat post slides 0.26 down the seat tube.
- 4 Pedals: both pedals fold 90 degrees flat against the cranks.
- Latch shut (u crosses 0.955): two orange SVG rings expand from the latch's projected position (7 to 33 px and 5 to 45 px, 0.55 s, fading) and the lever flashes emissive 1.1 decaying over 0.35 s.

RECORDING MODE (?capture=1)
- Adds "is-capture" to body to show a light arrow cursor. window.__ready() is true after fonts and the first render; window.__seek(t) sets the scroll position and renders the frame as a pure function of t. F(t): 0 until 0.30 s, step 1 to 1.40, step 2 1.50 to 2.45, step 3 2.55 to 3.25, step 4 3.35 to 4.05, hold to 5.00, then eased back to 0 by 6.80 (7.0 s clip). Latch pulses are found by scanning F at 1/240 s from 0 to t. The cursor (which also drives the light) drifts along fixed keyframes over the bike.

QUALITY BAR
- 60 fps at DPR 2; no pops when a step starts or ends; no part passes through another at any F.
- Frame 0 must read instantly as a premium folding e-bike: correct proportions, flake clearcoat paint, laced wheels with tread, chain, cables, mudguards, shadows that move with the pointer. The folded package is tidy: nothing sticks out sideways.
- The dimension numbers are measured from the geometry, never animated by hand.
- Calm dark layout, one orange accent, no clutter.
```

### Asset prompts

#### No image assets
The page ships only index.html. The bike, wheels, chain and saddle are modelled in three.js from primitives, extrusions and tubes; the tyre tread bump map, the paint flake normal map and the floor contact shadows are drawn on canvases at load time.
