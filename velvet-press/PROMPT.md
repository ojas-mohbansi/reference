## 07 · Velvet Press
> A dark record-label hero on a studio plinth. Each 180g pressing flips in as a 3D sleeve, then its translucent disc rolls out and spins under a tonearm that drops and tracks, while the wall glow and a live waveform take on the record's colour. Click a sleeve thumbnail to jump to that record.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework, plain HTML/CSS/JavaScript with one 2D canvas and no WebGL) for Velvet Press, a small label that presses 180g translucent colour vinyl. It loads Google Fonts Inter 400/500/600/700 and these images from assets/: velvet_plinth_plate.jpg, sleeve_cobalt.jpg, sleeve_tangerine.jpg, sleeve_ruby.jpg, vinyl_cobalt.png, vinyl_tangerine.png, vinyl_ruby.png and vinyl_tonearm.png.

LOOK
- Page: background #090A0D, text #F2F1EC, Inter everywhere.
- Hero (section.stage): 100vh, min-height 760px, overflow hidden, user-select none. The plinth photograph fills it like object-fit cover, in a wrapper sized width max(100vw, 179.17vh), height max(100vh, 55.81vw), centred with translate(-50%, -50%). It shows a near-black studio wall, a warm spotlight beam falling from the top and a low matte-black plinth slab in the right half.
- Glow: a 580×580 circle at left 73%, top 50% (centred), filter blur(85px), above the photo and below the record. Its colour is the current record's rim colour.
- Header: absolute, 88px tall, padding 0 56px, space-between. Left: "Velvet Press" (24px, 500, letter-spacing −0.02em). Right: a nav with a 36px gap, 16px 400 #8B8E96, containing "Records" (active: #F2F1EC, 500), "Mastering" and "Cart (0)".
- Telemetry at left 56px, top 138px: a baseline-aligned row (18px gap) with the speed "33.3" (74px, 500, −0.04em, line-height 0.92, #ECEBE4) and the label "Midnight Tide — Sora Takahashi" (16px, #878A92). 10px below it sits a 440×64 canvas (880×128 backing store) for the waveform.
- Manifesto at left 56px, bottom 52px, 520px wide: h1 "Analog sound pressed" / "in translucent color" (two lines, 46px, 500, line-height 1.12, −0.025em, 24px margin below). Under it a row with a 22px gap: the button "Buy vinyl — $38" (padding 15px 28px, radius 8px, #F4F3EE fill, #111317 text, 600 16px) and the edition note "180g cobalt marbled edition" (16px, #878A92).
- Turntable layer: absolute inset 0, perspective 1400px. Three pieces are anchored at left 50%, top 48%, each centred with translate(-50%, -50%) before its own offsets.
  - Sleeve: 472×472, radius 3px, overflow hidden, box-shadow 0 38px 66px rgba(0,0,0,.88) plus inset 1.5px 1px 0 rgba(255,255,255,.24) for a lit top-left edge, and a sheen over the art: linear-gradient(125deg, rgba(255,255,255,.18) 0%, transparent 45%). z 22.
  - Disc: a 464×464 wrapper behind the sleeve (z 16). The disc image has filter brightness(1.08) saturate(1.26) drop-shadow(0 28px 48px rgba(0,0,0,.78)). A round glint layer at inset 4px sits on top of it: conic-gradient(from 0deg, transparent 0deg, rgba(255,255,255,.28) 26deg, transparent 58deg, transparent 180deg, rgba(255,255,255,.22) 206deg, transparent 242deg), mix-blend-mode screen, opacity .78.
  - Tonearm: the PNG at height 420px, z 28 (in front of the sleeve), transform-origin 50% 14% (its pivot), filter brightness(1.10) contrast(1.08) drop-shadow(0 22px 28px rgba(0,0,0,.75)).
- Dock at right 56px, bottom 50px, 16px gap: three 82×82 sleeve thumbnails (radius 6px, shadow 0 18px 34px rgba(0,0,0,.65), opacity .52, opacity and transform transitions of .3s). The active one has opacity 1, translateY(−6px), shadow 0 24px 42px rgba(0,0,0,.82) and a 2px #F4F3EE ring.
- Releases, in order:
  1. "Midnight Tide — Sora Takahashi", "33.3", "180g cobalt marbled edition", rim #1E66FF, wave #468BFF.
  2. "Solar Drift — Kora & The Sun", "45.0", "180g tangerine splatter edition", rim #F05A22, wave #FF7540.
  3. "Afterglow — Mina Del Rey", "33.3", "180g translucent ruby edition", rim #D81E64, wave #FF4C90.
- Catalog (#catalog; max-width 1220px, padding 112px 48px): h2 "Autumn 180g Pressings" (46px, 500, −0.03em), then the lead "Half-speed lacquer mastered directly from quarter-inch studio tape, numbered to 500 copies per color run." (17px, #8B8E96, max-width 520px, line-height 1.6, 52px margin below). Below that, a 3-column grid with a 28px gap. Each card is #111318 with a 1px rgba(255,255,255,.09) border, radius 14px and padding 26px, and holds square sleeve art (radius 6px), a 22px 500 title, a 14px #8B8E96 artist line, 14px #B4B7BF spec text (line-height 1.6), then a 20px 500 price and an "Add LP" button (padding 11px 20px, radius 8px, #F4F3EE on #111317, 600 14px):
  - Midnight Tide / "Sora Takahashi · 33.3 RPM" / "180g translucent cobalt marbled wax in heavyweight tip-on linen gatefold jacket with anti-static rice paper sleeve." / $38
  - Solar Drift / "Kora & The Sun · 45.0 RPM" / "Audiophile 45 RPM cut on translucent tangerine splatter vinyl for wide dynamic headroom and silky transient response." / $42
  - Afterglow / "Mina Del Rey · 33.3 RPM" / "Deep ruby translucent virgin vinyl compound pressed in Amsterdam with full 12-page studio photography booklet." / $38
- Mastering band (#mastering): background #0E1014 with 1px rgba(255,255,255,.08) rules top and bottom. h2 "Built For Reference Cartridges", lead "Every disc is individually optical-checked and vacuum-cleaned before leaving the pressing plant.", then 4 columns with a 28px gap. Each column has a 1px rgba(255,255,255,.14) top rule, 22px top padding, a 36px 500 figure (−0.03em) and a 14px #8B8E96 line: 180 g / Virgin color PVC pellets with zero recycled regrind noise floor; 0.5× / Half-speed Neumann VMS-80 lathe cutting for crisp high frequencies; 500 / Hand-stamped numbered copies per first edition color run; 1/4" / All-analog Studer A800 master tape signal chain.
- Footer (padding 52px 48px, 14px #747881): "Velvet Press" (#F2F1EC, 500) on the left, "© 2026 Velvet Press Records · Tokyo · Amsterdam · Los Angeles" on the right.
- Below 960px the grids become one column and sections pad 72px 24px.

ASSETS
- velvet_plinth_plate.jpg, 1376×768: the dark studio backdrop with the empty plinth.
- sleeve_cobalt.jpg, sleeve_tangerine.jpg, sleeve_ruby.jpg, 900×900: the three album covers, used by the hero sleeve, the dock and the catalog cards.
- vinyl_cobalt.png, vinyl_tangerine.png, vinyl_ruby.png, about 478×479, transparent PNG: each disc seen from straight above, with a cream "VELVET 01/02/03" label.
- vinyl_tonearm.png, 114×476, transparent PNG: a chrome tonearm seen from above, pivot at the top and headshell at the bottom.
See the asset prompts below.

HOW IT RENDERS
- One function renderAt(t) sets every transform, opacity, colour and the canvas for time t in seconds. Live mode calls it each requestAnimationFrame with elapsed time plus an offset. Recording mode calls it from window.__seek.
- Layer order, back to front: photo, glow (z 4), disc (16), sleeve (22), tonearm (28), copy and dock (30–40). The sleeve's 3D flip comes from rotateY inside the 1400px perspective of the turntable layer.
- When the release index changes, swap the speed, label, edition note, sleeve src and disc src, and move the active class in the dock.
- The disc image spins inside its wrapper. The glint layer is a sibling of the image, so it does not take the spin: it only rocks by sin(1.4t)·18°. The highlight stays roughly where the light is while the grooves turn under it.
- Waveform: clear the 880×128 canvas and stroke one polyline, x from 0 to 880 in steps of 3. nx = x/880; env = sin(min(1, 5·nx)·π/2)·exp(−2.6·nx); amp = (4 + armEng·52·(0.7 + 0.3·sin(12.5t)))·env; y = 64 + sin(54·nx − 18t)·amp·(0.62 + 0.38·cos(21·nx + 9.5t)). Stroke it in the release's wave colour, lineWidth 3, with shadowBlur armEng·12 in the same colour. With the arm up it is a near-flat line. With the arm down it swells at the left and decays to the right.

INTERACTION
- Clicking a dock thumbnail moves the clock offset so the show lands 0.8 s into that release (sleeve in, disc halfway out), and the loop carries on from there.
- "Buy vinyl — $38" and every "Add LP" add one to the cart. The nav reads "Cart (n)", and the pressed button reads "Added to crate" for 1.3 s before its label comes back.
- Nav links jump to #catalog and #mastering with smooth scrolling. There is no hover or scroll animation, and the hero autoplays forever.

MOTION
- A 9 s loop: STEP = 3.0 s per release. cyc = t mod 9, idx = floor(cyc/3), next = (idx + 1) mod 3, lt = cyc − idx·3. ease is inOutCubic (4x³ below 0.5, else 1 − (−2x + 2)³/2), with its input clamped to 0–1.
- Phases: enterFlip = ease(lt/0.42); exitFlip = ease((lt − 2.62)/0.38); pullOut = ease((lt − 0.14)/0.56); pullIn = ease((lt − 2.18)/0.52); open = pullOut·(1 − pullIn); armEng = ease((lt − 0.56)/0.30)·(1 − ease((lt − 2.02)/0.24)).
- Sleeve: rotY = (1 − enterFlip)·−32 + exitFlip·34 + open·−6 degrees; x = lerp(225, 148, open) + (1 − enterFlip)·70 − exitFlip·85 px; y = 34px; opacity = enterFlip·(1 − 0.9·exitFlip); transform translate3d(x, 34px, 0) rotateY(rotY) scale(lerp(0.95, 1.02, armEng)). It swings in from the right turned −32°, holds at −6° and shifts 77px left while the record is out, then swings off to the left at +34° as it fades.
- Disc: x = lerp(218, 428, open) px, y 34px, opacity clamp(open·2.2)·(1 − exitFlip), scale lerp(0.94, 1.02, armEng). The image is rotated by t·98° (98° per second; t·132° on the 45 RPM release) plus open·65°, so it rolls as it slides out of the sleeve and back in.
- Tonearm: translate3d(655px, 14px, 0) from the anchor, then rotate(lerp(−6, 23, armEng) + trackIn) degrees, where trackIn = armEng·clamp((lt − 0.85)/1.2)·3.5. It swings onto the record, then creeps 3.5° inward as it tracks.
- Glow: its colour mixes the current rim into the next with ease((lt − 2.48)/0.5); opacity lerp(0.18, 0.52, armEng); scale lerp(0.85, 1.18, armEng). The plinth photo scales lerp(1.0, 1.045, armEng), a slow push-in while the record plays.
- Per release: sleeve flips in 0–0.42 s; disc slides out 0.14–0.70 s; arm drops 0.56–0.86 s and tracks from 0.85 s; arm lifts 2.02–2.26 s; disc slides back 2.18–2.70 s; glow turns to the next colour 2.48–2.98 s; sleeve flips out 2.62–3.00 s.

RECORDING MODE
- ?capture=1 stops the animation loop and renders t = 1.3 once. window.__seek(t) calls renderAt(t), a pure function of t. window.__ready() returns true when every <img> is complete with naturalWidth > 0. Record t = 0 to 9.0 s at 60 fps at 1440×900 (one full loop of all three releases). There is no fake cursor.

QUALITY BAR
- 60 fps on a laptop at devicePixelRatio 2. Only transforms, opacity, one background colour and one small canvas change per frame.
- The sleeve flip must read as a real card turning in perspective, keeping its shadow and lit edge. The disc must look like coloured translucent vinyl with visible grooves, never a flat circle.
- The glint must stay put while the disc spins under it. The arm must land on the record and pivot from its base.
- A release swap must never flash an empty frame: preload all three disc PNGs (only the first is in the DOM at load).
- No extra badges, pills or labels. Show only the copy listed above.
```

### Asset prompts

#### velvet_plinth_plate.jpg (1376×768, JPEG)
The hero backdrop: an empty plinth in a dark studio, shown like object-fit cover behind the whole hero. The sleeve, disc and tonearm are placed over it by CSS. Any image model, 16:9.

```text
Photorealistic low-key product-studio photograph, 16:9 landscape, used full-bleed as a dark website hero background, with nothing standing on the plinth. A continuous matte charcoal plaster wall, nearly black at the edges and corners (#020606 to #1D2323), meets a dark concrete floor (#191A15) at a soft horizon line about 77% down the frame. A single narrow warm spotlight shines from above the top edge: a soft diagonal shaft of light (brightest #8A6A45, falling to #2B281F) enters the top edge at about 40% across and slants down and to the right, glowing on the wall and fading out just above the plinth. In the right half stands a low, wide rectangular plinth of matte black stone, from about 50% to 92% of the frame width, its top surface at about 69% of the frame height and its front face down to about 87%. A bevelled top front edge catches a thin warm highlight from the spotlight, with a soft contact shadow on the floor. The left half is empty dark wall and floor for text. Deep blacks that still show subtle plaster texture, no haze, no particles, no props, no text, no logos.
```

#### sleeve_cobalt.jpg, sleeve_tangerine.jpg, sleeve_ruby.jpg (900×900 each, JPEG, 3 covers)
The three album covers. The page uses each as the hero sleeve, a dock thumbnail and a catalog card image. Any image model, 1:1. Generate the three with the same type treatment.

```text
Square 1:1 album cover artwork, flat to the frame and filling it edge to edge (no record, no mockup, no frame, no drop shadow, no border). Gallery-grade graphic design for a small vinyl label. Title in clean sans-serif capitals, top-left with a generous margin, set in two lines where shown. A tiny catalogue line in small sans-serif capitals at the bottom-left reads "VELVET PRESS · {N}". Nothing else is written on the cover.

THE THREE COVERS:
01 Midnight Tide (sleeve_cobalt.jpg), N = 01: title "MIDNIGHT / TIDE" in black regular-weight capitals on a warm cream ground (#F0E8D1). The art is layered paper-cut ribbon waves in saturated cobalt blue (#164FD4) and cream that sweep in from the top right and fill the lower two thirds, with crisp cut-paper edges, thin parallel bands and soft shadows between the layers, like a sculpted paper relief photographed flat.
02 Solar Drift (sleeve_tangerine.jpg), N = 02: title "SOLAR / DRIFT" in heavy bold capitals in dark brown (#6D2D23) on a cream paper ground (#F1E5CB). The art is a red-orange sun disc (#ED250E) in the centre, overlapped by four tangerine and amber quarter-circle arcs (#FE6829, #F7A41E) that turn around it like a pinwheel. The colours overprint where shapes overlap, with fine risograph grain and slight misregistration.
03 Afterglow (sleeve_ruby.jpg), N = 03: title "AFTERGLOW" in white light-weight capitals on one line. The art is a full-bleed close-up of softly draped satin in deep ruby and fuchsia (shadows #370F29 and #480315, mids #B11940, highlights a pale dusty pink #E8B7C3), lit by one soft studio light so the folds glow. The catalogue line is white.
```

#### vinyl_cobalt.png, vinyl_tangerine.png, vinyl_ruby.png (about 478×479 each, transparent PNG, 3 discs)
The record that slides out of the sleeve and spins. Generate each disc on pure white, then cut it out with a local background-removal tool and crop it to the disc with an 8 px transparent margin. The spindle hole stays filled; the page adds the drop shadow and the glint. Any image model, 1:1.

```text
Straight-down 90-degree overhead studio product photograph of a single 12-inch vinyl record lying flat, perfectly circular and centred, filling about 90% of the frame, on a PURE SOLID FLAT WHITE (#FFFFFF) background with ZERO ground shadow. The record is pressed in translucent coloured vinyl ({COLOUR}): fine concentric grooves catch soft light across the whole surface, the lead-out band near the label is smooth, and the edge rim is slightly brighter where light passes through. A matte cream paper centre label (#F3F0DF), about a third of the record's diameter, reads "VELVET" in bold dark grey sans-serif capitals above-left of a small white spindle hole, with the number "{NN}" in the same type to the right of the hole. Even soft top lighting, no reflections of a room, no sleeve, no turntable, no other objects, no extra text. Razor-sharp, crisp circular silhouette.

THE THREE DISCS:
vinyl_cobalt.png, NN = 01, COLOUR = cobalt blue marbled vinyl (#0058C2 base with darker navy swirls and lighter sky-blue streaks through it)
vinyl_tangerine.png, NN = 02, COLOUR = tangerine orange vinyl (#FB910A, deeper #F37600 near the label) with short dark red-orange splatter flecks scattered across it
vinyl_ruby.png, NN = 03, COLOUR = deep ruby translucent vinyl (#AF0A42, darker #84062C in the grooves)
```

#### vinyl_tonearm.png (114×476, transparent PNG)
The tonearm that swings onto the record. The page rotates it around a point 14% down from its top, so the pivot must sit there. Generate on pure white, cut it out with a local background-removal tool and crop it with an 8 px transparent margin. Any image model, tall 1:4 frame, or a square frame cropped.

```text
Straight-down 90-degree overhead studio product photograph of a single high-end turntable tonearm, isolated, lying perfectly vertical in the frame on a PURE SOLID FLAT WHITE (#FFFFFF) background with ZERO ground shadow. From top to bottom: a short stub with a polished brushed-steel cylindrical counterweight at the very top; just below it the pivot bearing, a round brushed-steel gimbal ring with a curved black rubber cueing rest sweeping out to the left and a thin lever with a small black tip angling out to the right, its centre about 14% down from the top of the tonearm; then a long straight polished chrome arm tube running down the centre; and at the bottom a silver collar into a black headshell with a small cartridge held by two silver screws and a short black finger lift pointing to the right. Bright specular highlights along the chrome tube, crisp machined detail, soft even light from above. Razor-sharp edges, generous white margin, no platter, no record, no base plate, no text.
```
