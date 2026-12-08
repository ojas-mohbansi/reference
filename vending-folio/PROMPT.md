## 07 · Vending Folio
> A designer's portfolio stocked in a brushed-steel vending machine: type a code or tap a coil and the capsule drops, rolls out, opens and hands you the project card.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that renders a 3D vending machine with three.js 0.170 from a CDN as an ES module (import map for "three" and "three/addons/", using RoundedBoxGeometry and RoomEnvironment), loading twelve project photographs from assets/ (p_halde.webp … p_ur.webp, 1200x900).

LOOK
- Portfolio of an invented industrial designer, Oda Lindqvist, Oslo. Full-viewport dark room, page background #14181D with a radial wall gradient (#232A32 centre to #13171B), a vignette and 6% SVG noise grain.
- Fonts: Newsreader 400, upright only (wordmark, headline, card titles), Hanken Grotesk 400/500 (UI copy, key labels), IBM Plex Mono 500 (LED display, codes, email).
- Header 34px/48px padding: "Oda Lindqvist" in Newsreader 25px left; nav right "Work Studio Journal Contact", 13px, 34px gap, rgba(232,236,241,.58), "Work" full #E8ECF1.
- Intro block at left 60.5%, vertically centred, 480px wide: headline "Twelve products I designed, stocked in one machine." in one style (Newsreader 54px, line-height 1.06, letter-spacing -0.02em, #F1F3F6, no italics, no label above it), lede 15px/1.6 max 340px: "Lamps, speakers, furniture and tools shipped between 2019 and 2026. Type a code on the keypad or tap a coil to collect one." Footer 12px: "Oda Lindqvist, industrial designer in Oslo" left, "hello@lindqvist.studio" right in mono.
- The machine stands on the left half of the frame, about 80% of the viewport tall, seen from 14–17 degrees to the right and 4–5 degrees above.

ASSETS
- p_<id>.webp x12, 1200x900: studio product photographs, one per project (see asset prompt). Drawn into the project cards.
- Everything else is drawn at load time on canvases: brushed-steel colour and roughness maps (5,200 random horizontal strokes on 1024x1024, repeat 2.2), radial blob shadows, a diagonal glass reflection streak, slot glow, label and key textures, the LED display and the card faces.

HOW IT RENDERS
- WebGLRenderer, antialias, pixel ratio min(devicePixelRatio, 2), ACES filmic, exposure 1.05, PCF soft shadows. Environment = PMREM of RoomEnvironment, scene.environmentIntensity 0.55. Lights: hemisphere #CFD8E6/#0E1014 0.35; key directional #FFF3E6 1.9 from (-2.2, 3.8, 2.9) with a 2048 shadow map; cool rim #A9BCD6 0.9 from (3.2, 2.2, -1.6).
- Room: wall plane at z -0.62 (#1D232A, roughness .95), floor (#15191E, roughness .62), both receive shadows; a dark blob under the machine and a faint additive cool light spill on the floor in front of the window.
- Machine in metres: 1.04 wide, 1.925 tall, 0.8 deep. Shell slabs in graphite lacquer (MeshPhysical #262B32, clearcoat .7). Front is one ExtrudeGeometry of brushed steel (#D5DAE0, metalness 1, roughness .36 plus the stroke maps) with two holes: window x -0.46..0.17, y 0.56..1.845, and pickup bay x -0.42..0.13, y 0.14..0.42. A recessed bay behind the window (dark #14171B walls, brushed back panel). Glass = MeshPhysical opacity .1, roughness .04, envMapIntensity 1.6, plus an additive streak plane at opacity .075 that drifts sideways slowly.
- Three shelves at y 1.44, 1.03, 0.62, each a steel tray with a black front strip carrying four mono labels A1–A4, B1–B4, C1–C4 (idle #8D96A1). An emissive LED bar on each bay ceiling and one point light per bay (#E6EFFF, 0.32, range 0.9).
- Coils: one TubeGeometry helix per slot (radius 0.05, wire 0.0045, 4 turns from z -0.32 to 0.20, short straight tail to a motor block), chrome #AEB5BD. Coil x centres -0.381, -0.224, -0.066, 0.091.
- Capsules: gashapon balls, radius 0.062, resting in the groove between helix turns (pitch 0.13), so the centre sits 0.1185 above the shelf. Bottom hemisphere = glossy lacquer in the project colour (clearcoat 1, DoubleSide); top hemisphere = clear dome drawn with a small shader (alpha 0.04 + 0.42*fresnel^2.4 + 0.9*specular^70, back faces at 45%) hinged at the back edge; a pale seam ring and a grey rolled paper inside. Five balls per coil; each sits on a soft blob shadow.
- Right panel: engraved "LINDQVIST" wordmark, a dark glass display with amber LED text (#FFB85C, glow blur 26, ghost "88" behind), a 3x3 keypad of dark rounded keys (A B C / 1 2 3 / 4 CLR OK) with light labels, a coin slot and seven vent slots.
- Pickup bay: dark recess, steel lip that sticks out to z 0.50, and a smoked acrylic flap (opacity .72) on a chrome hinge at the top.
- Project cards: rounded-rectangle ShapeGeometry with 0..1 UVs, MeshBasic (not tone mapped), canvas face 1024x1360: #F3F5F7 paper, photo inset 44px with radius 16, code and year in mono 26px #6A7380, project name in Newsreader 140px #12161B, "<kind>, <materials>" 33px, "For <client>" 28px, a hairline and the plain words "Read the case study" (no arrow). Plain back face and a blurred shadow plane behind. The landed card sits at screen (72.8%, 48.5%) with a height of 60% of the viewport, computed from the camera every frame.
- Projects: A1 Halde table lamp 2026, A2 Fjell kettle 2025, A3 Ebb lounge chair 2025, A4 Sorte portable radio 2024, B1 Lys pendant 2026, B2 Tind speaker 2025, B3 Kveld candle holders 2023, B4 Stille headphones 2025, C1 Vann carafe 2023, C2 Spir fountain pen 2024, C3 Skog stool 2022, C4 Ur wall clock 2026. Capsule colours: #8FB3A4, #B9C0C8, #2F55C8, #2A2D31, #E6EBF0, #1F5E5B, #C59B45, #9C94B8, #5D7C99, #B3262E, #A0703F, #2E4A3A.

INTERACTION
- Hit testing is done in screen space: every frame each slot's front region and each key are projected to screen rectangles.
- Hover a coil: its slot lights up (amber additive glow in front of the capsule, an amber point light, label tint to amber). Pointer cursor over slots and keys.
- Click a coil: vend it directly. Click keys, or type A/B/C and 1–4 on the keyboard: a letter then a digit vends that code; Backspace/Escape = CLR, Enter/OK repeats the last pick. Pressed keys sink 6 mm and their label flashes amber. A new vend is ignored until the current card is in flight.
- The display shows "--" and "ENTER A CODE", then "B_" (blinking, "CHOOSE 1-4"), then the code with "DISPENSING" during the drop and "<NAME> <YEAR>" after.
- The pointer gently steers the camera (yaw 16° ± 1.5°, elevation 4.6° ± 0.8°, eased at 5% per frame).

MOTION
- All motion is a pure function of time from a list of events (key presses, hovers, vends), so the same code drives live mode and recording.
- Coil turn: one full revolution in 0.5 s (cubic ease in-out); every ball on the coil advances one pitch and a new one enters from the back.
- Fall: when the front ball passes z 0.25 it tips and drops with g = 9.8 m/s², tumbling, into the tray, bouncing with restitution 0.3.
- 0.30 s after landing the flap swings out 1.12 rad and the ball rolls 0.165 m onto the lip (rotation = distance / radius).
- Lift: in 0.38 s the ball rises to (0.10, 0.74, 0.98), turns upright and tipped toward the viewer, and scales to 2.5x. Then the dome flips open on its hinge (-2.15 rad, ease-out-back) while the flap closes.
- The card rises out of the cup edge-on, then flies to its place on a damped spring (ω 11.5, ζ 0.66) with an upward arc, turning to face the camera and scaling up (ω 10, ζ 0.85). The empty capsule falls back onto the lip and stays there until the next vend.
- On the next pick the old card stays until the new one starts flying, then turns away and fades in 0.42 s. The intro text fades and slides 24px left as the first card arrives.

RECORDING MODE
- ?capture=1 adds body.is-capture, shows a scripted cursor (#capCursor), and exposes window.__ready() and window.__seek(t). Each seek sets the camera (yaw 17.5° to 14.5°, distance 5.3 to 5.12 over 7 s) and redraws frame round(t*60)/60.
- Timeline (7 s): cursor presses B at 0.31 s and 2 at 0.56 s; coil B2 turns at 0.64 s, the Tind card lands about 3.1 s; the cursor hovers coil A3 from 3.55 s and clicks it at 3.9 s; the Ebb chair card replaces Tind at about 6.5 s.

QUALITY BAR
- 60 fps at DPR 2 on a laptop; no allocation-heavy work per frame beyond small vectors.
- Steel must read brushed, glass must reflect, capsules must read as clear domes over coloured cups, every object has a contact shadow.
- Card text crisp at 2x. No pills, badges, eyebrow labels, arrows, italic accent words or step numbers; only the copy above.
```

### Asset prompts

#### p_<name>.webp (1200×900, WebP)
Twelve product photographs, one per project, drawn into the top of each project card. Generated at 1600×1200 and downscaled.

```text
Studio product photograph for a designer's portfolio, 4:3 landscape. Camera at eye level, 70 mm lens, object centred with generous space around it, sitting on a seamless paper sweep of the same colour family as the backdrop, soft contact shadow. One large soft daylight source from the upper left, gentle fill from the right, crisp detail, physical materials, calm editorial look, subtle film grain. No text, no labels, no logos, no people, no props other than the object.

Subject, one per image:
- halde: a small ceramic table lamp with a rounded stoneware base in a pale celadon green glaze (#8FB3A4) with fine crackle, a white linen drum shade, switched on with a warm glow. Backdrop: cool sage grey (#C9D3CF).
- fjell: a modern electric kettle in brushed stainless steel with a matte black handle and a slim black base, sharp reflections. Backdrop: cool pale grey (#D6DADF).
- ebb: a low lounge chair with a sculpted bent ash plywood shell and a cobalt blue wool seat cushion (#2F55C8). Backdrop: pale icy blue grey (#D5DCE6).
- sorte: a compact portable radio in black anodised aluminium with a fine perforated speaker grille and one red tuning dial (#C8372D), short antenna. Backdrop: deep charcoal (#2A2D31).
- lys: a pendant lamp with a frosted white opal glass globe on a thin black cord hanging from the top of the frame, glowing softly. Backdrop: cool white grey (#E4E8EC).
- tind: a cylindrical wireless speaker wrapped in deep teal wool fabric (#1F5E5B) with an aluminium top plate and one small control ring. Backdrop: muted teal grey (#B8C9C7).
- kveld: a pair of solid brushed brass candle holders of different heights holding white candles, one lit. Backdrop: dark olive slate (#3A3F38).
- stille: over-ear wireless headphones in a soft lilac grey (#9C94B8) with brushed aluminium sliders, resting on their side. Backdrop: pale lavender grey (#D8D6E2).
- vann: a smoked blue glass water carafe (#5D7C99) with a matching tumbler upturned on its neck, light passing through the glass. Backdrop: pale cool blue (#CED9E2).
- spir: a machined aluminium fountain pen in deep red anodised finish (#B3262E) lying diagonally, cap posted beside it. Backdrop: cool light grey (#DCDEE1).
- skog: a three-legged stool in solid oiled oak with a dished round seat. Backdrop: muted forest green grey (#4C5A50).
- ur: a round wall clock with a pine green powder-coated aluminium case (#2E4A3A), white face with simple stick markers and no numerals, hanging on the backdrop. Backdrop: soft grey green (#C3CCC5).
```
