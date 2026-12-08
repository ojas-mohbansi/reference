## 09 · Knurl Field
> An overhead photograph of an aluminium pocket synthesizer that comes alive: the four photographed knobs turn, the screen runs a live oscilloscope, keys light up in sequence with a speaker pulse, and the camera pushes in on the knobs and then the keys across three sound modes. Tap any key to play a real note.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework, plain HTML/CSS/JavaScript with 2D canvases and the Web Audio API, no WebGL) for Knurl Field, an anodized aluminium pocket synthesizer. It loads Google Fonts Inter 400/500/600/700 and one image from assets/: knurl_synth_plate.jpg. Every moving part of the device is a canvas or div laid over that photograph at fixed percentages. Serve the page over http rather than file://, since the knobs are drawn from the photo into canvases.

LOOK
- Page: background #EAE6DE, text #202124, Inter everywhere.
- Hero (section.stage): 100vh, min-height 760px, overflow hidden, background #DED8CC, user-select none.
- Photo wrapper (#photoStage): absolute at left 50%, top 50%, width max(100vw, 179.17vh), height max(100vh, 55.81vw), so it keeps the photo's 1376:768 aspect and always covers the hero. The photo fills it (object-fit cover). Every overlay below lives inside this wrapper and is positioned in % of it, so it stays locked to the hardware at any viewport size and any zoom.
- Overlays, in % of the wrapper:
  - Speaker rings: a canvas (240×240 backing) at left 22.8%, top 30.8%, width 13.5%, height 24.0%, over the drilled speaker grille.
  - Screen: a slot at left 34.45%, top 32.35%, width 15.65%, height 15.25%, radius 5px, overflow hidden, holding a canvas with a 480×260 backing store. Over it, a glass reflection: linear-gradient(132deg, rgba(255,255,255,.16) 0%, transparent 44%).
  - Knobs: four round canvases (120×120 backing), each width 4.55% and height 8.15% (square on the photo), centred on (54.1%, 39.5%), (60.0%, 39.5%), (65.8%, 39.5%) and (71.7%, 39.5%), radius 50%, box-shadow 0 2px 6px rgba(0,0,0,.18).
  - Keys: ten press overlays over the bottom key row, each width 4.45% and height 8.4%, centred at left (28.2 + i·4.86)%, top 66.4%, radius 4px, opacity 0 with a 0.06s opacity transition. Each has the fill linear-gradient(180deg, rgba(20,18,14,.28) 0%, rgba(20,18,14,.06) 55%, rgba(255,95,36,.16) 100%) and the inset shadow 0 4px 8px rgba(0,0,0,.34), so a lit key looks pushed down. Each holds an 8px LED at bottom 14%, centred, #FF551E with a glow of 0 0 14px 4px rgba(255,85,30,.92).
  - Cursor: a 26×26 SVG arrow (path M4 2 L4 20 L9 15.5 L13.2 22 L15.6 20.6 L11.4 14.2 L18.5 14.2 Z, fill #18191D, 1.6px white stroke, drop-shadow(0 6px 10px rgba(0,0,0,.34))). It sits inside the wrapper so it zooms with the camera, and it is always shown.
- Brand at left 52px, top 42px: a 14px #FF4D1A dot, then 16px later "Knurl Field" (56px, 700, −0.03em, line-height 1). Under it, 10px down and indented 30px, "Anodized aluminum pocket synthesizer, 4-track tape loop" (20px, 400, #565654).
- Top right (right 52px, top 44px, 22px gap): "$490" (40px, 500, −0.02em), then the "Order unit" button linking to #preorder (padding 17px 30px, radius 8px, #FF4D1A fill, white text, 600 18px).
- Bottom left (left 52px, bottom 44px, 36px gap): three mode buttons, "Warm saw", "Glass FM" and "Tape chord" (500 20px, #636360, 8px bottom padding, a 2.5px transparent bottom border, 0.25s colour transitions). The active one turns #1E1F22 with a #FF4D1A underline.
- Bottom right (right 52px, bottom 44px): the button "Tap any key to play live synth" (padding 10px 18px, radius 8px, 1px rgba(32,33,36,.22) border, rgba(255,255,255,.58) fill, backdrop-filter blur(8px), 500 14px).
- Signal path section (max-width 1220px, padding 112px 48px): h2 "CNC-Milled Signal Path" (48px, 700, −0.03em, line-height 1.05) and the lead "Carved from a solid billet of bead-blasted 6061 aluminum with four color-anodized Hall-effect encoders and 24-hour USB-C battery life." (17px, #565654, max-width 540px, line-height 1.6). Under them, 3 cards (28px gap, #F5F2EC, 1px rgba(32,33,36,.1) border, radius 14px, padding 32px, 22px 600 headings, 15px #565654 text): "Three synthesis engines" / "Switch instantly between dual-oscillator Warm Saw, 4-operator Glass FM, and dusty polyphonic Tape Chord memory."; "Four-track stereo tape" / "Overdub loops up to six minutes per track with variable speed pitch-shifting and tactile reverse scrubbing."; "Low-profile scissor switches" / "Custom 1.8 mm travel mechanical keys with warm recessed LEDs and crisp tactile snap across two octaves."
- Specs band (#1C1D20, text #F2F0EB): h2 "Technical Specifications" and the lead "Engineered in Stockholm for backpacks, flight trays, and desk rigs." (#96989E). Under them, rows on a grid of 280px and 1fr (32px gap, 22px vertical padding, 1px rgba(255,255,255,.12) rules, a rgba(255,255,255,.14) rule on top, 16px, labels #96989E): Enclosure / CNC bead-blasted 6061-T6 aluminum unibody, 14 mm thin; Encoders / 4 diamond-knurled anodized aluminum endless rotary encoders; Display / High-contrast 2.1" monochrome + amber/blue OLED oscilloscope; Audio I/O / 3.5 mm stereo line out, stereo line/mic in, USB-C audio & MIDI; Battery / 24 hours continuous play via rechargeable Li-Po cell; Weight / 310 g including woven orange braided 3.5 mm studio cable.
- Preorder (#preorder): a card (#F5F2EC, radius 18px, padding 48px, 1px rgba(32,33,36,.1) border, space-between) with "Batch 04 Ships In December" (34px, 700, −0.025em), "Includes Knurl Field unit, braided orange studio cable, molded felt sleeve, and 2-year hardware warranty." (16px, #565654) and the button "Reserve Unit — $490".
- Footer (#141518, #8A8C92, padding 48px, 14px): "Knurl Instruments" (#F2F0EB) on the left, "© 2026 Knurl Audio AB · Stockholm, Sweden" on the right.
- Below 960px the cards and spec rows stack and sections pad 72px 24px.

ASSETS
- knurl_synth_plate.jpg, 1376×768: an overhead studio photograph of the synth on warm grey paper, with a blank black screen, four anodized knobs, two rows of keycaps and an orange braided cable. Every overlay coordinate above is calibrated to it. See the asset prompt below.

HOW IT RENDERS
- One function renderAt(t) draws everything for time t in seconds. Live mode calls it each requestAnimationFrame with elapsed time plus an offset. Recording mode calls it from window.__seek.
- Knob baking (once, when the photo has loaded): for each knob, clip a circle of radius 58 at (60, 60) and drawImage the photo's square source rect centred on the knob centre (0.541, 0.600, 0.658 or 0.717 × naturalWidth; 0.395 × naturalHeight) with half-size 0.0225 × naturalWidth into 0..120. Then paint a white indicator bar, rgba(255,255,255,.95), with fillRect(57, 12, 6, 26). The real photographed knob turns, with no drawn stand-in.
- Patches: WARM SAW, colour #FF5B22, freq 2.3, harm 5.2, sequence [0, 2, 4, 5, 7, 5, 4, 2]; GLASS FM, #4B95FF, 3.8, 9.0, [3, 6, 8, 9, 6, 4, 7, 5]; TAPE CHORD, #F6C038, 1.6, 3.4, [1, 4, 7, 9, 7, 4, 3, 0].
- Beat clock: beatF = 4.8t, beat = floor(beatF), beatFrac = beatF − beat. The lit key is seq[beat mod 8]. In Tape chord, seq[(beat + 2) mod 8] is lit as well, so two keys light together.
- Screen: fill #07080A, write the patch name in 600 16px Inter at rgba(255,255,255,.45) at (22, 34), and draw a 5.5px dot in the patch colour at (452, 28). The trace, for x from 18 to 462 in steps of 2: nx = (x − 18)/444; env = sin(π·nx); carrier = sin(2π·freq·nx + 8.5t); fm = sin(2π·harm·nx − 16t)·(0.40 + 0.52·mod), with mod = 0.5 + 0.5·sin(2.1t + 1.8p); noteKick = 0.72 + 0.38·exp(−4·beatFrac); y = 140 + (0.55·carrier + 0.65·fm)·76·env·noteKick. Stroke it in the patch colour, lineWidth 3.8, round caps, shadowBlur 16 in the same colour, so it glows like a phosphor trace and jumps on each beat.
- Speaker: clear the 240×240 canvas and draw two rings at (120, 120). For r = 0 and 1, rp = (beatFrac + 0.5r) mod 1; radius 36 + 76·rp, stroke the patch colour at alpha (1 − rp)·0.42, lineWidth 2.5. They pulse outward from the grille on every beat.
- Knob angles in degrees, with p as the patch index: sin(1.9t + 1.8p)·135; cos(2.2t + 1.1p)·115 − 20; sin(1.4t + 2.4p)·95 + 35; cos(1.1t + 1.5p)·110.
- Sound (Web Audio, created on the first tap): the notes are C4 D4 E4 F4 G4 A4 B4 C5 D5 E5 (261.63, 293.66, 329.63, 349.23, 392.00, 440.00, 493.88, 523.25, 587.33, 659.25 Hz). Each note is one oscillator, sawtooth in Warm saw, triangle in Glass FM and sine in Tape chord, with gain 0.001 ramping exponentially to 0.14 in 20 ms and down to 0.0001 by 0.45 s, stopping at 0.46 s.

INTERACTION
- Clicking key i plays note i in the current patch and sets the bottom-right button to "Played note N". Clicking that button plays note 5 (G4).
- Clicking a mode button moves the clock offset so the show lands 0.4 s into that patch's act, and the loop carries on from there.
- "Reserve Unit — $490" changes its label to "Batch 04 spot reserved". "Order unit" scrolls smoothly to #preorder. The hero autoplays forever. The key lights and knob turns are visual only; sound plays only on a tap.

MOTION
- A 9 s loop: STEP = 3.0 s per patch. cyc = t mod 9, p = floor(cyc/3), and the mode underline follows p. ease is inOutCubic (4x³ below 0.5, else 1 − (−2x + 2)³/2), with its input clamped to 0–1.
- Camera, three acts: toMacro = ease((cyc − 2.35)/0.85); toKeys = ease((cyc − 5.45)/0.85); backOut = ease((cyc − 8.10)/0.85). Nested lerps go wide, then to the knobs, then to the keys, then back to wide: scale 1.01 → 1.28 → 1.22 → 1.01; x 0 → −82 → 68 → 0 px; y 0 → 16 → −24 → 0 px; rotate 0 → −1.3 → 0.9 → 0°. Apply translate(-50%, -50%) translate3d(x, y, 0) scale(s) rotate(r) to the wrapper. The knob push runs 2.35–3.20 s and the key move 5.45–6.30 s, each starting just before the patch changes at 3 s and 6 s; the pull back to wide runs 8.10–8.95 s.
- Cursor: it hops to the lit key on every beat, at ((0.282 + key·0.0486)·W, 0.675·H), where W and H are the wrapper's size (about 1612×900 at 1440×900). During the knob act it glides to the first knob (the second in Glass FM) at (0.541·W or 0.600·W, 0.398·H + sin(4t)·14) and bobs there. The mix is lerp(key, knob, toMacro·(1 − toKeys)).

RECORDING MODE
- ?capture=1 stops the animation loop and renders t = 1.0 once. window.__seek(t) calls renderAt(t), a pure function of t. window.__ready() returns true once the photo is loaded. Record t = 0 to 9.0 s at 60 fps at 1440×900 (one full loop of all three patches and camera acts).

QUALITY BAR
- 60 fps on a laptop at devicePixelRatio 2. Per frame, only two small canvases (screen and speaker) are redrawn; everything else is transforms and class toggles.
- Every overlay must stay pinned to its spot on the hardware at every zoom and viewport size. The knob crops must line up with the photographed knobs so that only the indicator line looks new.
- The screen must read as a real OLED behind glass: a black field, a glowing trace and a faint diagonal reflection. A lit key must look pressed, with a warm LED.
- Keep the photo's own light, with no added vignette or colour grade. No extra badges or labels; only the copy listed above.
```

### Asset prompts

#### knurl_synth_plate.jpg (1376×768, JPEG)
The whole hero: an overhead photograph of the synth. The page lays the screen, knob, key and speaker overlays on it at fixed percentages, so the hardware has to land where those percentages say. If you make a new plate, re-measure the knob centres, the screen slot and the key row and update them. Any image model, 16:9.

```text
Photorealistic straight-down 90-degree overhead studio product photograph, 16:9 landscape, used full-bleed as a website hero, tack-sharp at the largest size you can output. Subject: a compact pocket synthesizer lying flat on a single sheet of matte warm grey paper (#D2C7B5 at the top left, deepening softly to #BAAEA0 at the bottom right). The body is one slab of bead-blasted silver aluminium (#D6D8D7) with softly rounded corners, about 14 mm thick, filling from 24% to 76% of the frame width and from 26% to 74% of the frame height. Laid out on its top face, left to right along the upper half: a round speaker grille of about forty small drilled holes in a tight circular pattern, centred at about 30% across and 40% down; a blank, switched-off rectangular glossy black display window (#050608) with small rounded corners, from 36% to 50% across and 32% to 48% down; and four knurled anodized aluminium knobs in a row, centred at 54%, 60%, 66% and 72% across and 40% down, each about 4% of the frame width across, in orange (#D3621C), cobalt blue (#003B93), gold (#C48631) and gunmetal grey (#3E3E40), each with a fine diamond knurl on its edge and a satin top. Along the lower half, inside a shallow dark recessed well: two rows of square keycaps. The bottom row is ten cream-white keycaps (#F1EEE6), evenly spaced, centred from 28% to 72% across at about 67% down. The top row follows the same ten columns: cream, an empty gap, two charcoal-black keycaps, cream, two charcoal-black, cream, two charcoal-black. On the right edge, level with the knobs, a knurled silver 3.5 mm plug is connected, and a woven orange braided cable (#E5641C) loops out to the right and runs down off the bottom-right corner of the frame. Soft large diffused light from the upper left, a gentle soft-edged shadow under the lower and left edges of the device, true-to-life metal and plastic. Generous empty paper above the device on the left for a headline. No text, no logos, no labels on the device, no hands, no other objects.
```
