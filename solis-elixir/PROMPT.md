## 01 · Solis Elixir
> A cold-pressed juice hero that wipes between three flavours on a hard-edged colour curtain, sliding a giant word, the frosted bottle and its floating fruit across in layers with blurred foreground bokeh; the nav and arrows jump to a flavour and "Add 6-pack" fills a slide-in bag.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework, plain HTML/CSS/JavaScript, no canvas or WebGL: every frame is DOM transforms, opacity and one clip-path) for Solis, a cold-pressed botanical elixir brand. It loads Google Fonts (Syne 700/800, DM Sans 400/500/600/700) and seven transparent PNG cut-outs from assets/: bottle_orange.png (352x1030), bottle_yuzu.png (394x1001), bottle_hibiscus.png (304x918), fruit_orange.png (430x429), fruit_yuzu.png (399x441), fruit_hibiscus.png (441x446), fruit_blackberry.png (428x333). The hero is a three-flavour colour-curtain slider that autoplays on a 7.8s loop.

LOOK
- Tokens: ink #1C1917, muted #5C554F, cream #FAF7F2 (body background), sand #EFE9DF. Body text DM Sans, antialiased.
- Hero: 100vh, min-height 760px, overflow hidden, white text, user-select none. Layers bottom to top: current colour (z1), next colour (z2, clipped), halo (z3), giant word (z6), bottle (z16), sharp midground fruit (z20), blurred foreground fruit (z30), header and footer (z40).
- Halo: radial-gradient(circle at 50% 48%, rgba(255,255,255,.42) 0%, rgba(255,255,255,.08) 46%, rgba(16,10,8,.08) 100%) over the flat colour, so the centre glows and the corners sink a little.
- Flavours (word, background, word size, flavour line, price): ORANGE, #FF7D59, 218px, "Sicilian blood orange, fresh ginger root, 250 ml", $38; YUZU, #95CE4E, 274px, "Kochi mountain yuzu, shade-grown Uji matcha, 250 ml", $40; HIBISCUS, #B964E2, 184px, "Oaxaca flor de jamaica, wild Oregon blackberries, 250 ml", $38.
- Giant word: Syne 800, white, letter-spacing -0.04em, line-height .88, nowrap, centred in the hero and behind the bottle, which covers its middle letters.
- Header (84px tall, padding 0 56px, space-between): "SOLIS" in Syne 800 28px, letter-spacing -0.03em; centre nav "Blood Orange", "Yuzu Matcha", "Wild Hibiscus" in DM Sans 600 15px, gap 40px, rgba(255,255,255,.78), the active one white with a 2px white underline that scales in from scaleX(0) over 0.35s; right group (gap 22px, 600 14px) with links "Collection", "Cold-Press" and a "Bag (1)" button (rgba(255,255,255,.18) fill, 1px rgba(255,255,255,.45) border, padding 9px 18px, radius 8px, backdrop blur 8px).
- Bottle: centred, 600px tall, filter brightness(1.03) contrast(1.06) saturate(1.12) drop-shadow(0 32px 44px rgba(32,12,16,.28)). Under it a static floor shadow: a 270x32 ellipse, radial rgba(35,12,16,.34) to transparent at 74%, blur 4px, 298px below centre.
- Fruit: each piece is a div centred on the hero centre plus an offset, holding the image at the listed width. Sharp pieces use filter brightness(1.04) contrast(1.08) saturate(1.16) drop-shadow(0 22px 24px rgba(35,12,16,.22)) and carry a floating cast shadow: an ellipse 60% of the piece wide, 13px tall, radial rgba(35,12,16,.24) to 0 at 72%, 14px below the piece, moving and turning with it. Two oversized pieces per flavour are macro bokeh: blur(11px) brightness(1.05) saturate(1.18), no cast shadow.
- Fruit layout (image x, y, width, base rotation, phase), px from the hero centre:
  ORANGE: orange -305,-205,136,-16,0.3; orange -380,74,122,24,1.4; hibiscus 290,-172,128,18,2.2; orange 308,148,118,-12,3.1; orange 538,14,138,26,4.0; bokeh orange -585,275,300,-24,0.8; bokeh orange 605,-275,285,34,2.9.
  YUZU: yuzu -295,-210,140,-18,0.2; yuzu -372,64,128,20,1.6; yuzu 288,-168,132,26,2.4; yuzu 302,144,124,-14,3.5; yuzu 525,12,142,30,4.6; bokeh yuzu -585,275,305,-22,1.0; bokeh yuzu 600,-275,285,38,3.3.
  HIBISCUS: hibiscus -300,-210,144,-14,0.4; blackberry -368,66,136,-18,1.5; blackberry 282,-175,134,18,2.3; hibiscus 304,144,132,16,3.2; blackberry 528,8,142,-20,4.3; bokeh hibiscus -585,275,305,-26,1.1; bokeh blackberry 600,-275,290,32,3.1.
