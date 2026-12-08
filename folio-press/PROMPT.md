## 08 · Folio Press Library
> An endless archival shelf of 24 hand-painted cloth and paper books in CSS 3D: hover a spine and that volume slides out and turns its woodblock cover to you, click it and the same book glides into a monograph spread while a page unfolds across the screen.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that shows an endless library shelf of 24 hardcover books as real CSS 3D boxes. Hover a spine and that volume slides out and turns its front cover to you; click it and the same book glides right and grows into a monograph spread while a page unfolds across the screen. Plain DOM and CSS 3D transforms; every spine and cover is painted per pixel into a 2D canvas once at load. Google Fonts: Cormorant Garamond (400-700, italic 400), Inter 400/500/600, JetBrains Mono 400/500. Loads assets/cover_lighthouse.jpg, cover_glacier.jpg, cover_moth.jpg, cover_arch.jpg and emblems.png.

LOOK
- Archival paper room: body #F1ECE1, text #1A1816; a fixed radial-gradient(ellipse at 50% 42%, rgba(252,249,242,0.88) 0%, rgba(238,232,218,0.68) 72%, rgba(222,215,199,0.84) 100%) and a #3B3429 dot speckle (0.7 px dots, 5 px grid) at opacity 0.045.
- Masthead centred at top 24 px: "Folio Press", Cormorant Garamond 700, 16 px, uppercase, 0.30em, #1C1A17. Below it (10 px gap, 6 px apart) decorative pills "All" (active: #1C1A17 fill, #F4EFE4 text), "2025", "2024", "2023": JetBrains Mono 9.5 px uppercase 0.14em, padding 4px 11px, fully round, 1 px border rgba(28,26,23,0.16), text rgba(28,26,23,0.56).
- "← Back" at top 26 px, left 36 px: JetBrains Mono 10.5 px uppercase 0.14em, rgba(26,24,22,0.65), only in the detail view.
- Shelf: spines touching, standing on groundY = round(H × 0.845), running off both sides; under them a 64 px shadow band, rgba(38,29,18) at alpha 0.30, 0.15 at 3 px, 0.06 at 12 px, 0 at 40 px.
- Spines: cloth or paper with foil capitals reading head to tail, a woodblock emblem, raised bands or foil rules, "FOLIO" and the edition numeral in a keyline box, rubbed edges. Covers: quarter binding, a cloth strip, paper boards, the woodblock print. A pulled book shows its title below it in Cormorant Garamond italic 17 px, rgba(26,24,22,0.74).
- Spread: left column, padding-left 9.6vw, width min(470px, 36vw), vertically centred. Meta: JetBrains Mono 10 px uppercase 0.16em, rgba(28,26,23,0.48), 12 px below. Title: Cormorant Garamond 500, clamp(46px, 5.4vw, 76px), line-height 0.98, −0.02em, #191714, 20 px below. Description: Inter 14 px / 1.66, rgba(28,26,23,0.70), 30 px below. Then, 12 px apart, a "Read the Full Story" pill (JetBrains Mono 10 px 500 uppercase 0.15em, padding 12px 22px, 1 px border rgba(26,24,22,0.34); hover fills #1A1816 with #F4EFE4 text over 0.2 s) and a 38 px circle "→" (border rgba(26,24,22,0.26)). The book stands on the right.
- Library in shelf order. Fields: spine, colour, material, foil, emblem atlas cell (f = foil glyph, p = plate), bands, width w, height h, cover art, edition, category, year, description. Title = spine in Title Case; meta = "EDITION {ed} · {CATEGORY} · {year}".
  STILL WATER #1D5660 cloth gold 29f rules 76 0.91 glacier XVII LAKES 2024: Quiet alpine tarns and boathouse jetties recorded at first light, cut in cobalt line.
  HARBOR NOTES #1F2F58 cloth gold 7p raised 92 0.97 lighthouse I MARITIME 2023: Stone breakwaters, tidal basins, and timber wharves catalogued across twelve northern ports.
  TIMBER STUDY #C99A3B paper ink 10f rules 80 0.93 arch IV JOINERY 2024: Unpegged cedar structural joinery from Kyoto workshops to western Norway.
  NIGHT SHIFT #1C1C1F cloth gold 2f rules 86 1.00 moth II NOCTURNE 2023: Copperplate night flora and alpine cedar silhouettes pressed in deep olive ink.
  GREY HERON #E6DCC5 paper cobalt 9f rules 70 0.89 moth XVIII NATURALIST 2023: Wading birds of the northern estuaries, drawn in fine stipple from the hide.
  SALT PAVILION #9C4A27 cloth cream 25p none 84 0.95 arch III TRAVERTINE 2024: Desert travertine colonnades and quiet reflecting courtyards documented in winter light.
  GLACIER ATLAS #284A99 cloth silver 17f raised 96 0.99 glacier VI OBSERVATORY 2024: High-altitude astronomical domes and receding ridgelines carved in cobalt woodblock.
  ORCHARD HOUSE #1E5A3F cloth gold 31f rules 82 0.94 moth VIII BOTANY 2025: Glass conservatories and walled stone orchards drawn in fine stippled charcoal.
  LANTERN YEAR #6B2331 cloth gold 11p raised 78 0.96 lighthouse XIX HARBOUR 2025: Twelve months of harbour lamps, ferry lights and winter quays.
  STONE PIER #E8DFCA paper ink 26f rules 74 0.88 arch XIV COASTAL 2023: Granite tidal piers and weathered sea steps measured at low spring tide.
  MERIDIAN LINE #33465D cloth gold 18f rules 88 0.98 glacier X CARTOGRAPHY 2025: Celestial brass sextants, soundings, and winter star atlases.
  LUNAR MOTH #4F5F48 cloth gold 3f rules 90 0.96 moth V NATURALIST 2024: An archival copperplate naturalist folio examining wing geometry and pressed highland cedar.
  BASALT WALL #26272B cloth gold 19p raised 78 0.92 arch IX GEOLOGY 2024: Hexagonal volcanic cliffs and coastal concrete walls across western Iceland.
  THE LIGHTHOUSE #B5342A cloth cream 0f rules 94 0.97 lighthouse VII NORTH ATLANTIC 2025: A letterpress and woodblock study of granite maritime beacons and storm crossings along the northern shelf — pressed in vermilion ink on cotton rag.
  FROST GARDEN #1E3160 cloth silver 23f rules 80 0.93 glacier XXII WINTER 2025: Frozen glasshouses and frost ferns drawn on the coldest mornings of the year.
  DEEP CURRENT #1F5B57 cloth gold 15p raised 86 0.99 lighthouse XII EXPEDITION 2023: Drift buoys and timber expedition hulls charting the Faroe shelf.
  CANYON ARCH #B0532E cloth cream 16f rules 74 0.90 arch XI ARCHITECTURE 2025: Rammed-earth thresholds and sunlit stone passages carved into desert mesas.
  NORTH STAR #1B1B1E cloth gold 30f raised 90 0.97 glacier XV ASTRONOMY 2025: Polar observatories and engraved constellation plates on heavy rag.
  WILD THYME #D2A441 paper ink 4f rules 72 0.91 moth XX BOTANY 2024: Hillside herbs and dry-stone terraces pressed in olive ink.
  RED BEACON #A92F27 cloth gold 20p rules 84 0.95 lighthouse XVI MONOGRAPH 2025: Cast-iron coastal towers and fog signals of the Hebrides.
  IRON LEDGER #E4DAC2 paper ink 13f raised 78 0.94 arch XXI ARCHIVE 2023: Ledgers, locks and cast-iron fittings from a shuttered customs house.
  WINTER VESSEL #2A4C9E cloth cream 1f rules 88 0.98 glacier XIII ARCHIVE 2024: Clinker-built wooden cutters and northern fjord shelters over five winters.
  OAK & ASH #285E3A cloth gold 22f raised 80 0.92 moth XXIII WOODLAND 2024: Ancient oaks, ash groves and the joiners who still work them.
  SUN ROOM #6E2432 cloth gold 24p rules 86 0.96 arch XXIV INTERIORS 2025: Light-filled garden rooms and their travertine floors.
