## 02 · Aurelia Press
> A sunlit sky story for a gilding studio: scroll and a hand nudges a real 3D gold-leaf pear off its olive branch, it spins down through the clouds past serif headlines and photo cards, and settles into a heap of gilded pears.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that tells a scroll story for "Aurelia Press", an editorial brand and packaging studio. A gilded pear hangs from an olive branch in a sunlit sky and a hand reaches out and nudges it. The pear drops through the clouds past serif headlines and photo cards, then comes to rest inside a heap of gold-leaf pears. The pear is real 3D, drawn with three.js 0.170.0 loaded from unpkg as an ES module through an import map. Everything else is HTML and CSS layered over photographic images from assets/: sky.jpg, clouds.webp, branch.webp, hand.webp, heap.webp, heap_front.webp, leaf.webp, env.jpg, gold_normal.jpg, gold_rough.jpg, card_gild.jpg, card_box.jpg, card_grove.jpg and card_plinth.jpg.

LOOK
- Fonts (Google Fonts):
  - Instrument Serif (400 and italic) for display type: letter-spacing -0.024em, line-height 0.9, colour #14181C.
  - Inter 400/500/600 for UI text.
  - Pinyon Script for swash capitals, set at 1.16em, line-height 0.6, translateY(0.05em).
- Colours: ink #14181C, soft ink #2A343D, muted #4A5762, hairlines rgba(20,24,28,.12), gold #C9952C, deep gold #7A5512, page fallback #8DC1DF.
- The stage is fixed and full-viewport. In live mode the body is 620vh tall, so window scroll drives the story.
- Nav: fixed, padding 28px 6.5vw 16px.
  - Left: a small black pear-and-two-leaves mark (28×24) and "Aurelia" in Instrument Serif 23px.
  - Right: Home, Studio, Craft and Contact in Instrument Serif 16px, 36px apart, opacity .86.
- Hero copy, bottom left (left 6.8vw, bottom 10vh):
  - Headline "We craft your / Brand like / Burnished Gold" at clamp(54px,5.3vw,80px), with B and G as swash capitals.
  - Sub at 12.5px/1.55, max 318px: "From quiet conviction to unforgettable identities, we shape every surface of your brand with editorial rigor and tactile precision."
- Hero card, top right (right 6.4vw, top 19.5vh, 252px wide): a glass card titled "Craft shaped to endure".
  - A five-row cadence list: Direction 1 wk, Identity 3 wks, Packaging 4 wks, Print & Foil 2 wks, Launch 1 wk. 11.5px, tabular numbers, hairline rows.
  - A full-width 38px "Estimate Scope" button: 10.5px, weight 600, 0.12em tracking, uppercase.
  - Below the card, the note "Measure the cadence behind your next edition, from first concept to gilded press proof."
- Bottom right: a black "Let's Start →" button, 46px tall, 9px radius, with a 4px white ring at 42%.
- Bottom centre: the cue "Scroll to explore" (10.5px, 0.16em, uppercase).
- Glass style: rgba(255,255,255,.56) with backdrop-filter blur(18px) saturate(1.35), a 1px rgba(255,255,255,.72) border, 18px radius, an inset top highlight and a 0 26px 50px -22px rgba(18,44,64,.34) shadow.
- Mid headline, centred at top 12.5vh and behind the pear: "You think Craft is / Made in a / Single Draft?" at clamp(54px,5.4vw,80px), with S and D as swash capitals.
- Left card (left 5.4vw, top 40vh, 25.5vw wide, max 380px): glass with 8px padding, on a grid of 41% / 59%.
  - Left column: two stacked 5:6 photos with 11px radius (card_gild, card_box).
  - Right column: "Laid by hand, leaf by leaf" in Instrument Serif 21px, then two items, each with a hairline above (heads 11px weight 600, body 10.4px):
    - "Close-ups catch every seam": "Twenty-four-karat leaf, pressed with a soft brush until the surface reads as one burnished skin."
    - "Packaging that keeps the promise": "Foil, emboss and cotton board carry the same finish from the first proof to the shelf."
  - Then the italic deep-gold note "A living archive of burnished forms."
  - Under the card: "From concept to finished edition, we shape every detail of your brand with strategy, craft, and editorial precision."
