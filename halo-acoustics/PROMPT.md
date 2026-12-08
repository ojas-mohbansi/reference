## 05 · Oriel
> A pair of studio headphones built in code that your scroll takes apart into a precise exploded view, with a hairline callout on every part, and puts back together at the end.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for "Oriel 01" closed-back headphones, where scrolling pulls a real-time 3D pair of headphones apart into an exploded view and reassembles it. Use three.js 0.170.0 from a CDN as an ES module (import map for "three" and "three/addons/", RoundedBoxGeometry from the addons). It loads nothing from assets/: every model, texture and light is built in code at load time. Fonts: Instrument Serif (regular + italic) and JetBrains Mono 400/500 from Google Fonts.

LOOK
- Pale studio: body #E4E7EB with a fixed radial backdrop (ellipse 70% 62% at 54% 40%: #F7F8FA → #EDEFF2 46% → #E1E4E8 78% → #D8DCE1). Ink #15171B, secondary #5B626C, hairlines rgba(21,23,27,.46), one accent: cobalt #2D4FE3. No boxes, pills or cards.
- Nav (76 px, 56 px side padding): "Oriel" in Instrument Serif 27px on the left; right, three mono 11.5px text links "Parts", "Sound", "Order" (34 px gap). Centred in the nav: a clearance readout, "Clearance", a 132 px hairline track with a 1×9 px ink tick that slides with the explode amount, and the value "0.0 mm" to "64.0 mm" (tabular numbers).
- Hero lockup, left 64 px, vertically centred, 470 px wide: "Every part," / italic "in its place." in Instrument Serif 92px, line-height .94, tracking -0.025em; a 12.5px mono paragraph (line-height 1.75, max 330 px) "Oriel 01 closed-back headphones. Thirty-one parts, each one replaceable with a single T6 screwdriver."; then a 44 px hairline and "Scroll to take it apart".
- Closing lockup in the same place: "Oriel 01" (serif 96px), "Closed-back studio headphones. / $449, shipping in March.", a solid ink button "Order Oriel 01" (3 px radius, mono 12px, padding 15×26, turns cobalt on hover) and an underlined text link "Parts list".
- Callouts: a full-screen SVG of 1 px hairlines plus HTML labels 214 px wide. Each has a 2.6 px dot on the part, a straight leader to an elbow, then a horizontal hairline as long as the label; the part name sits above the line (Instrument Serif 21px), the spec below it (mono 11px). Labels: Headband "Spring-steel core, 38 g"; Yoke "Machined 6061 aluminium"; Housing "Bead-blasted magnesium, 41 g"; Grille "0.4 mm perforated steel"; Driver "50 mm beryllium-coated dome"; Ear cushion "Slow-recovery foam, 24 mm"; Cable "Braided copper, 3.5 mm plug". Leaders use fixed pixel offsets from the projected anchor (e.g. Headband +170,−26; Yoke +110,−64; Housing +86,+30; Grille +96,+140; Driver −150,−190; Ear cushion +40,+180; Cable −118,−72), clamped to stay 40 px inside the viewport, labels right-aligned when the offset points left.
- The object: graphite pebbled leather cushions and headband (#2B2D31 / #232529, sheen, leather normal map), cool brushed aluminium yokes and sliders (#CDD1D6, metalness 1, anisotropy .75), dark anodised shells (#2C3035), polished hubs, a rippled metallic driver dome with faint iridescence, a perforated steel grille, black woven acoustic cloth and a braided cable with two plugs. Soft VSM contact shadow on an invisible floor (ShadowMaterial #1A2230, opacity .20).

HOW IT RENDERS
- WebGLRenderer alpha + antialias, ACES filmic, exposure 1.0, sRGB, VSM shadows; pixel ratio min(devicePixelRatio, 2). Camera FOV 30.
- Environment: a PMREM of a small scene of emissive planes (pale grey walls 0.30, a big top-left key softbox, two vertical rim strips, an overhead strip, a pale back cyc and floor). Lights: white key (1.4) top-left, cool rim (1.6) right-rear, soft fill (0.45) low front, a shadow light overhead (2048 map, radius 18), and a point light that follows the pointer (see INTERACTION).
- Procedural textures at load, all seeded: Worley-cell leather grain (1024², normal + roughness), brushed streaks (256×1024), bead-blast grain, a plain-weave fabric, the same weave stretched 40×2 for the cable braid, and a hex perforation tile (128×222, hole radius 41, dark holes, metalness 0 in the holes) repeated so the hole pitch is 0.04 model units.
- Geometry (model units, group scale .66): headband as a superellipse cross-section swept along a superellipse arch (half-width 1.30, rise 1.30), a creased under-pad, two rows of 96 instanced stitches; per side a cuff, a brushed slider with engraved ticks, a yoke fork swept over the cup with a crown block and two pivot hubs; oval lathes (RY .96, RZ .82) for the inner collar, brushed rim band, domed outer cap and an inner liner; a pleated leather cushion torus (360×56 segments, wrinkles from layered sines); a cloth disc; a driver assembly (oval mount plate, circular dome r .30 with concentric ripples, half-torus rubber surround, polished frame ring with six screws, magnet can behind); a slightly domed grille with a polished lip; on the left cup a TubeGeometry cable (radius .026) on a centripetal Catmull-Rom curve with a plug at each end (rubber relief, brushed barrel, pin, ball tip). The left side is the right side mirrored (scale.x = −1).
- Parts registry: each part is one or more groups that slide along a local axis by dir × e. Directions: headband (0, .56, 0); yoke (.10, .34, 0); housing (1.02, 0, 0); grille (.56, 0, 0); driver (.06, 0, 0); cloth (−.30, 0, 0); cushion (−.62, 0, 0); cable (.30, −.30, .18). Each cup carrier also slides out .36. Per-part progress e = easeInOutCubic(clamp((E − stagger) / .82)), staggers 0 to .18, so the outer shells leave first and the cushions last.
- Hover glow: every part's materials are cloned and patched in onBeforeCompile to add a cobalt (#5874FF) fresnel term to the emitted light: glow × (0.025 + 0.5 × (1 − |N·V|)^2.6), with glow ≤ 0.85.

INTERACTION
- Scroll (page 460vh) drives p in 0..1, smoothed with 1 − exp(−6·dt). Keyframes at p = 0, .10, .40, .66, .90, 1: explode 0,0,1,1,0,0; object x 1.04,1.04,0,0,1.00,1.00 (it sits right of the copy when whole and moves to centre when exploded); yaw −.70,−.66,−.40,−.30,−1.02,−1.02; pitch .12,.12,.16,.16,.10,.10; camera z 7.0 → 8.0 while exploded; segment interpolation is smoothstep.
- Hover a part (raycast on all part meshes) or its label: the part glows softly, slides .13 units toward the camera, its leader and name turn cobalt with a 3.6 px dot, and the other callouts dim to 38%. Glow eases with 1 − exp(−9·dt). Cursor becomes a pointer over parts.
- The pointer also steers the object a little (±0.05 rad yaw, ±0.035 pitch) and moves the cursor light (x = nx·3.2, y = .4 − ny·2.2, z 3) so highlights slide over the brushed metal.
- Nav links jump to p .52 (Parts), 0 (Sound) and 1 (Order); "Parts list" jumps to the exploded view; "Order Oriel 01" shows the line "Oriel 01 added to your order." bottom left.

MOTION
- Callouts draw in p .31–.40 with .014 stagger: the leader grows from the dot, then the label fades and rises 6 px; they retract at p .655–.715 as the object closes. The hero copy fades and slides 28 px left at p .13–.24; the closing lockup slides in at p .86–.97. Idle float ±.022 at 1.6 rad/s.

RECORDING MODE
- ?capture=1 adds "capture-mode" and "is-capture" to body, shows a 24 px SVG arrow cursor (#capCursor), and exposes window.__ready() (fonts + scene) and window.__seek(t), a pure function of t for a 7.0 s clip: p holds .10 to 0.30 s, explodes to .40 by 2.10 s, drifts to .66 by 4.70 s, reassembles to .90 by 6.15 s and reaches 1 at 6.70 s. The cursor follows the projected parts: hovers the Driver 2.42–3.18 s, the Ear cushion 3.52–4.06 s, the Housing 4.36–4.86 s (glow ramps .28 s), then moves to "Order Oriel 01", which turns cobalt at 6.5 s.

QUALITY BAR
- 60 fps at DPR 2 on a laptop; no hitch on load (renderer.compile before the first frame).
- Every part reads as a real material at 2x: grain on leather, streaks on brushed metal, crisp perforations, ripples on the dome.
- Parts separate along clean axes and never intersect; shadows separate with them.
- Labels never overlap each other or leave the screen; hairlines stay 1 px.
- No pills, badges, neon or extra text.
```

### Asset prompts

No image assets. Every model, texture and the environment lighting are generated in code at load time (seeded procedural noise, Worley cells, brushed streaks, a woven pattern and a hex perforation tile).
