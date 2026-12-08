## 08 · Riffle
> A poster shop built as a wooden browse bin: drag or scroll to flip twenty prints forward on their bottom edges, then click one to pull it out into a product view.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for an invented print shop called "Riffle". Use three.js 0.170.0 from unpkg as an ES module through an import map (three, plus the addons RoundedBoxGeometry and RoomEnvironment). Load assets/wood.webp, assets/posters/thumbs.webp and the sixteen prints assets/posters/p01.webp to p16.webp. Four more prints are typographic and drawn in code.

LOOK
- Full-screen WebGL canvas on a deep ink background #0D1416. Text #E8ECEA, muted text #8D9A98, hairlines rgba(232,236,234,.14). Fonts: Gloock (display serif, upright only) and Manrope 400/500/600/800 from Google Fonts. No italics, arrows, dot separators, eyebrow labels or badges anywhere.
- Header 30px from the top, 44px side margins: "Riffle" in Gloock 27px on the left. Nav on the right in Manrope 500 13px muted with 34px gaps: "Prints", "Artists", "Framing", "Bag 0" (the count is live).
- Bottom left, 44px in: the heading "The Winter Bin" in Gloock 74px, line-height .98, letter-spacing -0.022em. Under it a 14px muted line, max 340px wide: "Twenty prints on cotton rag, flipped by hand. Drag or scroll to riffle through, click a print to pull it out."
- Bottom right, right-aligned: the front print's title in Gloock 25px. Under it two 13px muted lines, "Artist, medium" and "From €NN" (the price in ink colour). The block fades and rises 5px over 0.22 s each time the front print changes.
- The scene: an open browse bin of pale ash wood. Camera yaw 24°, elevation 38°, distance 2.42 m, target (0, 0.30, 0.06), FOV 30°, shifted with setViewOffset(-10% of width, -3% of height) so the bin sits right of centre. Matte floor #1A2427, fog #0D1416 from 3.6 to 7.5 m.
- Bin, in metres: inner size 0.60 × 0.48, 18 mm walls, 20 mm floor, front board 0.19 tall, back board 0.44, sloped trapezoid sides. Every board is a RoundedBoxGeometry with a 3 mm radius. A small brass plate (metalness 1, roughness .32) on the front holds a paper card reading "Winter" in Gloock. A radial contact-shadow plane sits under the bin.
- Twenty prints, 0.50 × 0.75 m (2:3). Image prints are composed on a 1024×1536 canvas: paper #F3F4F1, the image inset 7.5% of the width on the sides and top, and a bottom margin with the title in Gloock (2.4% of the height) on the left and "Artist, Medium" in Manrope 500 (1.25% of the height, #6E7678) on the right. Typographic prints are full bleed:
  "Slow Days": #E3452C, black Manrope 800 360px with -18px tracking, a black disc, small lines "Sat", "Sun", "Weekend edition", "Printed in two inks".
  "1972": #2433A6, white Gloock 560px stacked "19" / "72", "A year in colour", "Edition of 200".
  "Open Late": #141617, pink #F0B5C3 Gloock 330px, a crescent moon, "Kitchen until two".
  "Early Hours": #D9DEE2, an ochre #D69E33 sun disc, Gloock 190px, "Six to eight, every morning".
