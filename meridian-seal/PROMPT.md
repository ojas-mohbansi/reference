## 03 · Meridian Seal
> A black scroll-told story where a heavy struck bronze coin sits as a word in the headline, parts the lines of a paragraph, flips into the C of "Cast", sinks behind "Sunken" and lands in a painted palm, and you can grab it and spin it.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) titled "Still unbroken. — The Meridian Seal" that tells the story of one bronze seal on a pure black page as you scroll. A real 3D coin is drawn with three.js r170 imported as an ES module from https://unpkg.com/three@0.170.0/build/three.module.js. Fonts come from Google Fonts: Newsreader (roman and italic, opsz 6..72, weight 200..600) and Inter 500. The page loads these files from assets/: coin_obverse.jpg, coin_obverse_h.png, coin_reverse.jpg, coin_reverse_h.png, seal_ferryman.jpg, seal_smith.jpg, seal_wreck.jpg, seal_palm.jpg, seal_fresco_full.jpg and seal_hands_dark.jpg.

LOOK
- Background #000. html and body have overflow hidden, because the page runs its own scroll. Ink is #f3eee4, secondary #d6cebf, tertiary #9d9486. There are no boxes, pills, borders or glow.
- Nav: fixed, transparent, 66px, 1fr/auto/1fr grid, padding 0 46px. "Archive" and "Chronicle" left, "Plates" and "Provenance" right (Inter 500 10.5px, 0.25em, uppercase, rgba(236,230,218,.58), gap 42px; active and hover #f5f1e9). Centre: a 34px line compass crest in #eee8dc (dotted circle, small circle, eight ticks, stroke 1.4) that turns 45° on hover.
- Fixed full-viewport layers, bottom to top: back track z10 (plates, captions), pinned finale z12, WebGL canvas z20, front track z30 (big headlines, so the coin can pass behind letters), fresco z40, nav z60. Back, canvas and front are masked transparent 0–46px to opaque at 138px, so content dissolves under the nav.
- Display type: Newsreader 300, opsz 72, line-height .9, letter-spacing -0.034em, nowrap. Each line sits in an overflow-hidden mask (padding .1em .08em .17em, cancelled by the same negative margin) so it can rise from below.
- Captions: Newsreader 400, clamp(16.5px, 1.3vw, 19.5px)/1.48, opsz 18, #d6cebf; italic em in #f3eee4. A 30×1px hairline in rgba(243,238,228,.34) sits 18px above each one.
- Two 500vh tracks hold five 100vh chapters, each composed like a book spread:
  - 0 Hero: "Still [coin]" / "unbroken." at left 7.2vw, top 26.5vh, min(14vw, 23.2vh); after "Still" an empty inline slot 1.22em wide where the coin is the word. Ferryman plate at right 1.4vw, top 7.5vh, height 86vh, 2:3. Caption at left 7.55vw, top 77vh, width min(24rem, 29vw): "Struck in sea-grade bronze at *Atelier Meridian* — recovered whole from thirty-one fathoms."
  - 1 Manifesto, centred: Newsreader 360, min(3.02vw, 4.85vh)/1.24, opsz 36, #ebe5d9, italics 340 #fffaf0. Each line is a flex row: right-aligned left half, gap (0.3em), left-aligned right half (split shown as |): "This seal was cast | in a winter foundry" / "at the bench of | *Atelier Meridian*," / "from a hull-plate of | weathered sea-bronze" / "that outlived two gales | off *Cape Finisterre*." / "The sunburst on its | face was struck by hand" / "before the tide took | the brig *Aurelia*" / "three leagues south of | the northern shoals," / "and still the brass | refused the salt."
  - 2 Cast: smith plate as a round-topped arch at left 10.6vw, top 11vh, 29.5vw × 78vh, radius 14.75vw 14.75vw 0 0, image at 50% 30%. "Cast" at left 32vw, top 29vh, min(22.4vw, 36vh), crossing the arch's right edge. Caption at left 61.5vw, top 70vh: "Hammered from seasoned hull-bronze at winter bench — struck once by hand, never recast."
  - 3 Sunken: wreck plate at right 8vw, top 10vh, 79vh, 2:3. "Sunken" at left 7.6vw, top 31vh, min(19.2vw, 31vh). Caption at left 8vw, top 67vh: "Thirty-one fathoms beneath winter swell, the astrolabe case gave way while the struck bronze remained whole."
  - 4 Meridian: palm plate at right 5.4vw, top 16vh, 61vw, 3:2. At left 8.2vw, top 25vh: italic "Meridian" (300, min(10.4vw, 17vh), -0.03em); 26px below "42°53′N · 09°16′W" (Inter 500 10.5px, .26em, #9d9486); 30px below "Recovered from the salt-darkened oak timbering of the brig *Aurelia*, every ray intact." (width min(19rem, 24vw)).
- Then a full-screen fresco opens like two doors onto the finale: the hands image, cover-fit on black, with "It rose" above the coin and "again." below it, centred, min(15vw, 24vh).
- The coin must read as a heavy, thick, hand-struck bronze coin with deep relief and a worn reeded edge: a warm key light from the upper left and a bright rim highlight on the right edge.

ASSETS
- coin_obverse.jpg / coin_reverse.jpg (1024², sRGB colour) and coin_obverse_h.png / coin_reverse_h.png (1024², grey height). All four are in coin space: centre at the middle, outline max radius 1.0, texture spans ±1.03. The reverse is stored in reading orientation.
- seal_ferryman.jpg, seal_smith.jpg and seal_wreck.jpg (1024×1536) and seal_palm.jpg (1536×1024): old-master oil plates on black.
- seal_fresco_full.jpg (2560×1429): a cracked fresco of two reaching arms.
- seal_hands_dark.jpg (2560×1429): the two hands on black.

HOW IT RENDERS
- Camera: PerspectiveCamera, FOV 22, z = (VH/2)/tan(11°), so 1 unit is 1 CSS px. The coin goes to position (x - VW/2, VH/2 - y, 0), with scale equal to its radius in px.
- Renderer: alpha, antialias, sRGB output, ACESFilmic tone mapping at exposure 1.15, pixel ratio min(devicePixelRatio, 2).
- Geometry: one BufferGeometry swept over 360 angles, each with its own outline radius (0.95–1.0, embedded as 360 integers, r = (900+v)/1000), so the flan is irregular. Profile: front face (85 rings to r 0.955 at z +0.118), a rounded shoulder (11 rows, quarter ellipse 0.045 wide, 0.05 high), the edge (11 rows, bulging 1.2%), the mirror shoulder and the back face. Three material groups. Face UVs are planar, u = 0.5 + x·0.5/1.03 (mirrored on the back); edge UVs are (angle/2π, arc length).
- Faces: MeshStandardMaterial with the colour scan as map (colour multiplier 1.62, 1.55, 1.36) and the height PNG as displacementMap (scale 0.036). At load time a canvas turns the height map into a normal map (central differences ×7.5) and one data texture used as both roughnessMap and metalnessMap (roughness = metalness = 1): G = 0.62 - 0.4·clamp((h-0.32)/0.45) ± 0.025 noise, B = 0.66 + 0.34·clamp((h-0.22)/0.4). High relief comes out polished, recesses dull.
- Edge: a 2048×128 strip drawn at load time: 210 grooves, (0.5+0.5cos)^1.6, only in the middle band (smoothstep 0.12–0.26 up, 0.74–0.88 down), worn away in patches by value noise, plus hammer dents; normal strength 3.2; colour (150, 106, 60)·shade. Material colour (1.5, 1.38, 1.25), roughness 0.3, metalness 1, envMapIntensity 1.15.
- Environment: PMREM from a near-black scene with seven emissive planes facing the origin (size, position, HDR colour): warm key softbox 5.5×4.2 (-4.6, 4.2, 6.2) (9, 6.6, 4); frontal sheen 7×4.5 (-1, 2.6, 8.6) (1.9, 1.45, .95); lower right 6×2.2 (1.5, -1.6, 8.4) (.42, .3, .2); right rim strip 1.1×10 (7.6, .6, 1.2) (6.5, 5.5, 4.2); left strip 1×8 (-7.8, -.4, .6) (3.6, 2.8, 1.9); top strip 11×.9 (.5, 7.4, 2) (3, 2.6, 2); floor bounce 9×3 (0, -6.5, 3.5) (.4, .24, .12).
- Lights: key #ffd8a6 3.2 at (-1.25, 1.1, .95), rim #ffe6bf 2.6 at (1.45, .4, -.5), fill #91a7bd .28 at (.35, -1, .55). While sunk, key and rim blend to #9fc4cc / #b9d6e0 at 2.8 / 2.0 and face envMapIntensity drops to .75.
- In the palm, a radial-gradient shadow plane (2.5r × 1.15r, offset +.2r, -.32r, opacity .78) sits behind the coin.
- Anchors, measured from the DOM once fonts load and pushed through each element's live translate and rotate (F = that headline's font size): hero slot centre at baseline - .335F, r .545F; inside the C (53% across) at baseline - .335F, r .255F; right edge of the "n" in "Sunken" + .02F, r .235F; palm at plate (63.2%, 40.5%), r 5.2% of plate width; manifesto at screen centre, r = min(VW, 1.6VH)·0.064.
- Manifesto wrap (S .25–2.2): per line, dy = max(0, |lineY - coinY| - .2·lineH), R = r + .62·font, gap = max(.3em, 2√(R²-dy²)), and the line shifts by (coinX - VW/2)·(1 - dy/R), so the halves part around the coin.

INTERACTION
- Scroll position S runs 0–6.2 viewport heights. Wheel adds deltaY/VH·0.85 (line mode ×32), touch ×1.3, ArrowDown/PageDown/Space +0.5, ArrowUp/PageUp -0.5, Home/End to the ends. Nav links jump to S 0, 1, 2, 3.95; the crest returns to 0.
- The pointer tilts the coin (±0.2 rad on Y, ±0.14 on X) and moves the key light's x (-1.25 + 1.1·nx).
- Over the coin (1.08r) the cursor is grab. Dragging spins it (0.011 rad/px on Y, 0.008 on X); on release it keeps its velocity, then a spring settles Y on the nearest whole turn (k 26, damping 6.5) and X back to 0 (k 30, d 9).

MOTION
- Live S follows its target by 1-exp(-5.2dt). Tilt follows by 1-exp(-5dt).
- Each element has a chapter ch, parallax k and tilt: dy = (1-k)(S-ch)·VH, rotation = clamp(tilt·(S-ch), ±7°). Hero type k 1 / tilt -1.6, ferryman .86, caption 1.06; "Cast" 1.12 / -2.6; "Sunken" 1.14 / 2.4; plates .84; Meridian plate .9, text 1.08.
- Plates reveal with clip-path inset from the top (100% → 0, easeOutCubic) while the image scales 1.18 → 1.02 and drifts -6% VH per chapter: smith S 1.08–1.78, wreck 2.1–2.8, palm 3.05–3.72. Headline lines rise from 112% with 5° rotation, staggered .06: "Cast" 1.3–1.82, "Sunken" 2.3–2.8. Captions fade up 34px: 1.5–1.95, 2.5–2.95, 3.3–3.8. Manifesto lines fade up 26px as they enter the bottom 26% of the screen.
- Coin path (eio = easeInOutCubic): in the hero it idles at rx -.1, ry .56 + .2sin(.9t) and drifts up at 0.32× the scroll; S .04–.66 eases to the centre with a roll of -.55sin(πu); S 1.3–1.9 flips a full 2π on X, hopping 7% VH, into the bowl of the C; S 2.2–2.6 moves to "Sunken", then from 2.58 to 3.36 falls behind the word from 20% to 80% VH, reverse side up (ry π + .35sin), swaying and shrinking 12%; S 3.34–3.84 arcs into the palm, lying back (rx -1.02, rz .42); hidden S 4.6–5.0; from S 5.3 over .72 (easeOutCubic) it rises from +14% VH, grows .72 → 1, ry -2.7 → .34 + .22sin(.75t).
- Fresco (visible above S 3.98): slides up with translateY = max(0, (5-S)·VH) and zooms 1.1 → 1.025. Each door is a half-width overflow-hidden box holding the full image at 200% width, so the halves join. With openE = eio((S-5.3)/.7), each door moves ±0.262·VW·openE, with brightness 1 - .72e and blur 7e px, and fades over the second half.
- Finale (from S 4.99): hands fade in with smoothstep(.3, .95, openE) and scale 1.04 → 1. "It rose" rises at S 5.5 and "again." at 5.6 (over .5, from 112% with 4°). With R = min(.6F, .1VW), the "It rose" baseline is at VH/2 - .9R and the "again." baseline at VH/2 + .86R + .47F.
- Active nav: S < .6 Archive, < 1.6 Chronicle, < 3.5 Plates, else Provenance.

RECORDING MODE
?capture=1 adds body.is-capture and turns off all input and tilt. A 7.4 s timeline maps t to S with a monotone cubic Hermite through knots [t, S, dS/dt]: [0,0,.12] [.78,.2,.55] [1.32,.7,.62] [1.96,1.18,.8] [2.56,1.96,.5] [2.99,2.26,.85] [3.57,2.93,.6] [4.06,3.4,.95] [4.58,3.92,.55] [5.15,4.78,1] [5.41,5.06,.3] [5.71,5.24,.75] [6.37,5.98,.38] [7.4,6.2,.02]. window.__ready() returns true once fonts (6 s cap), images and coin textures are loaded and a frame has rendered. window.__seek(t) renders that frame synchronously; everything is a pure function of t, and preserveDrawingBuffer is on. Beats: hero holds 0–0.8 s, coin drops to the centre ~1.0, manifesto wraps 1.3–2.0, flip into "Cast" 2.1–2.6, sinks behind "Sunken" 3.0–3.6, lands in the palm ~4.4, fresco 4.6–5.4, doors part 5.7–6.4, "It rose / again." 6.4–7.4.

QUALITY BAR
- 60 fps at DPR 2, with the canvas capped at DPR 2 and no layout reads per frame (all anchors are measured once in layout()).
- The coin looks like thick struck metal: lit relief, polished high points, dark recesses, a reeded worn edge and a hot rim. It never looks like a flat textured disc.
- The coin sits exactly in the slot, the C, behind "Sunken" and in the palm at every viewport size, with no gap or overlap with letters.
- Plates are whole figures composed inside their frames on black: no halos and no visible rectangles.
- No labels, pills, step numbers or borders.
```

### Asset prompts

#### coin_obverse.jpg, coin_obverse_h.png (1024×1024, JPEG colour + 8-bit grey PNG height)
The coin's front face. The page uses the colour map as `map` and the height map for displacement, and builds the normal, roughness and metalness maps from it at load time. Suits any image model.

```text
Top-down orthographic studio scan of the obverse of one ancient hand-struck bronze coin, centred, filling 94% of the square frame, on a pure black #000000 background. Thick, slightly irregular hammered flan with an uneven organic outline and a few small edge cracks; a raised beaded border ring just inside the edge; in the centre a sixteen-ray sunburst (long straight rays alternating with short wavy flame rays) around a raised eight-point star boss, a slim crescent moon on the right inside the beads, and small six-point stars scattered between the rays. Deep, crisp, high relief, like a real struck coin under a macro lens. Lighting: soft, even, frontal and shadowless (ring-light / flatbed scan), so the picture records the metal colour and wear rather than a light direction: no cast shadows, no specular hot spots. Material: warm aged bronze #9a7442, darker oxidised brown #3a2614 in the recesses, worn high points a little brighter and smoother #c9a064, faint dull green verdigris #4f5a3e in the deepest crevices, fine scratches and pitting across the field. No text, no letters, no numbers, no inscription. Used as the colour and height map of a 3D coin, so the coin must be perfectly round-ish, centred and seen exactly face-on.
```

#### coin_reverse.jpg, coin_reverse_h.png (1024×1024, JPEG colour + 8-bit grey PNG height)
The coin's back face, shown while it sinks. Generate it with the obverse scan attached as a reference so the flan and the bronze match. Suits any image model that accepts a reference image.

```text
Top-down orthographic studio scan of the reverse of the same ancient hand-struck bronze coin, centred, filling 94% of the square frame, on a pure black #000000 background. Same thick irregular hammered flan, same raised beaded border ring, same bronze and wear as the attached obverse. Centre design in crisp high relief: a two-masted sailing brig under full sail riding on three rows of stylised curling waves, sailing to the left; a thin straight vertical line (a meridian) runs from the bottom wave up through the main mast to a small raised eight-point star near the top beads. Lighting: soft, even, frontal and shadowless (ring-light / flatbed scan): no cast shadows, no specular hot spots. Material: warm aged bronze #9a7442, darker oxidised brown #3a2614 in the recesses, worn high points brighter #c9a064, faint verdigris #4f5a3e in the deepest crevices, fine scratches and pitting. No text, no letters, no numbers, no inscription. Used as the colour and height map of the back face of a 3D coin, so it must be centred and seen exactly face-on.
```

Made by code from the two scans (no image model), in a short Python/NumPy script:
1. Find the flan with a flood fill from the corners, threshold luma > 0.075 after a 2 px blur.
2. Trace its outline at 360 angles and smooth it circularly (sigma 2 samples). The shared outline is min(obverse, mirrored reverse) × 0.992, normalised to a maximum of 1. The page embeds it as 360 integers.
3. Resample both faces into coin space (outline max = 1.0, texture span ±1.03).
4. Height = blur(luma, 1 px) - 0.75·blur(luma, 28 px), normalised between the 3rd and 99.2nd percentiles, then raised to the power 0.9. It is remapped to 0.18 + 0.82h and multiplied by a smoothstep falloff to 0 at r 0.955.
5. Colour = (c - 0.02)·1.12. Outside the outline it is filled with the median rim colour so mipmaps stay bronze.

#### seal_ferryman.jpg (1024×1536, JPEG)
The hero plate, a tall cut-out at the right of "Still unbroken.". Suits any image model.

```text
Old-master oil painting in the manner of Caravaggio and Rembrandt: a hooded ferryman standing in a small wooden skiff at night, leaning on a long wooden oar, his face half hidden in the hood, rough wool cloak, weathered hands. The whole skiff and the whole figure sit inside the frame with black space all round: the figure spans the middle 55% of the width, from 10% to 88% of the height, the skiff's bow and stern both fully visible. A small iron lantern hangs at the bow and is the only light: warm amber #d08a3c from the lower left, raking across the cloak and the oar, deep chiaroscuro. The water is barely suggested by a few dark reflections. Background is pure black #000000 at all four edges and around the figure, so the painting melts into a black web page with no visible rectangle. Visible brushwork, subtle canvas weave, faint varnish craquelure. Palette: umber #3b2a1c, bone #d9cbb0, amber #d08a3c, near-black #050403. No text, no frame, no signature. Shown as a tall cut-out at the right of a black hero.
```

#### seal_smith.jpg (1024×1536, JPEG)
The "Cast" plate, shown in a round-topped arch (object-position 50% 30%). Suits any image model.

```text
Old-master oil painting in the manner of Caravaggio and Georges de La Tour: a bronze-smith in a leather apron and rolled linen sleeves, seen from the knees up, swinging a hammer high above his head to strike a coin die held in tongs on a small iron anvil. A crucible of molten bronze glows orange beside the anvil and a single candle burns on the bench; a few blank bronze discs and finished coins lie on the dark wooden bench. The glow lights his forearms, face and the hammer head from below-left; everything else falls into deep shadow. Composed for a tall round-topped arch window: the figure is centred, the raised hammer and his head sit inside the central 70% of the width in the upper third, the anvil and glow in the lower third. Background falls to near-black #050403 at the edges. Visible brushwork, canvas weave, faint varnish craquelure. Palette: umber #3b2a1c, ember orange #e0782a, bronze #a8783e, bone #e3d4b8, near-black. No text, no frame, no signature.
```

#### seal_wreck.jpg (1024×1536, JPEG)
The "Sunken" plate, at the right while the coin falls behind the word. Suits any image model.

```text
Old-master marine oil painting in the manner of the Dutch Golden Age and early Turner: a two-masted brig foundering in a winter gale at night, heeled hard over, its foremast broken and the torn sails streaming, the bow going under a heaving green-black sea. A single shaft of cold moonlight breaks through the storm clouds and lights the foam and the wet hull; a small warm lantern still glows on the stern. Tall composition: the ship sits in the middle third, the moonlit sky above, deep dark water filling the lower third. All four edges fall to near-black so it sits on a black page. Visible brushwork, canvas weave, faint varnish craquelure. Palette: deep teal-black #0b1416, slate #2c3a3c, foam #cfc8b6, moonlight #e6e1d2, lantern #c98a3a. No text, no frame, no signature.
```

#### seal_palm.jpg (1536×1024, JPEG)
The "Meridian" plate. The coin lands in the empty palm at (63.2%, 40.5%) of the plate. Suits any image model.

```text
Old-master oil painting in the manner of Caravaggio: an old mariner's weathered right hand and forearm rising out of dark night sea water, the hand open, palm up and slightly cupped, empty, held as if waiting to receive something. Sea water runs off the wrist; a wet rope-frayed linen cuff at the forearm. The hand is seen from slightly above so the palm faces the viewer and the sky; the centre of the empty palm sits at about 58% of the width and 46% of the height. A warm lantern from the upper left rakes across the knuckles and creases of the palm; everything else is deep shadow; a few dark glints of water at the bottom. Landscape composition with black space to the left of the hand for type. All edges fall to near-black #040404. Visible brushwork, canvas weave, faint varnish craquelure. Palette: weathered skin #b88a62, umber #3b2a1c, sea black-green #0c1412, lantern #d08a3c. The palm is empty: nothing in the hand. No text, no frame, no signature.
```

#### seal_fresco_full.jpg (2560×1429, JPEG)
The full-screen fresco. It slides up over the palm chapter, then splits down the middle into two doors that part. Suits any image model.

```text
A weathered Italian Renaissance fresco on pale lime plaster, wide landscape 16:9, filling the frame edge to edge. Two bare muscular arms reach toward each other across the middle: from the left edge, a reclining figure's arm with a relaxed, slightly drooping hand whose fingers end at about 48% of the width; from the right edge, an arm in a pale draped sleeve with the index finger extended, its tip at about 51% of the width; the two fingertips almost touch, a small gap between them, at mid-height. A bent knee shows at the lower left. Tall grey-green reeds rise along the left edge; olive branches with pale green-white olives climb the right edge, framing a soft ochre arc behind the right arm. The plaster is cream and warm grey with long hairline cracks, flaking patches and faint water stains; the flesh is soft warm ochre and sienna with gentle modelling. Matte, chalky fresco texture, no varnish shine. No text, no frame, no signature.
```

#### seal_hands_dark.jpg (2560×1429, JPEG)
The finale backdrop: two hands at the screen edges, with the coin and "It rose / again." between them. Suits any image model.

```text
Old-master oil painting detail on a pure black #000000 background, wide landscape 16:9. Two bare forearms reach in from the left and right edges toward an empty centre: from the left, a relaxed hand with gently curled, drooping fingers, its fingertips at about 24% of the width; from the right, a hand with the index finger extended, its tip at about 75% of the width; both at about mid-height. Warm golden lamp light from above rakes across the knuckles and forearms, deep chiaroscuro, the arms fading into black toward the frame edges. The middle 45% of the frame is completely empty black, for a coin and a headline. Visible brushwork, subtle canvas weave. Palette: warm skin #c08a52, deep umber #3b2414, black. No text, no frame, no signature.
```
