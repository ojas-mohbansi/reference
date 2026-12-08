## 06 · Tessal Chip Fan
> An upholstery configurator for one lounge chair: hover a fan deck of fabric chips, it springs open, and the chosen fabric drapes down over the chair from the top of its back.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for "Tessal", a furniture brand selling the Orsa Lounge Chair in five fabrics. It uses plain WebGL 1 for the chair photograph and plain DOM + CSS transforms for the fan deck and type, and loads from assets/: chair_moss.webp, chair_harbour.webp, chair_oxblood.webp, chair_saffron.webp, chair_graphite.webp (five registered photographs of the same chair), swatches.webp (fabric strips for the chips) and flow.png (the drape field).

LOOK
- Full-bleed photograph of one sculptural lounge chair in an empty room: cool pale grey limewash wall (#D9DCDD), pale grey microcement floor, soft window light from the upper left, long soft shadow to the right. The image is shown like object-fit: cover with the focus at 62% x / 50% y, so the chair sits on the right and the left 35% is empty wall. No giant word behind the chair, no boxes, no pills, no italics, no arrows, no dot separators.
- Fonts (Google Fonts): Newsreader 400 upright only (display serif, optical size 72) and Hanken Grotesk 400/500/600 (UI and chip codes). Ink #1B1E21, secondary #5F656B, hairline rgba(27,30,33,.14).
- Header, 88px tall, padding 0 64px 0 72px: "Tessal" in upright Newsreader 26px, letter-spacing 0.01em, on the left; nav on the right in Hanken 13.5px/500, gap 34px: Seating, Tables, Lighting, Fabric library, Bag (0).
- Info block fixed at left 72px, top 136px, width 430px. The headline is two lines in the same style, Newsreader 54px, line-height 64px, letter-spacing -0.022em, ink colour: an h1 "Orsa Lounge Chair", then the fabric name in a 64px-tall overflow-hidden slot. Below: the composition line 14px secondary in a 20px slot (14px gap); a price row 30px lower (price 30px/500 tabular figures, then "Made to order in 6–8 weeks" 13px secondary); actions 26px lower: a 46px "Add to bag" button (#1B1E21 fill, #F4F6F7 text, 3px radius) and an underlined "Order a free sample" link. No label above the headline, no spec captions.
- Fabrics (name, chip code, composition line, price, bounce colour):
  Moss Bouclé, HD 0412, "Wool bouclé, 82% wool, 18% polyamide", £2,480, #4E5A3A
  Harbour Wool, HD 0527, "Flat-weave wool, 100% virgin wool", £2,360, #2D3D55
  Oxblood Velvet, HD 0638, "Cotton velvet, 88% cotton, 12% linen", £2,740, #5C1E24
  Saffron Cord, HD 0744, "Fine-wale corduroy, 100% cotton", £2,520, #C38B1D
  Graphite Mohair, HD 0851, "Mohair blend, 70% mohair, 30% cotton", £2,610, #3B3C40
- Fan deck, bottom-left: a 520×520 box anchored to the bottom-left corner (scaled by K = clamp(min(vh/900, vw/1000), 0.62, 1.15) from its bottom-left), pointer-events none. Pivot (a steel rivet) at (150, 418) in deck coordinates. Five chips, each 72×300px, radius 4px, white card stock (linear-gradient #FAFBFB to #F2F4F4), transform-origin 36px 278px (the rivet point). On each chip: the first word of the fabric name (Hanken 11px/600) and the product code (Hanken 9px/500, tabular figures, #858B90) in the top 46px; below, a 64×196px fabric swatch from the sprite with a 0.5px inner hairline and a faint top-light gradient. The selected chip's name is #15181B, the others #4A5056. The rivet is a 20px disc with a radial steel gradient (#FFFFFF, #D8DCDF, #9CA2A8, #6E747A), a small inner cap and a 2px drop shadow, above all chips. Chips stack in order Moss, Harbour, Oxblood, Saffron, Graphite (later ones on top).
- Chip shadows follow the room light: a drop shadow cast down-right in world space (offset 4 + lift×0.16, 7 + lift×0.26 px, blur 9 + lift×0.5 px, alpha 0.17 + lift×0.002), converted into the chip's rotated frame every frame so it always falls the same way, plus a 0.5px contact hairline and a tight 2px contact shadow.

ASSETS
- chair_<fabric>.webp, 2560×1600: the same chair, camera, room and light in five upholsteries (see asset prompts). Outside a feathered chair mask all five share the base photo's wall and floor, and the wall right next to the chair is tone-matched to the base, so the room is identical in every file.
- swatches.webp, 640×392: five 128×392 flat fabric strips side by side; each chip shows its strip at background-size 320×196, x offset -64×i.
- flow.png, 640×400: R = drape time field, G = soft chair mask (made by code, see below).

HOW IT RENDERS
- One full-screen triangle, canvas at min(devicePixelRatio, 2). Cover mapping in the vertex/fragment: s = max(vw/2560, vh/1600), offX = (vw − 2560s)×0.62, offY = (vh − 1600s)×0.5, uv = vUv×(vw/2560s, vh/1600s) − (offX, offY)/(2560s, 1600s).
- Three photo textures are bound each frame: A (settled fabric), B and C (up to two wipes in flight with progress p1, p2; −1 when unused). Field e = flow.R + (fbm(uv×(6,4)) − 0.5)×0.045 + (fbm(uv×(60,38)) − 0.5)×0.010 (4-octave value noise). Reveal r = 1 − smoothstep(p − w, p, e), with w = mix(0.13, 0.011, smoothstep(0, 0.3, flow.G)): a crisp fringed edge on the chair, a very soft one in the room. col = mix(mix(A, B, r1), C, r2).
- The fold at the front, chair only: a thin shade just ahead of the edge (gaussian at e − p = −0.008, width 0.012, darkens 26%) and a soft sheen just behind it (offset 0.022, width 0.022, adds 0.085×(1.15 − col)).
- Room light: tint = mix(mix(T_A, T_B, r1'), T_C, r2') using the fabrics' bounce colours and a soft reveal (w = 0.18). Weight = floor pool exp(−((x−.66)/.30)² − ((y−.82)/.075)²) + wall glow 0.55×exp(−((x−.64)/.40)² − ((y−.42)/.34)²). col += (tint − luma(tint))×weight×0.20; col ×= 1 − (0.42 − luma(tint))×weight×0.10, so a red chair warms the floor and a yellow one lifts it. A lens falloff multiplies by 1 − 0.16×|vUv − 0.5|².
- The drape field (flow.png) was made offline: the chair mask is the union of the five photos (saturation > 28 or luma < 118), cleaned and hole-filled at 640×400. Inside it, e = 0.72×(geodesic distance from the chair's whole top silhouette) + 0.28×(geodesic distance from one point on the crest of the back), normalised to 0…0.76, so the fabric falls down the back, over the arms, onto the cushion and last to the legs and contact shadow. Just outside the chair the value follows the nearest chair pixel for 4–20px, then eases to 0.76 + 0.24×clamp(d/170)^0.8 for the room. Gaussian blur 1.2px.
- First paint: a 40×25 inline WebP placeholder blurred 14px, then an <img> of chair_moss.webp with the same cover/focus, then the canvas fades in once all textures load.

INTERACTION
- Pointer over the fan zone (radius < 345px from the pivot, angle −34°…66°) or over any chip opens the deck; it closes 0.45s after the pointer leaves. Hit-testing is geometric in each chip's rotated frame, topmost chip first, including its current lift.
- Hovering a chip lifts it 34px out along its own axis; the selected chip rests 13px out while the deck is open; pressing dips it to 22px.
- Click/tap a chip to choose it; tap the closed stack to open it on touch. Left/Right arrow keys cycle fabrics.

MOTION
- Fan: per-chip spring (k 190, c 17, fixed 1/60 s steps) between closed angles −17° + 2.2°×i and open angles −14° + 15°×i; opening staggers 35ms per chip left to right, closing right to left. Lift spring k 330, c 23.
- Wipe: 1.2s, easeInOutCubic, progress scaled to 1.2. Events are kept as a list {fabric, start time}; a wipe that finishes becomes the base; at most two run at once.
- Name: 0.12s after the click the new name rises letter by letter (66px travel, 18ms stagger, 0.62s easeOutExpo, opacity in) while the old one leaves upward (14ms stagger, 0.5s easeOutCubic, fading). The composition line slides 20px.
- Price: an odometer of four 0–9 strips (36px rows, doubled for wrap); each digit rolls upward from old to new, 0.85s easeOutQuart, 70ms stagger left to right.

RECORDING MODE
- ?capture=1 adds body.is-capture, hides the system cursor and shows an SVG arrow cursor #capCursor (scales to 0.86 on each click). window.__ready() is true after all images and fonts load; window.__seek(t) re-simulates the springs from 0 in 1/60s steps (cached for forward seeks) and renders frame t.
- 7.0s script at 1440×900: cursor from (760,560) to the deck by 0.62s, deck opens at 0.36s; passes over Graphite and Saffron (they lift), clicks Oxblood at 1.25s, Saffron at 2.55s, Harbour at 3.85s, Moss at 5.15s (each hover point 205px out along the chip axis); leaves at 5.3s, deck closes at 5.62s, cursor returns to (760,560) at 7.0s, so the clip loops on Moss. Cursor moves with a cosine ease and a slight bowed arc.

QUALITY BAR
- 60 fps at DPR 2; the chair must look photographic in every fabric and the room must never flicker or show a halo between fabrics.
- The wipe reads as cloth falling over the form (fringed edge, fold shade and sheen), never as a flat crossfade or a blob.
- Chips must feel like printed card on a steel rivet: consistent down-right shadows, no overlap with the info block, no clipping.
- No eyebrow labels, pills, arrows, dot separators, italic words, monospace captions, neon or giant background words. One upright serif for the headline, plain sans for everything else.
```

### Asset prompts

#### chair_moss.webp (2560×1600, WebP)
The base photograph; the page starts on it and every other chair image is an edit of it.

```text
Photographic interior still, a single sculptural modern lounge chair, three-quarter front view from slightly above seat height (camera at 95 cm, 50 mm lens). The chair: low and wide, a softly rounded continuous shell back that wraps into the arms, one thick loose seat cushion, upholstered all over in a fine moss-green wool boucle (#4E5A3A) with visible soft looped texture and gentle seams, standing on four slim tapered dark smoked-oak legs. The chair stands with its centre at 63% of the image width and its feet at 80% of the image height; the chair is about 56% of the image height tall. Room: an empty calm gallery-like room, a cool pale grey limewash plaster wall (#D9DCDD) with faint mottling, a floor of smooth pale grey microcement (#C9CCCC), the wall-floor line at 70% height, no skirting, no other furniture, no plants, no frames, no windows visible. Light: soft large daylight window light from the upper left, out of frame, giving gentle modelling on the chair, a soft contact shadow under the chair and a long soft diffuse shadow falling to the right on the floor and lower wall. Left 45% of the frame is plain empty wall and floor. Cool, neutral, airy palette, no warm beige tones. Sharp, high-end furniture catalogue photography, natural colour, fine detail. No text, no labels, no logos.
```

#### chair_harbour / chair_oxblood / chair_saffron / chair_graphite.webp (2560×1600, WebP)
Registered fabric variants, made as image edits with chair_moss as the reference image. Afterwards their wall and floor outside a feathered chair mask were replaced with the base photo's and tone-matched next to the chair.

```text
Edit of the attached photograph. Keep the image identical: the same chair shape, silhouette, proportions, cushion, seams and legs, the exact same position and size in the frame, the same camera, the same grey plaster wall and microcement floor, the same soft daylight from the upper left and the same shadows. Change ONLY the upholstery material of the whole chair (shell, arms and seat cushion) to: {fabric}. The legs stay slim tapered dark smoked oak. Photographic, high-end furniture catalogue photography, natural colour, fine fabric detail. No text, no labels, no logos.

{fabric}:
- harbour: a fine deep ink-blue wool flat weave (#2D3D55), smooth with a subtle woven grain, matte
- oxblood: a deep oxblood red cotton velvet (#5C1E24), short dense pile with a soft sheen that catches the window light on the curved back and arm tops
- saffron: a saffron-yellow fine-wale corduroy (#C38B1D), thin vertical ribs following the form, soft matte
- graphite: a charcoal graphite mohair blend (#3B3C40), soft brushed pile with a faint silver sheen, cool neutral
```

#### swatches.webp (640×392, WebP sprite)
Five flat fabric strips for the chips, generated at 1024×1024, centre-cropped to 128×392 each (moss brightness ×0.78, saffron ×0.90 to match the chair photos).

```text
Flat overhead macro photograph of an upholstery fabric sample: {fabric}. The fabric fills the entire frame edge to edge, perfectly flat, evenly lit by soft diffuse daylight from the upper left, no folds, no seams, no edges, no shadows, true natural colour, fine visible fibre detail, sharp focus across the whole frame. Seamless textile surface only. No text, no labels, no logos.

{fabric}: moss-green wool boucle (#4E5A3A) with small soft loops; deep ink-blue flat-weave wool (#2D3D55) with a subtle woven grain, matte; deep oxblood red cotton velvet (#5C1E24), short dense pile with a soft sheen; saffron-yellow fine-wale corduroy (#C38B1D), thin straight vertical ribs; charcoal graphite mohair blend (#3B3C40), soft brushed pile with a faint silver sheen.
```

#### flow.png (640×400, PNG)
Made by code, no image model. The chair mask is the union of the five photos (saturation > 28 or luma < 118, opened, closed, hole-filled). R holds the drape time: geodesic distance inside the mask from the chair's top silhouette (72%) and from one point on the back's crest (28%), scaled to 0–0.76, then a soft ramp to 1.0 across the room. G holds the chair mask, dilated 4px and blurred 1.5px.