- Foils, six-stop linear gradients (shine): gold #6E5020 #D9B866 #F6E4A6 #A8823A #E9CF86 #7C5C26 (1); silver #7D8286 #D9DCDB #FFFFFF #A9AEB0 #ECEDEA #80858A (1); cream #E9DCC0 #F5EBD6 #EEE1C6 #F7EEDC #E6D7B8 #F2E6CD (0.35); ink #1F1B16 #2A241D #1D1914 #28221B #1F1B16 #231E18 (0); cobalt #203B8E #2A48A3 #22409A #2D4DAA #213E93 #2846A0 (0).

ASSETS
- cover_lighthouse.jpg, cover_glacier.jpg, cover_moth.jpg, cover_arch.jpg: 1024×1024 single-ink woodblock prints on pure white, multiplied onto the cover paper. Cover title inks: lighthouse #BF3826, glacier #1F3F86, moth #2B3426, arch #9C4F2B.
- emblems.png: 1536×768 atlas, 8×4 cells of 192 px, black where alpha = ink. Cells 0-31: lighthouse, ship, moon, moth, cedar, mountain-sun, wave, anchor, compass, heron, pine, lantern, acorn, key, quill, fish, arch, dome, sextant, hourglass, bell, owl, oak leaf, snowflake, sun, shell, bridge, beehive, tulip, swan, stars, pear.