- Right stack (right 5.4vw, top 17.5vh, 22.4vw wide, max 336px):
  - Heading "Great identities / aren't rushed." at 27px.
  - Sub "Sculpted through patience, press proofs and luminous finish."
  - Two glass photo cards, each with a 3:2 photo at 11px radius:
    - "Harvested at the right light", with the italic tag "Grove" (card_grove).
    - "Light reveals true finish", with the tag "Studio" (card_plinth).
- All cards sit in a full-screen band. Its mask is transparent for the top 74px and fully opaque from 118px down, so cards never slide under the nav.
- Finale, centred at top 9vh:
  - Headline "Hopefully, We've / Won You Over. / Let's Connect" at clamp(52px,5.1vw,76px), with L and C as swash capitals.
  - Sub: "From quiet mark to finished print edition, we shape every detail of your brand with conviction and lasting finish."
  - The e-mail button "( hello@aureliapress.co )" in Instrument Serif clamp(38px,3.9vw,58px). The address uses a dark gold text gradient from #5A3E0E to #2C1E08; the parentheses are 55% ink.
  - A hidden status line "Email copied" (10.5px, uppercase, deep gold).
  - Legal row: "© 2026 Aurelia Press · All rights reserved", "Privacy", "Terms" (11px).
- Sky layers:
  - sky.jpg, sized to cover the viewport with 16% extra height.
  - A sun haze: two screen-blended radial gradients at 97% / -6% in warm #FFF4DA tones.
  - Sun rays: a 260vmax conic gradient of five soft beams (alpha .11 to .24) from the top right, masked to a radial falloff and screen-blended.
  - clouds.webp twice: as a mid layer (1.06vw square), and mirrored, 1.55× larger and blurred 2px as a near layer in front of the pear.

ASSETS
- Sky, clouds, branch, hand, heap and the four card photos are images (prompts below).
- heap_front.webp is the heap image cut down to its big front pear.
- leaf.webp is a cut-out pear leaf used as the 3D leaf's texture.
- env.jpg is a 2:1 grove panorama used only for reflections.
- gold_normal.jpg and gold_rough.jpg are code-drawn maps that add only a fine gold-leaf layer (seams, crinkles) to a smooth mirror base.

HOW IT RENDERS
- Layer order (z-index): sky 1, rays and haze 2, mid clouds 3, mid headline 12, branch 20, heap 21, contact shadow 22, pear canvas 23, heap_front 24, hand 25, near clouds 26, cards band 28, hero 30, finale 42, nav 60.
- The canvas: one full-viewport transparent WebGL canvas.
  - DPR is min(devicePixelRatio, 2). Antialias on, NeutralToneMapping at exposure 0.85, sRGB output.
  - PerspectiveCamera with FOV 20 at z 40.
  - Screen pixels map to world units at z=0 as px × (80·tan 10°) / innerHeight.
- Pear body: a hand-built lathe, 200 rings × 160 segments, spaced along a spline through these (radius, height) points, then shifted down 1.15:
  - (0, .10), (.13, .055), (.30, .03), (.58, .11), (.84, .33), (.985, .70), (.97, 1.06), (.84, 1.40), (.67, 1.70), (.545, 2.00), (.475, 2.30), (.43, 2.56), (.355, 2.82), (.22, 3.02), (.08, 3.10), (0, 3.06).
  - Organic shape: r × (1 + .035cos(2θ+.6) + .022sin(3θ+1.3y)·bulb + .012sin(5θ−2.1y) + .01sin(7θ+4y)), where bulb = exp(−((y−.8)/.7)²).
  - The neck leans in +x by .13·max(0,(y−1.1)/2)^1.6.
  - Triangle order is (a, b, a+1) and (b, b+1, a+1), so the outside faces the camera.
  - Average the normals across the seam, and point the pole normals straight down and up.
