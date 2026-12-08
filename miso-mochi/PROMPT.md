## 08 · Miso & Mochi
> A daifuku shop whose hero is four full-height shoji panels in strawberry, matcha, yuzu and black sesame. Every 2.15 s the next panel springs open to 62.5% of the width, its plate swings level and grows, its title rises out of a mask and a ring of flavour-tinted dust bursts around it. Click any panel to open it, and fill a four-piece gift box below.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework, plain HTML/CSS/JavaScript with one 2D canvas and no WebGL) for Miso & Mochi, a Tokyo and New York daifuku confectioner. It loads Google Fonts Inter 400/500/600/700 and Noto Serif JP 400, and four transparent plate cutouts from assets/: mochi_strawberry.png, mochi_matcha.png, mochi_yuzu.png and mochi_sesame.png.

LOOK
- Page: background #FAF7F4, text #24191D, Inter everywhere except the kanji.
- Hero (section.stage): 100vh, min-height 760px, display flex, overflow hidden, user-select none. It holds four full-height panels side by side, each a flex column justified to the bottom, overflow hidden, cursor pointer. Each panel carries a paper sheen in a ::before layer: linear-gradient(135deg, rgba(255,255,255,.34) 0%, rgba(255,255,255,.04) 46%, rgba(0,0,0,.09) 100%).
- The four panels (background / text colour / kanji / vertical label / title / description / button fill and text / button label):
  1. #F2CCD4 / #471422 / 苺 / "Strawberry" / "Ichigo Daifuku" / "Whole Amaou strawberry folded into hand-pounded silk mochi" / #471422 on #F8E9EC / "Add to box — $7"
  2. #BED8B4 / #224429 / 茶 / "Matcha" / "Kyoto Matcha" / "Stone-milled Uji green tea mochi with molten white-chocolate center" / #1D3D24 on #E7F2E3 / "Add to box — $7"
  3. #F8E195 / #543B0B / 柚 / "Yuzu" / "Sunlit Yuzu" / "Bright Kochi mountain yuzu curd folded into soft rice dough" / #543B0B on #FDF4D5 / "Add to box — $7"
  4. #23242B / #F4EFE8 / 胡 / "Black Sesame" / "Black Sesame" / "Toasted kurogoma praline inside charcoal mochi with gold leaf" / #F4EFE8 on #1D1E24 / "Add to box — $8"