HOW IT RENDERS
- Geometry: Hmax = min(H × 0.645, W × 0.42), u = Hmax / 580. Per book: spine width T = round(w·u), height hh = round(Hmax·h), board depth D = round(hh × 0.665). Eye height camY = groundY − Hmax − max(90, H × 0.13). Perspective 4200u at rest, 1850u pulled, 2300u in the spread. DPR = min(devicePixelRatio, 2).
- Each book: a wrapper (T × hh, placed by translate, its own perspective, perspective-origin 50% (camY − (groundY − hh)) px so every book shares one eye height) around a preserve-3d box that turns about its centre (origin T/2, hh/2, −D/2). Faces, backfaces hidden: spine canvas at z 0; head (T × D, rotateX(90deg) from its bottom edge; cloth head-cap, board edges, fine page lines over #EEE6D4 to #CFC4AC); fore-edge (translateZ(−D) rotateY(180deg); #D8CDB6 with a striped page stack #F3ECDD to #DCD1BA); cover canvas (left T, rotateY(90deg) from its left edge, made lazily).
- Seeded tileable 256 px noise (mulberry32): per-pixel grain, fbm fibre (cell 8, 3 octaves), fbm mottling (cell 64, 4 octaves), 1024 thresholds. Nothing depends on time.
- Spine canvas (at DPR): a cloth-colour base and a foil layer. Foil, top down from 4.5% H: a raised band (7.5u cord: shadow, highlight, shadow) or double rules (T 12-88%, 1.1u and 0.7u, 3.2u apart); the emblem, min(T × 0.60, 54u), from its atlas cell, foil-filled with source-in, or a foil plate (radius 8%) with the glyph cut out at 15% inset; a band or short rule; the title; a band or rules at 83.5% H; "FOLIO" (Inter 600 6.6u, tracking 1.6u) over the edition (Cormorant 700 12.5u) in a 17u × min(T × 0.62, 46u) keyline box 22u above the tail. Title: Cormorant 700 at min(T × 0.66, 62u), tracking 3.5%, rotated 90°, condensed to fit with scaleX ≤ 0.86 (shrink the font first if it would need < 0.5).
- Spine pixel pass: cloth weave on a 1.12 px over-under checker (× 1 + (weave − 0.85) × 0.62, threads varied by noise) or paper grain (±5%, fibre ±6%); mottling ±8%; deboss (up to −30%) where foil alpha 1 CSS px down-right is higher; wear within ~2.8 px of edges and ~10 px of corners plus scuffs, toward a rubbed colour (cloth halfway to rgb(214,204,186), paper darker), strength 0.75-1.25 per book; foil composited at its alpha, dropping to 35% in a speckle and fading with wear, brightness following weave and mottling × shine; rounded spine per column q: 0.70 + 0.42·sin(π·q^0.82) + 0.10·exp(−((q − 0.27)/0.10)²) − 0.22·(max(0, q − 0.75)/0.25)²; head-cap fold at 3-6.5 px, tail occlusion over the last 14 px (to −30%), head-edge light over 2.6 px. Corner radii 2.2 px top, 1.2 px bottom.
- Cover canvas (D × hh at 1.25 × DPR): paper #ECE4D1; cloth strip max(16u, T × 0.30) in the spine colour. Print multiplied, cover-cropped into x from strip + 8.5% D to D − 7.5% D, y 35.5-88% H. Title in the print's ink, Cormorant 700 at 0.158 D (shrunk to fit), tracking 2%, last word on its own line, line height 0.90, ending 4.5% H above the print; a 28u ink rule at 5.8% H; imprint "FOLIO PRESS · EDITION {ed}" in JetBrains Mono 500 7.6u, tracking 1.9u, rgba(40,32,24,0.55) at 95.2% H. Pixel pass: weave on the strip with a turn-over shadow and raised lip; paper grain and uneven ink pressure; hinge groove 4.2-7 px right of the strip (dark, then light); yellowed edges; rubbed corners toward rgb(196,186,168); key light from the upper left, 1.035 − 0.07 × (0.55·x/D + 0.45·y/H); 1.6 px highlight on top and fore-edge. Hero covers paint at boot, the rest in requestIdleCallback.
- Each frame is a pure function of state. Pull e: rotateY −107°·e (17° past facing so the page block and board edge show), translateZ (D/2 − 0.45T + 28u)·smoothstep(0, 0.7, e), perspective eased by smoothstep(0, 0.6, e), lift −11u·sin(πe)·(1 − 0.4e). Project the box's bottom corners through its perspective to get its on-screen width; lay slots left to right at that width plus 16u·e each side, so neighbours part exactly enough. Shift the row so the anchor book sits at anchor X and wrap positions modulo the row width (endless shelf). Snap resting spines to device pixels.
- Active-book shadows: a blurred rgb(30,21,12) rect at the projected width (opacity 0.42e, offset 20u/10u, blur 15u; in the spread 0.27, 30u/30u, 42u) and a radial contact shadow 18u tall laid along the projected bottom edge. The caption fades in by smoothstep(0.55, 1, e), 16u below.
- Detail: glide g moves the book to (0.695 W, 0.528 H), rotateY to −99° + sway, scale to 0.70 H / hh, perspective 2300u, perspective-origin y −0.30 hh. The shelf fades by 1 − smoothstep(0.30, 0.80, det) while scaling 1 + 0.62·zoom^1.7 around the opened book. A paper sheet (100deg #F7F3EA to #EEE8DB, dot speckle, fold shadow at its right edge, box-shadow −14px 6px 34px rgba(40,30,18,0.20)) hinged at the cover's left edge swings from −92° to 0 by smoothstep(0, 0.5, sheet) and grows by smoothstep(0.22, 1, sheet) to the full height plus 80 px and hingeX + 60 wide, shaded #2A2016 at 0.13·(angle/92)^1.6, then fades. Copy staggers in: meta and title smoothstep(0.10, 0.55) rising 16 px, description (0.30, 0.75) 14 px, actions (0.48, 0.95) 12 px; the pills fade over det 0-0.34.

INTERACTION
- Load: Lunar Moth pulled out, centred. Pointer-enter a spine (detail closed): it becomes the pulled book, anchored at its current x so it stays under the cursor while the row parts around it.
- Click a book: fill the spread with its meta, title and description and open the detail. "→" moves to the next book (wraps). "← Back" closes. The shelf ignores the pointer while det > 0.4. Rebuild on resize (160 ms debounce).

MOTION
- Live springs, 4 substeps per frame, dt clamped to 0.05 s: pull k 150, c 19; glide k 95, c 17; detail k 70, c 16.5. sheet = clamp(det × 1.15), sheet fade 1 − smoothstep(0.80, 0.99, det), zoom = det, copy = smoothstep(0.30, 1, det).

RECORDING MODE
- ?capture=1: fake cursor (40 px SVG arrow, path M5 3.5 L26 16.5 L16.5 18.8 L12.2 27.5 Z, fill #0B0C0E, 2.6 px white stroke), CTA transition off. window.__ready() is true once fonts and the five images are loaded and the shelf is built; window.__seek(t) renders the exact frame from closed-form springs s(τ) = 1 − e^(−ζωτ)(cos ω_dτ + (ζω/ω_d) sin ω_dτ), blended to exactly 1 by smoothstep(0.55·end, end, τ).
- Moth out 1 − s(t − 0.62; ω 9.5, ζ 0.86, end 0.62); Lighthouse pull s(t − 0.70; 9.0, 0.70, 0.78); anchor slides from Moth to Lighthouse at screen centre s(t − 0.70; 8.6, 1.0, 0.70); glide s(t − 1.66; 6.2, 0.84, 1.00); det smoothstep(1.78, 2.50); sheet easeInOutCubic((t − 1.62)/0.80); sheet fade smoothstep(2.42, 2.85); copy smoothstep(2.02, 2.95); zoom smoothstep(1.66, 2.42); sway −2.2°·smoothstep(2.6, 4.0); CTA fill smoothstep(3.05, 3.30).
- Cursor: rests on the Moth cover, glides (smoothstep 0.42-0.90, 14 px arc up) onto The Lighthouse spine, presses at 1.56 s (Gaussian, σ 0.045 s, scale 1 − 0.16·press), then glides (smoothstep 1.72-2.95, 26 px arc down) to the CTA. Without __seek the page loops this timeline every 4.4 s. Record 4.0 s at 60 fps.

QUALITY BAR
- 60 fps at DPR 2: pixel painting happens once at load; frames only set transforms and opacities.
- Spines read as real bound books: cloth weave, foil that catches light and breaks where rubbed, debossed edges, worn corners, a rounded spine.
- The pulled book is a solid box: cover, page block and board edge meet with no gaps, and it sits on the ground with a contact shadow.
- One element travels from shelf to spread; no cross-fade between copies.
- No glow, no neon, no glassmorphism, no stock photos.
```

### Asset prompts

#### cover_lighthouse.jpg (1024×1024, JPEG)
Vermilion woodblock print for the five sea volumes (Harbor Notes, Lantern Year, The Lighthouse, Deep Current, Red Beacon), multiplied onto the cover paper; made with any image model as a redraw of an earlier, smaller print (it also works with no reference attached), then the paper colour was divided out to pure white.

```text
Re-draw the attached woodblock print as a larger, more detailed SQUARE 1:1 print. Subject: a lighthouse with a keeper's cottage on a rocky headland at the left, a tall three-masted sailing ship at the right riding big curling waves, horizontal carved sky lines and billowing clouds. Recompose for a square frame: extend the sky above and the sea and rocks below so the scene fills the square edge to edge. Style: hand-carved woodblock / linocut, crisp gouge marks, fine parallel hatching, slight uneven ink pressure. Palette: one vermilion ink #C63A28 on warm off-white cotton paper #F3EEE3; no other colours. Full-bleed scene, no border frame, no text, no letters, no labels, no logos, no signature. It is printed on a hardcover book cover and shown at about 300 px wide and also large in a detail view, so keep the carving crisp and readable.
```

#### cover_glacier.jpg (1024×1024, JPEG)
Cobalt woodblock print for the six mountain and sky volumes (Still Water, Glacier Atlas, Meridian Line, Frost Garden, North Star, Winter Vessel); same method and post-step as the lighthouse print.

```text
Re-draw the attached woodblock print as a larger, more detailed SQUARE 1:1 print. Subject: jagged snowy mountain ridges with an astronomical observatory dome on a rocky outcrop at the right, under a night sky filled with stars joined by thin constellation lines. Recompose for a square frame: more starry sky above and more carved rock and snow below so the scene fills the square edge to edge. Style: hand-carved woodblock / linocut printed as a solid ink block where the sky is solid ink and the stars, constellation lines and snow highlights are the bare paper; crisp gouge marks and fine hatching on the rock faces. Palette: one cobalt ink #1F3F86 on warm off-white cotton paper #F3EEE3; no other colours. Full-bleed, no border frame, no text, no letters, no labels, no logos, no signature. It is printed on a hardcover book cover and shown at about 300 px wide and also large in a detail view, so keep the carving crisp and readable.
```

#### cover_moth.jpg (1024×1024, JPEG)
Graphite and olive engraving for the six natural-history volumes (Night Shift, Grey Heron, Orchard House, Lunar Moth, Wild Thyme, Oak & Ash); same method and post-step.

```text
Re-draw the attached print as a larger, more detailed SQUARE 1:1 print. Subject: a luna moth seen from above with wings spread, centred, with long trailing hind-wing tails, flanked on the left and right by two upright sprigs of cedar fronds. Recompose for a square frame: the moth large in the upper-middle, the cedar sprigs rising from the bottom edge, filling the square. Style: fine copperplate engraving and woodblock stipple, dense dot shading on the wings, crisp carved lines, slight uneven ink pressure. Palette: graphite black ink #2A2A27 for the moth and deep olive ink #3D4A35 for the cedar on warm off-white cotton paper #F3EEE3; no other colours. No border frame, no text, no letters, no labels, no logos, no signature. It is printed on a hardcover book cover and shown at about 300 px wide and also large in a detail view, so keep the lines crisp and readable.
```

#### cover_arch.jpg (1024×1024, JPEG)
Terracotta linocut for the seven stone and architecture volumes (Timber Study, Salt Pavilion, Stone Pier, Basalt Wall, Canyon Arch, Iron Ledger, Sun Room); same method and post-step.

```text
Re-draw the attached print as a larger, more detailed SQUARE 1:1 print. Subject: a tall round stone arch doorway set in a wall of large travertine blocks, low steps leading down to a still reflecting pool in the foreground that mirrors the arch, seen straight on. Recompose for a square frame: more wall above the arch and more pool and steps below so the scene fills the square edge to edge. Style: hand-carved linocut / woodblock with fine parallel carved lines for stone texture and water, crisp gouge marks, slight uneven ink pressure. Palette: one terracotta ink #A0522D on warm off-white cotton paper #F3EEE3; no other colours. Full-bleed, no border frame, no text, no letters, no labels, no logos, no signature. It is printed on a hardcover book cover and shown at about 300 px wide and also large in a detail view, so keep the carving crisp and readable.
```

#### emblems.png (1536×768, PNG with alpha)
32 woodblock emblems that the page tints with foil gradients for the spine stamps; made with any image model as two 1024×1024 specimen sheets (sheet A with cover_lighthouse.jpg attached as the style reference, sheet B with cover_arch.jpg), then each sheet was cut into its 4×4 cells, ink darkness turned into alpha over pure black, each glyph centred in a 192 px cell, sheet A packed into rows 1-2 and sheet B into rows 3-4.

```text
A specimen sheet of sixteen small woodblock emblems arranged in a strict 4 x 4 grid, every emblem the same size, centred in its own cell, with wide empty white gutters between cells so no two emblems touch. The sixteen emblems, row by row: [LIST]. Style: bold hand-carved linocut stamps in the same carving style as the attached print, chunky simple shapes with a few carved gouge lines, designed to stay readable when foil-stamped very small (about 40 px) on a cloth book spine. Palette: solid black ink #111111 on plain white paper #FFFFFF only. No frames or borders around the emblems, no text, no letters, no numbers, no labels, no logos.

Sheet A list: lighthouse, three-masted sailing ship, crescent moon with two stars, luna moth, cedar sprig, mountain peak with a rising sun, curling ocean wave, anchor, compass rose, standing heron, pine tree, ship's lantern, acorn, old iron key, quill feather, leaping fish.

Sheet B list: round stone arch, observatory dome, brass sextant, hourglass, ship's bell, owl, oak leaf, snowflake, sun with rays, scallop shell, arched stone bridge, beehive, tulip, swan, cluster of five stars, pear.
```