- Stem: a TubeGeometry of radius .052 along a Catmull-Rom curve (.125,1.80,0) → (.135,2.15,0) → (.19,2.50,.02) → (.31,2.80,.03). Taper it by 1.45 − .6s + .25e^(−18s), which gives a flared base.
- Petiole: a short green tube (#93AE45, roughness .5) that grows out of the stem at 62% of its length.
  - It runs through offsets (.07,.07,.03), (.17,.10,.09) and (.27,.11,.15) from that point, turned 0.47 rad about y toward the camera.
  - Radius .02, tapering from 1.25× to 0.8×.
- Leaf blade: a 1.22-long PlaneGeometry (36×16 segments) carrying leaf.webp. The texture's own flat stalk is cropped off: u runs from .165 to 1.
  - Bending: a V-fold along the midrib (z = .30|y|), a drooping tip (−.20·1.22·s²), a soft edge wave (.012·sin 6πs·edge) and a slight sideways curve of the midrib.
  - Placement: its base sits on the petiole tip, the midrib follows the petiole's end tangent, and the top face turns up and toward the camera.
  - Material: alphaTest .04, double-sided, roughness .42.
- Gold: a smooth mirror. MeshPhysicalMaterial with metalness 1, linear colour (1.0, .66, .22), roughness 1 × the gold_rough map (about .085), and the gold_normal map at normalScale 1 (repeat in u, anisotropy 8). The map is gentle, so the base stays clean and only fine leaf seams and crinkles show. The stem uses the same material with colour (.85, .60, .25) and roughness 2.2.
- Light: one DirectionalLight, #FFF3DC, intensity 2.2, from direction (6, 8, 7).
  - Shadows: PCFSoft, 1024 map. Only the stem, petiole and leaf cast; the body and stem receive.
  - Each frame the light and its target follow the pear: an orthographic shadow box of ±1.6 × pear scale, centred on pear-space (.45, 2.05, .05), with normalBias .012 × scale.
  - On metal a direct-light shadow alone barely shows. So the gold shader (onBeforeCompile, after aomap_fragment) samples the same shadow map and multiplies the indirect specular and diffuse by mix(1, shadow, .72). That puts a visible leaf shadow on the stem and shoulder.
- Reflections turn with 60% of the pear's yaw (scene.environmentRotation.y = 0.6 × yaw), so bright highlights glide across the gold as it spins.
- Environment, built once at load:
  1. Draw env.jpg into a 1024×512 canvas and convert it to linear floats.
  2. Sky: blend 30% photo with a warm base (.60 + .90·h², where h runs 0 at the zenith to 1 at the horizon), and add cloud white at 2.4 × smoothstep((L−.42)/.4). Multiply by two dark azimuth bands, 1 − .7·g(az−.25, σ .06) − .49·g(az−.86, σ .04), so the gold also gets dark reflections.
  3. Ground: replace 72% of each pixel with its row average, so the lower half mirrors a smooth bronze. Desaturate 60% with depth, darken by (1 − .78·depth), and add a sunlit band, × (1 + 1.0·g), just under the horizon.
  4. Blend sky into ground with a smoothstep between 48% and 53% of the height.
  5. Find the brightest sky pixel and multiply around it by 1 + 40·g(σ 3.5px) + 2.5·g(σ 60px).
  6. Flip the rows into a Float32 equirect DataTexture and run PMREMGenerator.
- Each frame, compute the pear's screen centre, body height in px and Euler angles (order ZXY), and render once.
- Contact shadow: a 200×64 element, multiply-blended, made of two radial gradients (core rgba(38,20,2,.78), wide rgba(52,30,4,.40)). Scale it to 1.2× the body height and centre it just under the base, 6% to the left.
- heap_front.webp gets the same size and transform as heap.webp but sits above the canvas, so the lower right of the resting pear disappears behind the front pear.
- Layout:
  - Branch width min(.5vw, 800px); hand width min(.52vw, 820px).
  - Heap width max(1.12vw, 1130px), placed so the nest point, at (55.31%, 71.90%) of the heap image, lands at screen (50%, 96.8%).
  - Pear body height: .235vh on the branch, .34vh while floating, .27vh in the heap.

INTERACTION
- Scroll: target = scrollY / maxScroll. A damped follower, smooth += (target − smooth)(1 − e^(−7.5·dt)), drives t = smooth × 7.4s every frame.
- While the pear floats (t 2.9 to 5.6) it gets an extra 0.35 rad/s of spin from the wall clock.
- Estimate Scope cycles three tiers:
  - "Craft shaped to endure" (the list above).
  - "Flagship house edition": Direction 2 wks, Identity 4 wks, Packaging 6 wks, Bespoke Type 3 wks, Press Run 2 wks.
  - "Focused mark sprint": Direction 4 days, Identity 2 wks, Packaging 2 wks, Print & Foil 1 wk, Launch 3 days.
- Hover states run on a registered --hov number property:
  - Estimate Scope lifts 1px and gains a shadow (0.22s).
  - Photo cards lift 3px, the photo scales 1.045 and the italic tag brightens.
- Let's Start smooth-scrolls to the end. The nav buttons jump to 0, .30, .58 and 1, and the brand mark scrolls to the top.
- The e-mail button copies hello@aureliapress.co and shows "Email copied" for 2.4s. On hover, a 1px gold underline (#C9952C to #E9C56A) grows out from the centre.

MOTION (t in seconds, 0 to 7.4)
- Line reveals: each line sits in an overflow-hidden mask. It enters from +150% (eOut4) and exits to −150% (eIn3).
- Camera descent: d(t) = .05t/7.4 + .40Φ((t−2.45)/.36) + .13Φ((t−4.15)/.62) + .42Φ((t−5.78)/.40), normalised to 0–1, where Φ is the normal CDF.
  - The sky moves up by (height − vh) × (.08 + .84d).
  - The mid clouds move up by (cloud width + .05vh) × d.
  - Speed never jumps between segments.
- 0 to 0.92: the hero rests.
- 0.92: hero lines exit (0.42s, stagger 0.05). The sub, card and button fade out by 1.3 to 1.4.
- 0.9 to 1.95: push-in. Zoom goes from 1 to 1.17 around the branch spur (eIO), and the sky scales to 1.035.
- 0.85 to 1.86: the hand glides from (65.5vw, 69vh) to the pear and scales from 1 to 1.12.
- 1.86: the hand nudges the pear, which swings up to .22 rad.
- 1.95, release:
  - The branch kicks (2.2° × e^(−5.5dt)·sin 15dt), turns 16° and leaves up-left between 2.0 and 2.7.
  - The hand leaves down-right between 2.0 and 2.6.
- 1.95 to 3.0: the pear falls to the centre with its stem tip at 43.5vh, sagging 5vh on the way, and grows to .34vh.
  - Yaw comes from an angular-speed table integrated at 240 Hz: 2.3 rad/s, ramping in from 1.95 to 2.35, halved by 3.7, and stopping between 5.85 and 6.45.
  - Tumble: roll .17sin(1.25t+.4) − .04, pitch .13sin(1.05t), and a .006vh bob.
- 1.7 to 2.56: the near cloud layer sweeps up across the frame (easeInSine).
- 2.58: mid headline lines in (0.62s, stagger 0.09).
- 3.0 to 3.7: the left card rises from +72vh.
- 3.28: right heading lines in. 3.36 and 3.5: the photo cards rise from +70vh (0.7s, eOut3).
- Exits:
  - 4.74 to 4.88: the right sub fades.
  - 4.8: right heading lines exit (0.3s, stagger 0.04), so they are gone before the cards pass.
  - The cards slide up 92 to 95vh (eIn3): left card 5.02 to 5.5, photo cards 5.04 to 5.46 and 5.12 to 5.54.
  - 5.1: mid lines exit.
- 5.25 to 6.35: the pear descends into the nest (eIO) and shrinks to .27vh, settling at roll −.07 and pitch .06.
- 5.3 to 6.3: the heap rises from +62vh (eOut3).
- 6.35, touchdown: a bounce of e^(−7.5dt)·|sin 13dt|·1.2vh and a rock of .05e^(−5dt)·sin 11dt. The shadow fades in from 6.0 to 6.36.
- 5.68: finale lines in (0.62s, stagger 0.08). The sub, e-mail and legal row fade up 14px at 5.98, 6.06 and 6.14.

RECORDING MODE
- ?capture=1 adds is-capture to the body: no scrolling, and an SVG arrow cursor is shown.
- window.__ready() returns true once the fonts, all images (decoded) and the three.js scene are ready.
- window.__seek(t) renders the state at t as a pure function; t also serves as the ambient clock.
- Cursor path, eased with eIO between points:
  - Start at (65.5vw, 60vh).
  - Estimate Scope at 0.55 (hover 0.42 to 1.1).
  - (66vw, 42vh) at 2.3.
  - The grove photo at 4.05 (hover 3.95 to 5.12).
  - (62vw, 56vh) at 5.4.
  - The e-mail at 6.62 (hover from 6.5).

QUALITY BAR
- 60 fps at DPR 2, with one small three.js scene.
- At 2× size the pear reads as luxurious gilding: a smooth mirror base with clean, continuous reflections that glide as it spins, and only fine leaf seams and crinkles.
- No dents or lumps.
- The leaf grows from the stem on its own petiole, is visibly bent and casts a shadow on the stem.
- Branch, hand, heap and card photos are shown at no more than one image pixel per device pixel.
- Every headline is fully legible. Lines leave through their masks before any card crosses them, and no half-faded text sits over clouds.
- The resting pear sits inside the heap, with its base behind the front pear and a soft shadow. It never floats over a gap.
- No pills, badges or neon: quiet type and glass only.
```

### Asset prompts

#### sky.jpg (3840×2160, JPEG)
The far sky plate behind everything; it slides up as the pear falls and scales 1.035 during the push-in.

```text
Photograph of a vast, bright midsummer sky, camera pointed slightly upward from high altitude. Clean gradient from deep cerulean (#4A8FC0) at the top-left to soft powder blue (#9CCBE5) in the middle and luminous pale haze (#E4F1F8) along the bottom edge. A few soft, sunlit cumulus clouds with crisp cauliflower tops sit low along the bottom-left and bottom-right corners; thin, delicate high cirrus streaks cross the upper right. The sun is just beyond the top-right corner: a warm golden-white veil of haze (#FFF4DA) blooms over the top-right quarter, with no visible sun disc and no lens-flare artifacts. The center and upper-left stay open and calm for large serif headlines. Natural color, high dynamic range, very fine cloud detail, tack sharp, medium-format film look. No birds, no aircraft, no land, no text, no logos. Shown full-screen as the far background layer of a website, drifting slowly.
```

#### clouds.webp (3072×3072, WebP with alpha)
Generated on a flat blue screen and keyed to alpha (white and grey-blue cloud body kept, blue spill removed from the fringes). Used as the mid cloud layer, and mirrored, 1.55× and blurred 2px as the near layer that sweeps past the pear.

```text
Photograph-quality sunlit cumulus clouds for a compositing layer: six separate, billowing white cumulus clouds of different sizes scattered over a square frame: a large one in the lower left, a large one at the right edge around the middle, a medium one at the top left, a medium one at the bottom right and two small puffs in between, with wide gaps of empty background between them, especially through the center column. Lit by warm sun from the upper right: bright ivory-white tops (#FFFDF6), soft blue-grey shaded undersides (#B7C7D3), crisp cauliflower edges with wispy fringes. The background behind and between the clouds is one perfectly flat, uniform, saturated blue (#1E6FD9) with no gradient, no haze and no other clouds, like a blue screen, so the clouds can be keyed out. No text, no logos.
```

#### branch.webp (2400×1166, WebP with alpha)
Cut-out olive branch; the pear hangs from its bare spur at 81.44% / 98.93% of the image.

```text
Photograph of a single gnarled olive branch, isolated, entering from the left edge of the frame at about one third of the height and reaching rightward and slightly downward to about 80% of the width. Weathered silver-grey olive bark with fine fissures, two smaller side twigs, and sprays of slender lance-shaped olive leaves (dark sage green #4F6A3A on top, silvery #A9B8A0 undersides) clustered along the top and around the tip. At the right end the branch finishes in one short bare woody spur pointing straight down, ending at about 74% of the width and 72% of the height: this is where a fruit hangs, but there is NO fruit and no olives anywhere. Bright natural sunlight from the upper right: warm highlights on the top edges of bark and leaves, soft cool sky-blue fill in the shadows. Tack sharp, botanical macro detail, natural color. Isolated on a plain flat light sky-blue background (#CFE6F3) with no shadow, for cut-out. No text, no logos.
```

#### hand.webp (2100×1406, WebP with alpha)
Cut-out reaching hand; the index fingertip is at 0.33% / 30.65% of the image and is placed on the pear.

```text
Photograph of a graceful adult human hand and bare forearm reaching up and to the left, entering from the bottom-right corner of the frame (the forearm is cut off by the bottom and right edges). The hand sits at about 35% of the width and 35% of the height, palm turned mostly down and slightly toward the camera, fingers relaxed and gently extended toward the upper left, the index finger reaching farthest as if about to touch a hanging fruit, like the hand of Adam in the Sistine Chapel. Natural light-medium skin with realistic fine texture, faint veins and knuckle creases, short clean natural nails, no jewelry, no sleeve. Bright natural sunlight from the upper right gives a warm rim on the top edges of the fingers and forearm; soft cool sky-blue fill in the shadows. Tack sharp, 85mm lens, whole hand in focus. Isolated on a plain flat light sky-blue background (#CFE6F3) with no shadow, for cut-out. No text.
```

#### heap.webp (3200×1217, WebP with alpha)
The harvest heap that rises at the end, cut out to alpha. Its silver-blue reflections are warmed toward gold (low-saturation bluish pixels tinted warm, highlights and olive leaves kept). The pear nests at 55.31% / 71.90%.

```text
Photograph of a generous low heap of 24-karat gold-leaf gilded pears spanning the full width of the frame, seen from the front at eye level, the bottom of the heap cut off by the bottom edge. About 14 pears of slightly different sizes, some upright, some lying on their sides, a few in front larger; every pear completely covered in real gold leaf with fine crinkles and faint leaf seams, short gilded stems. Sprigs of slender silver-green olive leaves tuck between the pears. Mirror-bright gold: upper surfaces reflect a soft blue sky and white clouds, lower surfaces reflect warm dark bronze (#5A3A10), crisp white specular highlights from bright sun at the upper right, deep soft contact shadows where pears touch each other. The top edge of the heap is an organic gentle arc, highest at the left and right thirds, with a shallow open dip at the center top where one more pear could rest. Tack sharp, luxurious still-life photography. Isolated on a plain flat light sky-blue background (#CFE6F3), nothing above the heap, for cut-out. No text, no logos.
```

#### heap_front.webp (3200×1217, WebP with alpha)
Not a separate image: heap.webp with everything removed except the big front pear below the nest, cut along its rim 2px inside the edge with a 0.6px feather and faded out to the right. It is laid over the 3D pear with the same size and transform as the heap, so the pear rests inside the heap instead of in front of it.

#### leaf.webp (1024×513, WebP with alpha)
Cut-out pear leaf, used as the texture of the curled 3D leaf on the stem.

```text
Photograph of a single fresh pear leaf with a short slender petiole: glossy, oval with finely serrated edges and a pointed tip, dark green (#3E6B2A) with a lighter midrib and fine visible veins, lying flat, seen straight from above, petiole pointing to the left and tip pointing to the right, the leaf filling about 85% of the width. Soft, even natural daylight with only a subtle waxy sheen, so it can be relit in 3D. Isolated on a plain flat light sky-blue background (#CFE6F3), no shadow, for cut-out. No text.
```

#### env.jpg (1024×512, JPEG)
Reflection source only, never shown. At load it becomes a float equirect: the sky is graded to bright warm white with its clouds pushed to white, and two dark azimuth bands are added. The ground is smoothed to its row averages and darkened, with a sunlit band under a soft horizon, and a ×40 sun hotspot is added before PMREM.

```text
Seamless equirectangular 360-degree panorama (2:1) of a sunlit Mediterranean olive grove at midday, for use as a reflection environment map. The horizon is a straight line exactly at the vertical middle. Upper half: clear deep blue sky (#3F86C2 at the top fading to #CFE6F3 at the horizon) with scattered bright white cumulus clouds and a small brilliant sun high up at about 62% of the width. Lower half: rows of silvery olive trees near the horizon, then dry golden grass and warm ochre earth (#8A6A3A to #4A3418) filling the bottom. Even, natural, photographic; the left and right edges match seamlessly. No people, no buildings, no text.
```

#### card_gild.jpg (640×800, JPEG)
Top photo of the left card.

```text
Editorial close-up photograph: a gilder's hands applying a sheet of 24-karat gold leaf to a ripe pear with a soft, wide squirrel-hair gilding brush, on a white linen cloth over a pale oak workbench. The pear is half gilded: the gilded half mirror-bright with fine leaf crinkles, the other half natural green-yellow skin. A booklet of loose gold leaf and a gilder's knife lie nearby, slightly out of focus. Soft north-window daylight from the upper right, shallow depth of field, calm palette of white linen, pale oak, gold and muted sage. Fine detail, natural color, no text, no logos.
```

#### card_box.jpg (640×800, JPEG)
Bottom photo of the left card.

```text
Editorial still-life photograph: a rigid gift box in matte white cotton paper, lid lifted and leaning against it, the lid stamped with a small embossed gold-foil pear emblem (a simple pear outline, no letters), resting on pale grey limestone in front of a soft sky-blue backdrop, with a single gilded pear sitting in the open box on white tissue. Soft sunlight from the upper right with a crisp natural shadow; palette white, cool grey stone, soft gold and pale sky blue (#CFE3EF). Macro detail of paper fibers and foil. No text, no letters, no logos.
```

#### card_grove.jpg (960×640, JPEG)
Photo of the "Harvested at the right light" card.

```text
Photograph of a weathered wooden harvest crate filled with gold-leaf gilded pears, resting on dry grass in a sunlit olive grove in late morning, olive trees softly out of focus behind, bright blue sky glimpsed between silver-green leaves. The gilded pears are mirror-bright, reflecting sky and trees, with fine gold-leaf crinkles. Natural, editorial, shallow depth of field, crisp detail on the pears. No text, no logos, no people.
```

#### card_plinth.jpg (960×640, JPEG)
Photo of the "Light reveals true finish" card.

```text
Studio photograph of a single 24-karat gold-leaf gilded pear with a short stem and one green leaf, standing on a small block of pale grey limestone in front of a seamless soft sky-blue backdrop (#A9CFE6 fading to #E3F0F7). Bright sun from the upper right casts a crisp, natural shadow to the lower left and a warm gold glint on the stone. The gold leaf shows fine crinkles and reflects the blue backdrop and a white window highlight. Minimal, luxurious, sharp, natural color. No text, no logos.
```

#### gold_normal.jpg and gold_rough.jpg (2048×1024, JPEG)
Not generated images: drawn in code with numpy, tileable in u (the pear's angle). They keep the pear a smooth mirror and add only a fine gold-leaf layer:
- leaf sheets: a near-regular 8 × 4 grid of square sheets (jittered Voronoi with slightly wobbled edges); each seam is a soft ~4 px raised overlap line and each sheet is tilted by 0.004–0.012;
- crinkles: thin creases from two octaves of ridged band-limited noise;
- micro facets: a 240 × 120 Voronoi with tiny random tilts.

The normals are tangent space (OpenGL, +Y up) with x/y components under 0.23. Roughness is about 0.085, with ±0.012 per sheet, +0.05 on seams and +0.03 in creases, clamped to 0.04–0.3.
