## 07 · Tarrow
> A deck of 24 printed picture cards on a grey table. It deals itself into a fan, riffle-shuffles, then binds into a ring-bound book whose pages flip as you scroll. Hover a dealt card and it lifts and tilts toward the light.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that plays a card-dealer story with 24 real, thin 3D cards on a table. Use three.js 0.170.0 from unpkg as an ES module, with an import map mapping "three" to https://unpkg.com/three@0.170.0/build/three.module.js so RoomEnvironment (examples/jsm/environments/RoomEnvironment.js) can load. Fonts come from Google Fonts: Instrument Serif (regular and italic), Geist 400/500 and Geist Mono 400/500. Load 24 photographs from assets/plate_01.jpg ... plate_24.jpg and print each onto a card face drawn on a canvas at load time.

LOOK
- Page background #D6DADF. A fixed full-screen WebGL canvas shows a table of cool grey cloth. On top of it is a fixed radial vignette: radial-gradient(120% 95% at 50% 42%, transparent 55%, rgba(20,24,30,0.10) 100%).
- Nav (fixed, padding 30px 56px 0, baseline aligned, no background): left "Tarrow" in Instrument Serif 30px, letter-spacing -0.01em, #14171B. Right links in Geist 13px, #4A515B, 34px gap: "Decks", "Bindery", "Journal", and "Open the studio" in #14171B with a 1px rgba(20,23,27,0.35) underline (padding-bottom 2px).
- Headline, fixed bottom-left (left 56px, bottom 46px): Instrument Serif, clamp(60px, 6.1vw, 92px), line-height 0.96, letter-spacing -0.018em, #14171B. It reads "Twenty-four plates," and underneath it one italic word in deep green #0E3B33 that changes with the story: "dealt.", then "shuffled.", then "bound.". The word sits in a line box 1.04em tall with overflow hidden.
- Aside, fixed bottom-right (right 56px, bottom 54px, width 268px): Geist 13.5px, line-height 1.55, #4A515B: "A printed deck that deals, riffles and binds itself on the table. Hover a card to lift it into the light." Below it, 14px down, an underlined link "Hold the deck" (13px, #14171B).
- No pills, no tags, no step numbers, no glows. The palette is cool grey, near-black ink #14171B, white card stock #F7F8FA and one deep green #0E3B33.

ASSETS
- plate_01.jpg ... plate_24.jpg, 768x1024 JPEG: bright high-key editorial photographs (see the asset prompt).

CARD FACES AND BACK (canvas, 768x1076 each, sRGB, anisotropy up to 8, mipmaps)
- Face: fill #F7F8FA. The photo is cover-cropped into a rounded rect at (34, 34), 700x862, radius 14, with a 2px rgba(20,23,27,0.10) hairline. Below it, the title is set in Instrument Serif 76px (letter-spacing -1px, #14171B) at x 32, baseline 1006. On the right sit a Roman numeral (I...XXIV) in italic Instrument Serif 40px, #0E3B33, baseline 1002, and "TARROW · 2026" in Geist Mono 19px, letter-spacing 2px, #7A818B, baseline 1036.
- Titles in plate order: Poppy, Linen, Lemon, Borzoi, Prism, Citrus, Ascent, Chrome, Sprint, Tulip, Lane, Cockatoo, Orchard, Espresso, Leap, Dune, Fold, Salt, Lagoon, Refract, Air, Fraise, Arctic, Spines. Card i shows plate (i*7) mod 24, so neighbours never share a colour story.
- Back (shared by all cards): fill #0E3B33. Inside a rounded rect inset 46px (radius 18), a field of 100 wavy diagonal hairlines (x = k*18 + sin(y*0.035 + k*0.4)*9 + y*0.18) at rgba(206,229,219,0.13), 1.2px. Two hairline frames, inset 46px (1.6px, alpha 0.55) and 58px (1px, alpha 0.32). In the centre is a rosette of 36 ellipses (radii 196x64) rotated across 180 degrees, alternating alpha 0.30/0.50. Over it sits a green disc of radius 70 with a hairline ring, holding an italic Instrument Serif "T" at 92px in #DCEDE5.

