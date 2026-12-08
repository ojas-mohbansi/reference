## 09 · Ninebay
> A wall of steel lockers for a backpack shop: packs drop into open bays and the doors slam shut one after another; hover a door to crack it open with the light on inside, click to pull that pack out to the front for a closer look.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that shows a wall of powder-coated steel lockers in 3D, using three.js 0.170.0 from unpkg as an ES module (with an import map for "three" and "three/addons/", for RoomEnvironment), and loads six transparent backpack cut-outs from assets/: pack_black.webp, pack_silver.webp, pack_slate.webp, pack_silver_3q.webp, pack_pearl.webp, pack_moss.webp.

LOOK
- A calm, light room. The page and the room wall are #E3E7EA, the floor #D3D9DD. The lockers are a deep ultramarine powder coat #2D3E68 (bay interiors #22305A, door backs #26355B, recessed plinth #151B2A). Ink #11161F, secondary text #4B5563, hairlines rgba(17,22,31,0.14), one accent cobalt #2C4FD0.
- Fonts (Google Fonts): Big Shoulders Display 800 for display type, IBM Plex Sans 400/500/600 for text, IBM Plex Mono 500/600 for numbers.
- Nav, 84 px tall, 64 px side padding: wordmark "NINEBAY" (Big Shoulders 800, 26 px, uppercase, tracking 0.02em) followed by a 9 px cobalt square; right links "Packs", "Bays", "Stores", "Bag (0)" (13 px, 500, 34 px gap).
- Left column at 64 px, vertically centred, 470 px wide: headline "EVERY PACK / HAS A BAY." in Big Shoulders 800 uppercase, clamp(64px, 7.1vw, 112px), line-height 0.88. Under it, 30 px down, max 330 px, 16/1.55 #4B5563: "Eight waterproof roll-tops, each kept in its own steel bay. Hover a door to look inside. Click to take one out."
- Bottom left, 52 px up, IBM Plex Mono 12 px: "Roll-top, 22–32 L", "Laminated ripstop", "From €210", separated by 18 px hairlines.
- The locker wall fills the right side: its left edge sits at about 41% of the width, its height is about 70% of the frame, and a fifth column runs off the right edge so the wall feels endless.
- Detail panel (hidden until a pack is pulled out), left 61vw, 400 px wide, vertically centred: pack name in Big Shoulders 800 76 px uppercase, a 15 px description that ends "Kept in bay NN.", a spec list (Volume, Shell, Weight, Price) as rows with 1 px hairlines, labels in Plex Sans 13 px #4B5563, values in Plex Mono 12.5 px, then a solid ink button "Reserve this pack" (2 px radius, hover cobalt) and an underlined text button "Back to the wall". Reserve shows a small ink toast: "Reserved. We will hold it in its bay for 48 hours."
- Eight packs, top row then bottom row: Obsidian 28 (black), Mercury 28 (silver), Moss 28, Pearl 28, Slate 28, Pearl 22 (pearl, mirrored), Mercury 32 (the three-quarter silver pack), Obsidian 22 (black, mirrored). 28 L packs are 0.50 m tall (Mercury 28 0.53 m), 22 L packs 0.43 m, Mercury 32 0.55 m. Each has its own volume, shell (210D or 420D laminated ripstop), weight and price (€210 to €280).

ASSETS
- Six pack cut-outs, front-on studio photographs with transparent backgrounds and a 14 px transparent pad (see the asset prompts). Each is drawn on a plane whose pivot is the bottom of the pack (offset by the 14 px pad).
- Everything else is built in code: geometry, door textures, gradients.