- Header: absolute, 86px tall, padding 0 46px, space-between, pointer-events none except on its two links. Left: "Miso & Mochi" (700, 32px, −0.025em, #24191D). Right: a pill link to #builder reading "Box of 4 — $29" (500 16px, #F4EFE8 on rgba(24,24,29,.52), padding 10px 18px, radius 8px, backdrop-filter blur(8px)). The script rewrites it from the box contents.
- Inside each panel:
  - Kanji: Noto Serif JP 400, 62px, centred horizontally at top 16%.
  - Vertical label: 26px, 400, −0.01em, at left 46px, bottom 44px, rotated −90° around its bottom-left corner so it reads bottom to top.
  - Plate: the cutout at left 50%, top 45% (centred), filter brightness(1.03) contrast(1.06) drop-shadow(24px 28px 30px rgba(32,12,18,.30)).
  - Copy block (padding 0 46px 46px, max-width 680px): the title inside an overflow-hidden mask (14px below it), 62px 600, line-height 1.04, −0.025em; the description at 19px 400, line-height 1.45, max-width 540px, opacity .88, 26px below; then the button (padding 15px 30px, radius 8px, 500 17px).
- A dust canvas (1440×900 backing, absolute inset 0, above the plates and below the copy) and an always-on 24×24 SVG arrow cursor (path M4 2 L4 20 L9 15.5 L13.2 22 L15.6 20.6 L11.4 14.2 L18.5 14.2 Z, fill #18181D, 1.6px white stroke, drop-shadow(0 5px 10px rgba(0,0,0,.32))) sit on top of the hero.
- Builder (#builder; max-width 1220px, padding 112px 48px): h2 "Build Your Gift Box of Four" (48px, 600, −0.03em) and the lead "Steamed sweet Hakucho rice pounded warm at 6:00 AM daily, dusted in fine katakuriko starch, and boxed in paulownia wood." (17px, #61555A, max-width 520px, line-height 1.6). Under them, a grid of 1.4fr and 1fr with a 48px gap.
  - Left: a 2×2 grid of white cards (22px gap, radius 14px, padding 24px, 1px rgba(36,25,29,.08) border). Each card has a 190px tinted well (radius 10px) holding the plate at 160px wide with drop-shadow(0 14px 18px rgba(32,12,18,.22)), a 20px 600 title, a 14px #61555A line (line-height 1.5), the price, and an "Add piece" button (padding 10px 18px, radius 8px, #24191D fill, #FAF7F4 text, 500 14px). The cards: Ichigo Daifuku, well #F7DFE4, "Sweet Fukuoka strawberry wrapped in white Hokkaido shiro-an paste.", $7; Kyoto Matcha, #DCEAD6, "First-harvest Uji matcha shell filled with glossy white chocolate ganache.", $7; Sunlit Yuzu, #FAF0C8, "Fragrant Kochi yuzu citrus curd folded into cloud-soft rice dough.", $7; Black Sesame, #D8D8DE, "Roasted black sesame praline, bamboo charcoal dough, and 24k gold flake.", $8.
  - Right: a sticky panel (top 32px, #23242B, text #F4EFE8, radius 16px, padding 36px) with h3 "Your Paulownia Box" (28px 600) and the line "Pick any 4 handcrafted pieces for same-day Tokyo or NYC tea room pickup." (14.5px, rgba(244,239,232,.72)). Below that, a 2×2 grid of slots (14px gap, rgba(255,255,255,.07), radius 12px, padding 16px, min-height 118px, centred), each showing the plate at 68px wide over its name (13px, rgba(244,239,232,.85)). Last comes a full-width button "Reserve Box — $29" (padding 15px, radius 8px, #F4EFE8 fill, #1E1F25 text, 600 15px).
- Craft band (background #EFE9E2): h2 "The Morning Mochitsuki" (44px below it), then 3 columns with a 36px gap, each a 22px 600 heading over 15px #5C5256 text (line-height 1.6): "Single-origin Hakucho rice" / "Soaked overnight in cold spring water and steamed in cedar baskets for translucent elastic chew."; "Zero stabilizers" / "Best enjoyed within twelve hours while the rice dough stays pillow-soft and lightly perfumed."; "Nakameguro & SoHo" / "Counter tea pairing daily from 10 AM alongside stone-milled Uji matcha and roasted hojicha."
- Footer (#1B1C22, rgba(244,239,232,.65), padding 48px, 14px): "Miso & Mochi" (#F4EFE8) on the left, "© 2026 Miso & Mochi Confectionery · Tokyo & New York" on the right.
- Below 960px all grids become one column and sections pad 72px 24px.

ASSETS
- mochi_strawberry.png, mochi_matcha.png, mochi_yuzu.png, mochi_sesame.png: about 605 to 740 px square, transparent PNG. Each is one round plate seen from straight above, holding a whole daifuku and a halved one that shows the filling, cut out with an 8 px transparent margin and no baked shadow (the page adds the drop shadow). See the asset prompts below.

HOW IT RENDERS
- One function renderAt(t) writes every panel width, plate transform, copy opacity, the dust canvas and the cursor for time t in seconds. Live mode calls it each requestAnimationFrame with elapsed time plus an offset. Recording mode calls it from window.__seek.
- Panel weights: during a hand-over the current panel gets clamp(1 − tr, 0, 1.06) and the next gets clamp(tr, 0, 1.06). The four weights are divided by their sum, so they always total 1. Each panel's width is lerp(12.5, 62.5, open)%, where open is its normalised weight: closed panels are 12.5% (180px at 1440), the open one is 62.5% (900px), and the four always fill 100%.
- Per panel, from open: plate width lerp(164, 476, open) px; plate rotation (1 − open)·−38 + sin(1.4t + i)·4 degrees; plate translateY lerp(32, −32, open) + sin(1.7t + i)·5 px. A closed panel shows a small plate turned −38° and set low. The open panel shows it large, level and lifted, and every plate keeps a slow bob and sway.
- Copy: infOp = ease(clamp((open − 0.38)/0.52)) sets the copy block's opacity, and the title moves up from translateY((1 − infOp)·76px) inside its mask. Column labels: colVis = clamp((0.46 − open)/0.46). The vertical label's opacity is colVis; the kanji's opacity is colVis·0.48, and it rises to translateY(−20px) as it fades out.
- Dust: 130 grains, built once without randomness. a = (i·2.39996) mod 2π (golden angle), rad = 165 + ((i·79) mod 155), dot radius 0.9 + (i mod 4)·0.7, alpha 0.28 + (i mod 5)·0.11, speed 0.6 + (i mod 4)·0.35. Each frame, clear the canvas and centre the ring on the active panel: its x is the panel centre (cumulative width % × 14.4, a 1440px-wide reference), y = 374. The ring moves to the opening panel once trRaw passes 0.45. puff = ease(clamp(lt/0.95)). Each grain sits at radius lerp(0.72·rad, 1.08·rad, puff) + sin(speed·t + a)·6, angle a + 0.08t, with y squashed by 0.92, filled rgba(colour, alpha·(0.65 + 0.35·puff)). Colours: strawberry 255,255,255; matcha 120,195,110; yuzu 255,240,175; sesame 248,214,118. At the start of each step the ring snaps back to 72% of its radius and bursts out to 108% over 0.95 s, then keeps turning slowly.

INTERACTION
- Clicking a panel moves the clock offset to the start of that panel's step, so it is open at once, and the loop carries on from there.
- Every "Add to box" and "Add piece" button stops propagation (so it never triggers the panel click) and pushes its flavour into a first-in-first-out box of four, starting from [strawberry, matcha, yuzu, sesame]. The oldest piece drops out, then the slots, the header pill "Box of 4 — $N" and "Reserve Box — $N" re-render with the new total. "Reserve Box" changes its label to "Box reserved for today".
- The header pill scrolls smoothly to #builder. There is no hover state; the hero autoplays forever.

MOTION
- An 8.6 s loop: STEP = 2.15 s per panel, TRANS = 0.74 s. cyc = t mod 8.6, idx = floor(cyc/2.15), next = (idx + 1) mod 4, lt = cyc − idx·2.15, trRaw = clamp((lt − 1.41)/0.74), tr = springOut(trRaw).
- springOut(x) = 1 − exp(−6.2x)·cos(1.9πx), returning exactly 0 and 1 at the ends. It is an underdamped spring: it starts steep (about 30% after 5% of the window), first reaches 1 at x ≈ 0.26 (about 0.19 s), peaks near 1.06 at x ≈ 0.39 and settles. Because the weights are clamped and renormalised, the widths take the snap but never pass the open size, so each hand-over reads as a quick spring-loaded slide that lands in about 0.2 s.
- ease is inOutCubic (4x³ below 0.5, else 1 − (−2x + 2)³/2), with its input clamped to 0–1.
- Cursor: x = lerp(targets[idx], targets[next], ease(clamp((lt − 1.27)/0.80))) with targets [430, 680, 940, 1160] px; y = 485 + sin(1.6t)·26. It drifts toward the next panel just as that panel springs open, bobbing gently.

RECORDING MODE
- ?capture=1 stops the animation loop and renders t = 0.4 once. window.__seek(t) calls renderAt(t), a pure function of t. window.__ready() returns true when every <img> is complete with naturalWidth > 0. Record t = 0 to 8.6 s at 60 fps at 1440×900 (one full loop of all four flavours).

QUALITY BAR
- 60 fps on a laptop at devicePixelRatio 2. Per frame only the four panel widths, transforms, opacity and one canvas change.
- The plates must look like real overhead food photographs on real tableware (walnut, maple, stoneware, slate), with clean cut edges and the drop shadow falling down and to the right.
- The panels must always fill the hero exactly, with no gaps or seams during a hand-over. The title must rise out of its mask, never fade in place.
- Dust stays fine and sparse, a ring of specks, not a glow. No extra badges or labels; only the copy listed above.
```

### Asset prompts

#### mochi_strawberry.png, mochi_matcha.png, mochi_yuzu.png, mochi_sesame.png (about 605 to 740 px square, transparent PNG, 4 plates)
The plate that grows and turns square-on when its panel opens; the same cutouts fill the builder cards and box slots. Generate each on pure white, cut it out with a local background-removal tool (use hole-fill on the pale stoneware plate), and crop it to the plate with an 8 px transparent margin. Any image model, 1:1. Generate the strawberry plate first and attach it as a style reference for the other three, so the camera height, light and plate size match.

```text
Straight-down 90-degree flat-lay overhead studio photograph of a single round {PLATE}, centred and filling about 92% of the frame, on a PURE SOLID FLAT WHITE (#FFFFFF) background with ZERO ground shadow. On the plate, side by side with even space around them: on the left one whole daifuku ({WHOLE}), and on the right one daifuku cut cleanly in half, the two halves set cut-side up one above the other to show the filling ({CUT}). Soft, even top light with a gentle highlight on the plate rim and the mochi skin, natural dusting of starch, fine real texture on the rice dough. Razor-sharp patisserie photography, crisp circular silhouette, zero chopsticks, zero cloth, zero garnish outside the plate, zero text.

THE FOUR PLATES:
mochi_strawberry.png: PLATE = dark oiled walnut tray with a low raised rim (#4A2E21, warm wood grain). WHOLE = a soft snow-white mochi ball dusted with fine starch. CUT = two halves of ichigo daifuku showing a bright red whole strawberry cross-section (pale core, red edge) wrapped in white bean paste inside a thin white mochi skin with a faint pink blush.
mochi_matcha.png: PLATE = pale maple or hinoki wood plate with a raised rim (#F4D4AE to #DEAB72). WHOLE = a mochi ball coated in vivid fine matcha powder (#819325). CUT = two halves showing a thick green mochi shell, a darker green tea layer and a glossy pale white-chocolate centre.
mochi_yuzu.png: PLATE = matte sand-beige stoneware plate (#E1C4A2, slightly darker #CBAB82 rim). WHOLE = a pale golden mochi ball dusted with starch and topped with one thin curl of yuzu zest. CUT = two halves filled with glossy bright yellow-orange yuzu curd (#FBD35B to #CC880D) inside a thin pale skin.
mochi_sesame.png: PLATE = matte slate-grey ceramic plate (#6C7176, darker #44494C rim). WHOLE = a charcoal-black mochi ball with a fine powdery surface and a single small fleck of gold leaf on top. CUT = two halves showing glossy jet-black sesame praline inside charcoal dough.
```