HOW IT RENDERS
- Renderer: antialias, DPR min(devicePixelRatio, 2), sRGB output, NeutralToneMapping at exposure 1.0, PCFSoftShadowMap. scene.background and Fog(#D6DADF, 14, 26). The environment is a PMREM of RoomEnvironment at environmentIntensity 0.36. Camera: PerspectiveCamera fov 30.
- Lights: one DirectionalLight, white, 2.9, at (-3.6, 9.0, -2.6) aimed at (0, 0, 0.3), casting shadows (2048 map, ortho frustum ±5.5, bias -0.0004, normalBias 0.012, radius 4). One HemisphereLight #F4F7FB / #B0B6BF at 0.22.
- Table: a 60x60 plane, MeshStandardMaterial colour #D0D4DA, roughness 0.94, receiving shadows. Its map is a 512px canvas of fine random grain (values around 214, ±7, slightly blue), repeated 18x18.
- Card: 1.0 x 1.4 world units, corner radius 0.06, thickness 0.010. Build it from three meshes in a Group: a top ShapeGeometry (face, uv mapped from the shape bounds) at +thickness/2, a bottom ShapeGeometry (back) at -thickness/2, and an ExtrudeGeometry of the same rounded shape whose cap group is hidden and whose side group uses MeshStandardMaterial #ECEEF0, roughness 0.85. Face and back use MeshPhysicalMaterial (roughness 0.5, clearcoat 0.45, clearcoatRoughness 0.32 for faces; roughness 0.55, clearcoat 0.35 for the back). All parts cast and receive shadows, so cards shadow each other.
- Rings: 9 TorusGeometry rings (radius 0.135, tube 0.011), MeshStandardMaterial #4A5058, metalness 1, roughness 0.24. They sit along the spine at x = 0, y = 0.125, spread across z from 0.3 - 0.6 to 0.3 + 0.6.
- Everything is a pure function of story time T (seconds). cardPose(i, T) returns a position and quaternion. Write the orientation as Euler(pitch, yaw, roll, 'YXZ'), where roll = PI means face down.

MOTION (story time T)
1. Stack, 0 to 0.30 s: 24 cards face down at (0, k*0.010, 1.25), top card i = 0. They start with seeded jitter (±0.06 x, ±0.05 z, ±0.08 rad yaw) and square up with easeOutCubic over 0.34 s.
2. Deal: card i leaves at 0.30 + i*0.066 s, flight 0.62 s. Its target is a fan arc centred on the stack: angle a = lerp(-74°, 74°, i/23), position (sin a * 3.45, 0.005 + i*0.003, 1.25 - cos a * 3.45), yaw -a, so every card points outward. Position eases with easeOutCubic. The card is airborne for the first 55% of the flight (height 0.42 to 0.58 · sin(PI·u/0.55)) with pitch -0.16 times the same curve, then slides the last ~9% along the cloth. It flips face up in the air (roll from PI to 0, easeInOutCubic over u 0.04 to 0.50). It spins by a seeded ±0.65 rad · sin(PI·e), and settles with a yaw wobble of 0.055·e^(-9s)·sin(17s) after landing.
3. Gather, 3.36 s + |i - 11.5|*0.022 s, 0.46 s each, easeInOutCubic with a small lift arc. Cards 0-11 go to a left half-deck at (-1.05, 0.25), cards 12-23 to a right half-deck at (1.05, 0.25), yaw 0.
4. Riffle: from 4.06 s (0.15 s) both halves tilt up their inner edges by 0.33 rad around their outer edges. Cards then release bottom first, alternating left and right (order m = 2k or 2k+1) at 4.22 + m*0.024 s. Each drops in 0.17 s (height eased in, as if falling) to an interleaved stack, offset ±0.20 in x. From 4.86 to 5.06 s the two halves push together into one square deck.
5. Bind: from 5.06 s (0.34 s) the deck slides so its left edge sits 0.06 from the spine at x = 0 (centre x 0.56, z 0.3). The rings pop in from 5.16 s, staggered 0.03 s each. Each scales with a spring (1 - e^(-6.5u)·cos(5.2u)·(1-u), over 0.34 s) and unrotates from 1.2 rad.
6. Flip: the top six pages rotate by theta = PI around the spine axis (z axis through (0, 0.125)). Starts are 5.46, 5.78, 5.98, 6.13, 6.25 and 6.36 s, with durations 0.46, 0.40, 0.36, 0.33, 0.31 and 0.30 s, easeInOutCubic. Each lands with a small damped bounce, so the pages flick faster and faster. Flipped pages show the green back on the left and the next photograph on the right.
- Camera blends between three poses with smoothstep weights (3.25 to 4.3 s and 4.95 to 5.85 s). Deal: position (0, 9.2, 7.6), looking at (0, 0, -0.05). Shuffle: (0, 5.6, 5.2) looking at (0, 0, 0.05). Book: (0, 3.9, 3.55) looking at (0, 0, 0.52). It adds a slow drift of sin(T*0.35)*0.18 in x, plus cursor parallax (x·0.25, y·-0.15).
- Headline word: "dealt." changes to "shuffled." at 3.38 s and to "bound." at 5.06 s. Each change takes 0.42 s: the old word rises 70% and fades in its first 55%, and the new word rises in from +70% (easeOutCubic) and fades in over its last 65%.

INTERACTION
- Hover (the signature detail): raycast the card faces and backs. A card that has landed in the fan lifts 0.36 units and tilts 0.24 rad toward the key light, plus up to 0.15 rad toward the cursor's position on the card. A spring per card drives it (stiffness 170, damping 20). Its real shadow slides and spreads on the cloth and over the neighbouring cards. The cursor becomes a pointer.
- Cursor-steered light: the key light moves with the smoothed cursor (x·1.6·0.6, z·-1.2·0.6), so every shadow on the table swings gently as the mouse moves.
- On load the deal plays by itself (T from 0 to 2.62 s in real time). After that, scrolling a 440vh track scrubs T from 2.62 to 7.0 (shuffle, bind, page flips) with exponential damping (1 - e^(-6dt)). Scrolling back un-flips the pages.

RECORDING MODE
- With ?capture=1 the body gets "capture-mode is-capture", the page stops scrolling, and a black arrow cursor (white 1.3px outline) is shown. window.__ready() returns true once fonts, plates and textures are uploaded. window.__seek(t) renders story time T = t with nothing carried over from earlier frames.
- Scripted cursor: it enters from the right at 1.75 s and reaches the "Tulip" card (fan slot 15) at 2.55 s. The card lifts (spring from 2.5 s, released 3.12 to 3.38 s) while the cursor circles a little on it. The cursor rests at (80%, 70%) through the shuffle, moves to the book's right page by 5.4 s, and makes a small leftward flick with each page turn. The clip is 7.0 s at 60 fps. Thumbnail at 2.95 s.

QUALITY BAR
- 60 fps at DPR 2 on a laptop: 24 cards (72 meshes), one 2048 shadow map, no post-processing.
- Cards must read as real card stock: visible thickness, rounded corners, satin clearcoat sheen, soft contact shadows that grow as a card lifts. Rings must read as metal.
- Every pose is a pure function of time, with seeded randomness only.
- Keep text away from the cards at 1440x900: the fan sits above the headline, and the book sits centred above it.
- No beige, no neon, no extra labels.
```

### Asset prompts

#### plate_01.jpg … plate_24.jpg (768×1024, JPEG)
Twenty-four bright editorial photographs. Each is cover-cropped into the picture window of one card face.

```text
Editorial campaign photograph for a poster series. Subject: SUBJECT. Composition: portrait 3:4, the subject large and centred with clean space around it, one clear focal point, reads instantly at small size. Camera: medium-format photo, sharp focus on the subject, true-to-life detail. Lighting: bright, high-key, high contrast, crisp shadows, clean whites. Palette: bright whites and cool greys with one or two saturated accents (cobalt #1F3BFF, tangerine #FF5A1F, lemon #FFD400, red #E8192C, turquoise #12C5C9); never dark or muddy, never beige. No text, no labels, no logos, no watermark, no border.

SUBJECT, one image each:
01 a white ceramic bottle vase holding one orange poppy, standing on a white plinth in front of a saturated cobalt blue (#1F3BFF) seamless backdrop, hard late-morning sun casting a crisp diagonal shadow
02 a woman in a crisp white linen shirt seen from behind, hair tied up, against a cloudless saturated cobalt blue sky, low camera angle, hard bright sun, white fabric glowing
03 a sculptural lemon-yellow (#FFD400) moulded plastic lounge chair on a bright white seamless studio floor, hard sun from upper left, long crisp shadow
04 a white borzoi dog sitting elegantly on a pale cool-grey seamless studio backdrop, soft bright high-key light, sharp fur detail
05 a stack of five translucent coloured glass cubes (cyan, amber, magenta, cobalt, clear) on a pure white surface, bright sunlight throwing coloured caustics across the white
06 halved blood oranges and tangerines arranged on a bright white plate, top-down view, hard sunlight, juicy saturated orange and red, crisp shadows
07 a curving white modernist concrete staircase against a deep cobalt blue sky, hard sun, strong graphic light and shadow, architecture photo
08 a polished chrome sphere resting on a pastel pink cylindrical plinth, bright white studio, the sphere reflecting the studio, soft contact shadow
09 a bright red unbranded running shoe floating mid-air against a pale ice-blue (#CFE3FF) backdrop, sharp studio light, slight motion
10 a bouquet of red and pink tulips wrapped in white paper lying against a white plaster wall, hard window sun with crisp leaf shadows
11 a single swimmer seen directly from above in a turquoise outdoor pool with white tile lines, bright sun, sparkling water caustics
12 a white sulphur-crested cockatoo perched on a branch, crest raised, against a saturated cobalt blue backdrop, crisp studio light
13 a glossy green apple balanced on the corner of a white cube, against a saturated emerald green (#00A86B) backdrop, hard sun, crisp shadow
14 a cobalt-glazed ceramic espresso cup and saucer on white crumpled linen, top-down, bright morning sun, steam wisp
15 a dancer mid-leap in a flowing red dress against a bright white cyclorama, frozen motion, fabric arcing, crisp high-key light
16 bright white sand dunes with one small figure in an orange coat walking on the ridge, saturated blue sky, hard sun, minimal composition
17 an abstract folded white paper sculpture with crisp creases, casting soft blue shadows on a white surface, bright cool daylight
18 a white vintage-style unbranded roadster parked on a bright salt flat under a saturated blue sky, hard sun, heat haze on the horizon
19 a pink flamingo standing on one leg in shallow turquoise lagoon water, bright tropical sun, white sand, crisp reflection
20 a clear glass perfume bottle without any label on a white surface, sunlight throwing cyan and yellow caustics and rainbow refractions across the white
21 a skateboarder silhouetted mid-air above a white concrete ramp edge against a saturated cobalt blue sky, low angle, hard sun
22 a bowl of bright red strawberries on a cobalt blue tablecloth, top-down, hard sunlight, crisp shadows, saturated
23 a white arctic fox sitting in fresh bright snow, high-key, cool blue shadows, sharp fur detail, clean minimal frame
24 a tall stack of colourful hardcover books with plain coloured spines (tomato red, cobalt, lemon, mint) on a white table against a white wall, hard sun, no text on spines
```

#### Card back, table grain (drawn in code)
No image model. The green card back (guilloche hairlines, rosette, "T" monogram) and the table's fine grain are drawn on canvases at load time, as the build prompt describes.