- Hero footer (bottom 38px, sides 56px, space-between): 48px square arrow buttons "←" and "→" (radius 10px, 1.5px rgba(255,255,255,.46) border, rgba(255,255,255,.12) fill, blur 6px, 22px glyph; hover fill .24 and 1px lift); between them the flavour line (DM Sans 500 15px, rgba(255,255,255,.92)) and the button "Add 6-pack — $38" (ink fill, white text, padding 14px 28px, radius 8px, 600 15px; hover lift 2px), gap 18px.
- Below the hero (max-width 1240px, padding 112px 48px): a heading row with h2 "Three raw botanical presses bottled at dawn" (Syne 800 52px, -0.03em, line-height 1.02, max 560px) and the lead "Hydraulic cold-pressed within four hours of harvest in chilled frosted glass. Never pasteurized, never diluted from concentrate." (17px/1.6 muted, max 420px). A 3-column grid (gap 28px) of white cards (radius 16px, padding 32px, 1px rgba(28,25,23,.08) border; hover lift 6px and shadow 0 24px 48px rgba(28,25,23,.08)), each with a 310px stage tinted #FFD9CC, #D9F0B8 or #E6C7F5 holding the bottle 265px tall (on hover it rises 6px and scales 1.03), a Syne 700 24px title, notes, price and an ink "Add to bag" button: "Blood Orange & Ginger", "Tarocco blood oranges from Mount Etna pressed with Peruvian ginger root and a bright whisper of Meyer lemon oil.", "$38 / 6-pack"; "Yuzu & Matcha", "Aromatic Kochi mountain yuzu juice whisked cold with shade-grown Uji matcha and crisp garden spearmint.", "$40 / 6-pack"; "Wild Hibiscus", "Sun-dried Oaxaca flor de jamaica steeped overnight with crushed Oregon marionberries and raw wildflower nectar.", "$38 / 6-pack".
- Method band (#EFE9DF, two columns 1.1fr/1fr, gap 64px): h2 "Pressed at 38°F for raw orchard clarity" over three items with 1px top rules and Syne 700 24px titles: "Whole-fruit hydraulic extraction" / "Slow 12-ton hydraulic pressing extracts dense citrus oils and polyphenols without friction heat or oxidation."; "Frosted UV-shielded glass" / "Heavyweight sandblasted flint glass preserves fragile chlorophyll and anthocyanins while staying condensation-crisp."; "Chilled overnight dispatch" / "Every order leaves our Santa Barbara press room in insulated recyclable fiber crates packed on cold gel." Beside it an ink card (radius 20px, padding 48px, min-height 460px): "1.4 lb" in Syne 800 86px #FF9472, "Whole organic citrus, berries, and botanical roots pressed into every single 250 ml frosted bottle.", and two stats "0 g" / "Added cane sugar" and "4 hrs" / "Orchard to bottle".
- Footer #141210: "SOLIS" (Syne 800 40px), "Small-batch botanical elixirs cold-pressed daily in Santa Barbara, California.", links "Flavors", "Shop 6-Packs", "Cold-Press"; a bottom row "© 2026 Solis Press House" and "Santa Barbara · Los Angeles · San Francisco".

ASSETS
- Three bottles from one template: tall frosted heavy glass, matte cap, glowing liquid with condensation, cream paper label (terracotta cap and red liquid for orange, sage cap and lime liquid for yuzu, plum cap and violet liquid for hibiscus).
- Four fruit cut-outs in the same light: a halved blood orange, a halved yuzu with a leaf, a red hibiscus flower, a blackberry cluster. All are shot on white with no shadow and cut out to alpha. See the asset prompts.

HOW IT RENDERS
- Build the DOM once: for each flavour a word div, a bottle img and seven fruit units. All of them stay in the DOM; one function renderAt(t) positions everything each frame with translate3d/rotate/scale and opacity (will-change: transform, opacity).
- Colour curtain: two full-bleed divs. The lower takes the current flavour colour, the upper the next colour clipped with clip-path: inset(0 0 0 X%) where X = (1 - tr)*100, so the new colour sweeps in from the right edge as a hard vertical line.
- Depth comes from three planes: the word behind the bottle, sharp fruit in front of it with their own shadows, and blurred oversized fruit in the corners that travel 1.35x further.

INTERACTION
- The nav buttons and arrows re-phase the clock: offset = i*2.6 + 0.1 - elapsed, so flavour i shows at once (a cut) and the loop runs on from there. "←" goes to (current + 2) % 3, "→" to (current + 1) % 3.
- "Add 6-pack — $NN" adds the current flavour and opens the bag; a card's "Add to bag" adds that flavour and opens it. The bag starts with one Blood Orange & Ginger ("Bag (1)", total $38).
- Bag drawer: fixed right panel 410px wide (max 92vw), cream, padding 32px, sliding from translateX(100%) in 0.32s cubic-bezier(.22,1,.36,1), shadow -20px 0 60px rgba(0,0,0,.18), over a rgba(20,16,14,.48) backdrop that fades in 0.25s. Title "Your Bag" (Syne 800 24px) and a "×" close; rows on white (radius 10px, padding 14px 16px) with a 56px bottle, the flavour name, "6-Pack · $38" (that flavour's price) in 13px muted and 26px "−" / "+" steppers (reaching 0 removes the row); a "Total" line (19px 700) and a full-width ink button "Checkout chilled delivery" that changes to "Order confirmed — ships cold tomorrow". "Bag (N)" opens the drawer; the backdrop or "×" closes it.
- No pointer-follow or scroll-linked motion; anchor links scroll smoothly. Under 960px: header padding 24px, flavour nav hidden, words 120px, bottle 420px, grids one column.

MOTION
- Timeline: STEP 2.6s per flavour, the last 0.68s of each step is the swap; cycle 7.8s (ORANGE, YUZU, HIBISCUS, back to ORANGE). tr = easeInOutCubic(clamp((local - 1.92)/0.68)) with easeInOutCubic(t) = t < .5 ? 4t³ : 1 - (-2t + 2)³/2. The active nav item, flavour line and button price switch at tr > 0.48.
- Words: outgoing x 0 to -1480px, opacity 1 - 1.15tr; incoming x 1480 to 0, opacity 1.15tr (clamped). Parked words wait at x 1550, opacity 0.
- Bottles: bob = sin(2.2t)*8px; during the swap both bottles hop on the arc y = bob - sin(π·tr)*32. Outgoing: x 0 to -560, rotation from the idle sway sin(1.4t)*1.5° to -14°, scale 1 to 0.86, opacity 1 - 1.35tr. Incoming: x 560 to 0, rotation 14° back to the idle sway, scale 0.86 to 1, opacity (tr - 0.12)/0.88. Parked bottles sit at x 860, 12°, scale 0.88, opacity 0.
- Fruit sets: outgoing shift 0 to -720px, opacity 1 - 1.45tr; incoming 720 to 0, opacity (tr - 0.14)/0.86; bokeh pieces multiply the shift by 1.35. Every piece drifts on its own phase: x + sin(1.5t + ph)*10, y + cos(1.7t + ph)*11, rotation + sin(1.1t + ph)*8°.
- Idle: requestAnimationFrame calls renderAt((now - t0)/1000 + offset) forever; the hero never stops.

RECORDING MODE
?capture=1 skips the loop and renders t = 0.4 once. window.__ready() returns true when every img is complete with a natural width (also wait for document.fonts.ready); window.__seek(t) renders the hero at t seconds. There is no cursor script: seek t = f/60 for f = 0..468 to record one 7.8s loop whose last frame leads back into the first.

QUALITY BAR
- 60 fps at device-pixel-ratio 2: per frame only transform, opacity and the one clip-path change; nothing is redrawn.
- The bottles read as heavy frosted glass with clean alpha edges, no white halo, and labels legible at 600px tall.
- The fruit looks photographed under one soft overhead light; midground pieces carry their own soft shadow, the corner bokeh is soft enough to read as out of focus.
- The curtain edge is a crisp vertical line and the colours stay flat and saturated, with no gradient beyond the halo.
- No extra badges, pills or labels beyond the copy above.
```

### Asset prompts

#### bottle_orange.png, bottle_yuzu.png, bottle_hibiscus.png (352×1030, 394×1001, 304×918, PNG with alpha)
The hero bottle for each flavour, also used on the product cards and in the bag rows. Generated on white with any image model, then the background removed and the image trimmed to its alpha.

```text
Studio product photograph of a single tall, sculptural frosted heavy glass bottle of [PRODUCT], centered vertically on a PURE SOLID FLAT WHITE (#FFFFFF) background with ZERO ground shadow. Matte [CAP_COLOR] cap, glowing [LIQUID_COLOR] liquid with fine condensation droplets, crisp minimalist cream paper label reading "[BRAND] / [SUBTITLE] / [FLAVOR] / 250 ml". Razor-sharp edges, generous white margin on all four sides, zero props.

Variants (BRAND = SOLIS, SUBTITLE = COLD-PRESSED ELIXIR):
- bottle_orange.png: PRODUCT = blood orange and ginger cold-pressed juice, CAP_COLOR = terracotta, LIQUID_COLOR = deep blood-orange red, FLAVOR = Blood Orange & Ginger
- bottle_yuzu.png: PRODUCT = yuzu and matcha cold-pressed juice, CAP_COLOR = sage green, LIQUID_COLOR = bright lime green, FLAVOR = Yuzu & Matcha
- bottle_hibiscus.png: PRODUCT = wild hibiscus cold-pressed juice, CAP_COLOR = deep plum, LIQUID_COLOR = vivid violet-pink, FLAVOR = Wild Hibiscus
```

#### fruit_orange.png, fruit_yuzu.png, fruit_hibiscus.png, fruit_blackberry.png (430×429, 399×441, 441×446, 428×333, PNG with alpha)
The floating ingredients around the bottle: sharp midground pieces with their own shadows and the two blurred bokeh pieces per flavour. Generated on white with any image model, background removed, trimmed to the alpha.

```text
Studio product photograph of a single [SUBJECT], centered on a PURE SOLID FLAT WHITE (#FFFFFF) background with ZERO ground shadow. Soft even overhead studio light, natural saturated colour, fine surface detail (juice vesicles, pores, petal veins, drupelet highlights) in razor-sharp focus, clean crisp silhouette, generous white margin on all four sides, zero props, zero text.

Variants:
- fruit_orange.png: SUBJECT = half a blood orange cut straight across, the cut face turned to the camera, deep crimson-red segments around a pale pith star, a thin bright orange rind, a near-perfect circle
- fruit_yuzu.png: SUBJECT = half a yuzu cut across, pale lemon-yellow flesh with a few seeds and a thick bright yellow rind, a short stem with one fresh green leaf lying across the top, seen slightly from above
- fruit_hibiscus.png: SUBJECT = one fully open red hibiscus flower seen from the front, five broad veined petals with a dark red centre, a long stamen with yellow pollen tips
- fruit_blackberry.png: SUBJECT = a loose cluster of four glossy ripe blackberries with one thin green stem
```