- Print backs: grey board #8E918C with fine hashed fibre noise.
- Catalogue, front to back (title, artist, medium, base price in €): Stair, Noon, Teo Vallin, Photograph, 46; Ginkgo Fall, Mira Oshiro, Gouache, 42; Slow Days, Studio Hollis, Screen print, 38; Blue Hour Stacks, Ines Marló, Photograph, 48; Shape Study 4, Ada Brenner, Screen print, 42; Desert Modern, Cal Ruiz, Photograph, 46; Parrot Tulips, Noor Halvorsen, Oil on linen, 48; The Long Left, Kai Moana, Photograph, 46; Nineteen Seventy-Two, Studio Hollis, Screen print, 38; Lace in Blue, Elsie Morrow, Cyanotype, 42; Red Boat, Grey Lake, Jonas Feld, Aerial photograph, 46; Shutters at Noon, Lucia Ferro, Photograph, 44; Plum over Ember, Rafael Okoye, Acrylic on canvas, 48; Open Late, Studio Hollis, Screen print, 38; Tram in Fog, Henrik Sall, Photograph, 44; Maidenhair, Elsie Morrow, Herbarium print, 42; Nautilus Stair, Teo Vallin, Silver gelatin, 46; Salt Morning, Ines Marló, Photograph, 44; Early Hours, Studio Hollis, Screen print, 38; Seed Head, Mira Oshiro, Photograph, 44. Give each a one-sentence description.
- Product panel (left edge at 57vw, width min(400px, 31vw), vertically centred): "Artist, medium" 13px muted; title Gloock 50px; description 14px/1.6 muted; label "Size"; three 50px rows with hairline borders, each with a 14px radio dot, the size and its price: "40 × 60 cm" (base), "50 × 75 cm" (+18), "70 × 105 cm" (+44). Then the price in Gloock 34px beside a 50px "Add to bag" button (#E8ECEA fill, dark text, 3px radius; it reads "Added to bag" for 1.4 s), the line "Giclée on 308 g cotton rag. Ships rolled in a tube." and an underlined text link "Back to the bin".
- Light: warm spot #FFF6EC (2.6, angle .62, penumbra .85, decay 0) at (-1.25, 2.7, 1.55) with 2048 PCF soft shadows (bias -0.0004, normalBias 0.012); hemisphere #D5DEE0 / #151B1D at .55; cool rim #BFD4E0 at .55 from the back right; RoomEnvironment at .22. NeutralToneMapping, sRGB output.

ASSETS
- assets/posters/p01–p16.webp (1024×1536): the artworks (see the asset prompts).
- assets/posters/thumbs.webp (768×1152): the same sixteen as a 4×4 grid of 192×288 tiles, for the first frame.
- assets/wood.webp (1024×512): pale ash grain; sides use repeat (1/0.62, 1/0.31); material colour #C9C6C0, roughness .68.

HOW IT RENDERS
- Each print is a PlaneGeometry(0.5, 0.75, 12, 30) translated so its bottom edge is the hinge, in a group at y = 0.02, z = 0.24 - 0.09 - i × 0.0153.
- MeshPhysicalMaterial (roughness .62, clearcoat .45, clearcoat roughness .3, DoubleSide) patched in onBeforeCompile. With v = y/0.75 and u = x/0.25 the vertex shader adds dz = uBend×0.75×v² + uCup×u² + uCorner×smoothstep(.72, 1, v)×u⁴ (uCup .006, uCorner .012) and builds normals from the analytic derivatives. The fragment shader uses the board colour when !gl_FrontFacing.
- CanvasTextures with maximum anisotropy. At boot every print is composed from the thumbnail sheet at 320×480 so the first frame is sharp, then each full image is streamed, recomposed at 1024×1536 and swapped in.
- Three passes per frame (autoClear off): the bin on layer 0 with shadows; a full-screen #0D1416 veil at up to 80%; clearDepth, then the lifted print alone on layer 1 with an extra key light (#FFF8F0, up to 1.6) and a soft radial shadow plane 5 cm behind it. Pixel ratio min(devicePixelRatio, 2).

INTERACTION
- Drag on the bin: every 46px of vertical travel flips one print (down forward, up back); a release faster than 700 px/s queues up to 5 more. Wheel: one flip per 40 units, at most one per 70 ms. Arrow keys flip one.
- Hovering the front print raises it 12 mm and tips it 6° upright; clicking it pulls it out. Clicking a flipped print flips back one.
- Product view: size rows change the price and the print's scale (0.9 / 1.0 / 1.1); "Add to bag" raises the bag count; "Back to the bin", Esc or a canvas click drops the print back. The pointer tilts the floating print up to ±0.08 / ±0.11 rad. In the bin view the camera yaw follows the pointer by ±2°.
- After 7 s without input, flip one print every 2.2 s, reversing at either end.

MOTION
- Fixed 1/60 s simulation. Queued flips leave at most one per 0.072 s, each kicking its print with 3.2 rad/s.
- Each hinge is a spring, acceleration = 95×(target - angle) - 7.5×velocity. Standing target -9°. Flipped target (25 - 0.25×i)°, so flipped prints lean on the front board and on each other. A hard contact at the target reflects velocity at ×-0.3, so prints land with a small bounce.
- Paper flex is a second spring (stiffness 300, damping 8) toward clamp(-velocity×0.05, ±0.35); each contact adds velocity×0.55 to it, so sheets whip and wobble as they land.
- Pull-out: over 0.40 s (ease-out cubic) the print rises 0.24 m, slides 0.26 m forward and straightens. From 0.30 s, over 0.74 s (ease-in-out cubic), it slerps to a camera-facing pose centred at NDC x -0.27, at the depth where it fills 70% of the screen height, then settles with a bend wobble 0.035×sin(14t)×e^(-5t). The veil fades in over 0.30–0.95 s; the panel children slide in 18px with a 0.09 stagger from 0.55 s. Size spring: stiffness 170, damping 18.
- Return: 0.52 s back to the lift pose, then from 0.46 s a 0.26 s ease-in drop into the slot; the print lands upright at -1.6 rad/s and bounces back to -9°.

RECORDING MODE
With ?capture=1, add body.is-capture, show a scripted cursor #capCursor, and expose window.__ready() and window.__seek(t). Every frame is a pure function of t: the simulation re-runs from 0 in fixed steps, cached by frame, and the camera yaw sweeps -2.5° to +2.5° over 7 s. Timeline: press on the front print at 0.30 s and drag 336px down until 1.62 s (seven flips); hover "The Long Left" from 2.25 s; click at 2.62 s to pull it out; pick "70 × 105 cm" at 4.30 s; click "Back to the bin" at 5.12 s; wheel flips at 6.18 and 6.44 s.

QUALITY BAR
- 60 fps at DPR 2. No blank frame while images load.
- Prints read as paper in sleeves: curl, flex on landing, soft shadows on each other and the bin, grey board backs. Flipped prints stay leaning on the front board, never lying flat beyond the bin.
- Pale timber with rounded edges and a contact shadow; no orange wood.
- Text never overlaps the bin or the floating print.
```

### Asset prompts

#### p01.webp … p16.webp (1024×1536, WebP)
The sixteen artworks, inset with a paper margin and caption on each print. Any image model.

```text
<SUBJECT> Fine-art print artwork for a poster shop, portrait 2:3, the artwork fills the whole frame edge to edge: no border, no white margin, no frame, no mockup, no wall, no room, no text, no letters, no numbers, no logos, no signature, no watermark. Museum-quality, rich but controlled colour, real print texture.

<SUBJECT> variants:
p01 Photograph: long-exposure seascape at blue hour, three dark basalt sea stacks rising from silky misted water, low horizon, sky fading from dusty rose #D9A7A0 to slate blue #4B6075, calm and minimal, shot on medium-format film, fine grain.
p02 Botanical: a single pressed fern frond (maidenhair) centred on handmade cool-grey paper #DADDD8, herbarium specimen style, photographed flat from above under soft daylight, delicate shadows, tiny paper fibres, muted green #5E7A4E.
p03 Architecture photograph: brutalist concrete staircase climbing a raw board-marked concrete wall, hard midday sun throwing a crisp diagonal shadow, deep cobalt sky #1F4FB8 in the top third, graphic and geometric, Kodak Ektar colour.
p04 Botanical cyanotype: Queen Anne's lace flower heads and stems exposed as a cyanotype, white silhouettes on deep Prussian blue #12355B, visible brush-coated edges inside the frame, soft photogram detail, archival.
p05 Photograph: vast pale salt flat at sunrise, a tiny lone walker far away in the lower third, mirror-thin layer of water reflecting a pastel sky #E9D6E4 to #BFD3E6, enormous negative space, airy and quiet.
p06 Architecture photograph: close crop of a sun-washed Mediterranean facade, pale apricot plaster #E7B48F, two tall mint-green wooden shutters #8CC4B0 half open, a long cast shadow of a balcony rail, flat frontal view, film grain.
p07 Botanical still life painting: three dark burgundy parrot tulips with ruffled petals bending out of a slim glass vase, deep green-black background #10170F, Dutch-master chiaroscuro lighting but modern minimal composition, visible oil brushwork.
p08 Abstract print: bold geometric composition of overlapping circles, half circles and a single bar in vermilion #E2452B, ultramarine #2338A8, ochre #E0A82E and black on warm white paper #F3F1EC, screen-print texture with slight misregistration, Bauhaus inspired.
p09 Photograph: a city tram at night in thick fog, warm sodium streetlights #F0A040 blooming in the mist, wet cobblestones reflecting light, deep teal shadows #0F2A33, cinematic 35mm film, moody.
p10 Architecture photograph: mid-century modernist desert house with a flat roof and floor-to-ceiling glass, turquoise swimming pool #3FB6C8 in front, one tall palm, late afternoon golden light, long shadows, clear sky #9FC6E6.
p11 Botanical gouache painting: a scatter of golden-yellow ginkgo leaves #E2B43A on a deep bottle-green ground #183A2C, flat graphic placement with fine vein detail, matte gouache texture.
p12 Aerial photograph: looking straight down at a glacial alpine lake, milky turquoise water #5FB7B2, a single tiny red rowing boat #C8352B, a strip of grey stone shore along one edge, quiet and graphic.
p13 Abstract colour-field painting: two soft-edged stacked rectangles of saturated colour, upper deep plum #5A2140, lower burnt orange #D2662A, on a dark oxblood ground #3A1418, feathered brushed edges, canvas weave visible.
p14 Architecture photograph in black and white: looking straight up a white spiral staircase from the bottom, a perfect nautilus curve of stair edges, strong contrast, silver gelatin print texture.
p15 Photograph: a single surfer riding a towering glassy green-blue wave #2F7F86, spray backlit by low sun, shot from the water, grainy 1970s film colour, sense of scale.
p16 Botanical macro photograph: a dandelion seed head, every seed parachute crisp, on a pure deep charcoal background #1A1C1E, soft side light, monochrome silver tones, extremely fine detail.
```

#### thumbs.webp (768×1152, WebP)
Not generated: the sixteen artworks above, resized to 192×288 and tiled 4×4 in order p01–p16, used only for the instant first frame.

#### wood.webp (1024×512, WebP)
Timber grain for the bin boards. Any image model; the delivered texture is the result desaturated to 42% colour and brightened 8% for a pale ash tone.

```text
Seamless flat texture of planed white oak timber, straight fine grain running horizontally, pale honey tone #C9A77C with darker grain lines #9C7A52, a few tiny pin knots, matte oiled finish, photographed perfectly flat and evenly lit, no shadows, no vignette, no edges, no text. Used as a wood texture on a 3D crate.
```