HOW IT RENDERS
- WebGLRenderer with antialias, pixel ratio min(devicePixelRatio, 2), sRGB output, NeutralToneMapping, PCFSoftShadowMap, localClippingEnabled. Scene background #E3E7EA. Environment: PMREM of RoomEnvironment, environmentIntensity 0.38. PerspectiveCamera, 30° vertical FOV.
- Units are metres. Bay opening 0.40 x 0.62, stiles 0.035, depth 0.42, plinth 0.10; 5 columns x 2 rows (only the first 4 columns hold packs).
- The carcass front is one ExtrudeGeometry: a rectangle with a hole per bay, depth 0.026, bevel 0.004/0.003, 3 segments. Add a side panel, a top panel and a dark plinth recessed 3 cm. Each bay's interior is five planes (back, floor, top, two sides) in MeshStandardMaterial roughness 0.62 with an aoMap that darkens toward every edge (0.38 at the edge, rising to 1 a third of the way in).
- Doors: BoxGeometry (bay + 0.022) x (bay + 0.022) x 0.016, translated so the hinge is the left edge, inside a pivot group at the opening's left edge. The front face uses a canvas texture (512 x 800) and a normal map computed from a canvas height field: a pressed perimeter flange, 5 louvres at the top and 5 at the bottom (240 x 8 px slits under a raised hood, 22 px apart), a recessed handle well with a chrome lever, and a brushed aluminium number plate with the bay number "01"–"10" in Plex Mono 600. Add a faint seeded orange-peel noise to the normals. Roughness 0.5. The louvre slits are also an emissive mask (cool white #DCE8FF) so the inside light glows through them.
- Packs: planes with MeshLambertMaterial, map = emissiveMap = the pack image, emissiveIntensity 0.62, so the photo keeps its own lighting while the scene light and shadows still touch it. Each has a clipping plane at its bay's top lip (clipShadows true), so a falling pack appears out of the bay ceiling. They cast alpha-tested shadows through a MeshDepthMaterial with the same map. A soft radial contact shadow sits on the bay floor under each pack and grows and fades with height.
- Lights: a directional key light (white, 2.6) from the upper left, position (-1.6, 4.2, 3.0), 2048 shadow map; a hemisphere light (#F2F5FA / #8C96A3, 0.85); two point lights (#E2ECFF, range 0.62) parked inside the two brightest bays; a cursor torch point light (range 2.4, intensity 0.55) 0.45 m in front of the wall wherever the pointer is, which rakes across the louvres and handles. Each bay also has an LED strip under its top lip that goes from paint colour to near-white with its light, and a thin additive vertical glow at the door's free edge that shows while the door is ajar.
- A soft grey-scale gradient strip on the floor grounds the wall. Gradients used as alpha maps must be drawn opaque in grey levels (alpha maps read the green channel).
- Detail view: the pulled pack flies to a point 1.55 m in front of the camera at 36% of the width, scaled to 74% of the frame height, with a small soft shadow under it. A wall-coloured veil plane between the camera and the wall fades to 0.94 opacity so the lockers recede; the pack draws on top.

INTERACTION
- Hover a door (raycast to the wall plane, the bay rectangles): it springs ajar to 0.30 rad and the bay light comes on; leaving closes it again.
- Click a bay: the door swings fully open (1.78 rad), 0.16 s later the pack slides out of the bay and arcs to the detail view; the intro copy fades up and out and the detail panel fades in.
- In the detail view the pack yaws toward the pointer (clamp((x - 0.36) * 1.1, -0.22, 0.22) rad). A click anywhere on the canvas, Escape or "Back to the wall" sends the pack home and closes the door 0.55 s later.
- Interaction starts once the opening sequence has played (about 1.9 s after load).

MOTION
- Everything runs in one fixed-step simulation (1/120 s) driven by a time-stamped event list, starting at t = -0.6 s.
- Drops: packs start just above the bay ceiling with vy = -0.4 and fall under g = 15 m/s², bouncing on the bay floor with restitution 0.26 until slower than 0.25 m/s. While falling they stretch (scaleY +5%, scaleX -3%); on impact they squash with 0.085 · exp(-9t) · cos(30t). Drop order: top 1, bottom 1, top 2, bottom 2 … every 0.135 s from t = -0.42 s.
- Doors: an underdamped hinge spring (opening k 70, c 11; closing k 120, c 9.5, aiming 0.06 rad past shut) that hits the frame at 0 and bounces back with 30% of its speed. A hard slam (faster than 1.2 rad/s) kicks each closed neighbour door open slightly and adds a tiny camera shake (1.6 mm · exp(-16t) · sin(80t)). Doors close in the drop order every 0.095 s from t = 1.02 s.
- Bay lights: spring k 90, c 19. Pull-out: spring k 34, c 9 on a 0→1 progress; the first 30% slides the pack 0.34 m forward out of the bay, the rest flies it to the detail pose with a 0.10 m lift and a small yaw. Tilt: spring k 60, c 13.

RECORDING MODE
- With ?capture=1 the body gets the class is-capture and shows a scripted ink cursor. window.__ready() is true once fonts and the six images have loaded and the scene is built. window.__seek(t) re-runs the simulation from t = -0.6 in 1/120 s steps up to t (or continues if t moved forward) and renders, so every frame is a pure function of t.
- Timeline (7.0 s): 0–0.9 packs drop into the eight open bays; 1.0–2.2 doors slam shut one after another; 1.8 the cursor fades in and glides to bay 02; 2.42 hover: door ajar, light on; 3.02 click: door swings open; 3.18 Mercury 28 slides out and flies to the front; 4.2–5.6 the pack follows the cursor; 5.7 click "Back to the wall"; 5.8 the pack flies home; 6.3 the door slams shut. Thumbnail at 0.75 s.

QUALITY BAR
- 60 fps at DPR 2 on a laptop; textures and edges sharp at 2880 x 1800.
- The lockers must read as real painted steel: louvres and plates catch the moving light, bays have shadowed corners, open doors cast real shadows. Packs sit on the bay floor with contact shadows, no floating, no halos.
- Springs, not tweens: doors slam and rebound, packs bounce once and settle.
- No pills, tags, step numbers, neon or glow outlines; one heading, one paragraph, one quiet spec line.
```

### Asset prompts

#### pack_silver.webp (1025×1856, WebP with alpha)
The hero pack, Mercury 28 (and the reference image for the other colourways).

```text
Studio product photograph of a premium technical roll-top backpack, shown dead front-on, standing upright, centered, the whole pack in frame with about 6% empty margin on every side, camera at the pack's mid height with a long lens (85 mm look, no wide-angle distortion).
Material: glossy reflective metallic silver tarpaulin (laminated ripstop with a liquid-metal sheen), crinkled with many fine natural creases and soft folds, so bright specular streaks break across the fabric. Highlights #F4F7FA, mid tones #AEB6C2, deep folds #2A2F38.
Design: a rolled top closure folded down over the front with a single matte black buckle at the top centre; one vertical matte charcoal woven daisy-chain webbing strap running from the buckle down the centre front to the base; a slim vertical zip on the right side seam with a small satin cobalt-blue pull tab (#2558D4); a slightly darker reinforced base panel; side compression straps barely visible at the edges.
Lighting: dark studio, two tall vertical white strip lights just behind and either side of the pack giving crisp bright rim highlights down both edges, plus a soft cool frontal fill, so the silver reads as polished metal with strong contrast between bright streaks and dark folds.
Background: pure solid black #000000, no floor, no shadow, no reflection, nothing else in frame.
No text, no labels, no logos, no brand marks anywhere on the pack.
It will be cut out and placed as the hero product in a dark 3D scene, shown at up to 1:1 pixels on a 2880x1800 screen, so keep it razor sharp with crisp stitching and webbing texture.
```

#### pack_black.webp (1032×1500), pack_slate.webp (902×1500) (WebP with alpha)
Colourways made from the silver pack image as reference: Obsidian and Slate.

```text
The exact same technical roll-top backpack as the attached reference image, same design, same front-on framing, same tall narrow proportions (the pack is about 1.6 times taller than it is wide, the body spans only the middle 55% of the frame width, top of the handle near 9% from the top, base near 94%), same dark studio lighting with two vertical white strip lights behind either side giving crisp rim highlights, pure solid black #000000 background.
Change only the material:
- pack_black: glossy obsidian-black laminated tarpaulin (#0E1014 base, cool grey specular streaks up to #9AA3B0), crinkled with the same fine creases and folds, so the bright streaks still read clearly against the black.
- pack_slate: glossy slate-grey laminated tarpaulin with a faint cool blue cast (#4A5260 base, highlights up to #C9D1DC, deep folds #1A1E25), crinkled with the same fine creases and folds.
Keep the matte black buckle, the centre charcoal daisy-chain webbing, the right side zip with its small satin cobalt-blue pull tab (#2558D4), and the darker base panel.
No text, no labels, no logos. Razor sharp; it is cut out and shown beside the silver pack in a dark 3D scene.
```

#### pack_pearl.webp (875×1537), pack_moss.webp (871×1511) (WebP with alpha)
Two more colourways for the wall, Pearl and Moss, made from the silver pack image as reference, then cut out and padded with 14 px.

```text
The exact same technical roll-top backpack as the attached reference image (pack_silver), same design, same dead front-on framing, same tall narrow proportions (about 1.6 times taller than wide, whole pack in frame with about 6% margin on every side), same crinkled laminated tarpaulin with fine creases and folds and a faint ripstop grid, same matte black buckle at the top centre, same centre charcoal daisy-chain webbing, same slim right side zip with a small satin cobalt-blue pull tab (#2558D4), same darker reinforced base panel, same shoulder strap tops visible behind the rolled top. Lighting: soft large overhead softbox plus two tall vertical strip lights behind either side giving crisp rim highlights. Background: plain solid medium grey #7C8288, no floor, no shadow, no reflection. No text, no labels, no logos. Razor sharp; it is cut out and shown standing inside a lit locker bay on a website, up to 1:1 pixels on a 2880x1800 screen.
Change only the material:
- pack_pearl: glossy pearl-white laminated tarpaulin (#E9ECEF highlights up to #FFFFFF, soft cool grey folds #9BA3AC, deepest creases #5E6670), so it reads as white with a satin pearly sheen.
- pack_moss: glossy deep moss-green laminated tarpaulin (#3E4A3A base, highlights up to #B9C4B0, deep folds #182016), crinkled so the bright streaks read clearly.
```

#### pack_silver_3q.webp (962×1631, WebP with alpha)
The same silver pack turned to show its harness; used as Mercury 32.

```text
The exact same glossy metallic silver roll-top backpack as the attached reference image, same material (crinkled reflective silver tarpaulin, highlights #F4F7FA, folds #2A2F38), same buckle, centre daisy-chain webbing and small satin cobalt-blue zip pull (#2558D4).
Now turned about 30 degrees to the viewer's left, a three-quarter view showing the front and the right side panel, with the contoured padded shoulder harness visible curving down behind the right side edge (black mesh padding, black webbing). Whole pack in frame, centred, about 6% margin on every side, same pack height as in the reference image, camera at mid height, long lens.
Lighting: dark studio, a tall vertical white strip light behind the pack on the right giving a crisp bright rim down the side and harness, soft cool frontal fill.
Background: pure solid black #000000, no floor, no shadow. No text, no labels, no logos. Razor sharp; it is cut out and shown as the product inspector view in a dark 3D scene.
```
