## 03 · Lune Atelier
> A patisserie hero where three plated tartlets orbit a carved marble ring hanging from the top of the page, the front plate swelling as the pastel ground shifts colour every 2.6 seconds; click a plate, a dot or "Next tartlet" to bring a tartlet to the front.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework, plain HTML/CSS/JavaScript, no canvas or WebGL) for Lune Atelier, a Parisian tartlet patisserie. It loads Google Fonts (Syne 700/800, DM Sans 400/500/600/700) and three transparent PNG plate cut-outs from assets/: tart_raspberry.png (782x774), tart_yuzu.png (791x804), tart_chocolate.png (763x759). The hero autoplays a 7.8s loop that turns a marble ring and brings each tartlet to the front in turn.

LOOK
- Tokens: ink #271E2E (deep aubergine), muted #5C5266, cream #FAF7F4 (body background). Body text DM Sans.
- Hero: 100vh, min-height 760px, overflow hidden, user-select none. Its background colour is set every frame (see MOTION); a ::before layer adds radial-gradient(circle at 50% 42%, rgba(255,255,255,.28) 0%, rgba(255,255,255,0) 56%, rgba(30,18,36,.14) 100%), a soft light under the ring and darker corners.
- Slots (title on two lines, note, background): "Raspberry / Pistachio", "Bronte pistachio frangipane, ruby berries, and crisp pâte sucrée", #CE9DB7 (dusty rose); "Torched Yuzu / Meringue", "Kochi yuzu curd crowned with caramelized meringue peaks", #E6CA8E (butter yellow); "Valrhona / Hazelnut", "70% Guanaja mirror ganache, Piedmont hazelnuts, and 24k gold leaf", #C6AA96 (cocoa taupe).
- Top bar (top 28px, sides 48px, space-between): links "Tartlets", "Tasting Box" (600 14px ink, gap 28px) and a "Tasting Box (3)" button (padding 10px 20px, radius 8px, 1.5px rgba(39,30,46,.52) border, rgba(255,255,255,.28) fill, backdrop blur 8px, 600 14px).
- Marble ring: a 730px circle centred horizontally with its centre 36px below the top of the hero, so only its lower arc shows, hanging from the top edge (z8). It is a div with border: 56px solid #F6F3EE (a matte off-white marble band) and box-shadow 0 28px 56px rgba(32,18,46,.28), inset 0 8px 18px rgba(32,18,46,.14), inset 0 -4px 12px rgba(255,255,255,.92): a drop shadow on the coloured ground, a carved shadow along the inner top and a light catch along the inner bottom.
- Veins: a second 730px circle on top (z9) filled with conic-gradient(from 12deg, rgba(160,156,148,0) 0deg, rgba(140,134,126,.28) 28deg, rgba(255,255,255,0) 58deg, rgba(128,124,118,.30) 118deg, rgba(255,255,255,0) 160deg, rgba(142,138,132,.24) 225deg, rgba(255,255,255,0) 278deg, rgba(150,144,138,.26) 325deg, rgba(160,156,148,0) 360deg) and masked to the 56px band with mask: radial-gradient(farthest-side, transparent calc(100% - 56px), #000 calc(100% - 55px)). Rotating it makes soft grey veins travel round the band.
- Plates: three img elements inside a zero-size orbit origin placed at the ring centre (z16), each with filter brightness(1.03) contrast(1.06) drop-shadow(0 28px 34px rgba(32,18,46,.34)) and a pointer cursor. The front plate is 448px wide at the bottom of the ring; the other two are 258px wide on the ring's sides near the top edge.
- Copy block (left 10%, top 46%, 225px wide, z30): the slot title (Syne 800 26px, letter-spacing -0.02em, line-height 1.12), the note (14px/1.5, rgba(39,30,46,.82)), and the button "Next tartlet →" (ink fill, #FAF7F4 text, padding 12px 22px, radius 8px, 600 13.5px).
- Slot dots (right 10%, vertically centred, a column with gap 12px): three 11px circles with a 1.5px ink border; the active one fills ink and scales 1.25 (0.25s transition).
- Wordmark: "LUNE ATELIER" centred 64px above the bottom (z20, above the plate layer), Syne 800 92px, letter-spacing .02em, line-height .92, ink, transform translateX(-50%) scaleX(1.02).
- Below the hero (max-width 1240px, padding 112px 48px; h2 in Syne 800 52px, -0.03em, line-height 1.04; leads 17px/1.6 muted, max 520px):
  "Baked in small copper rings every morning" / "Crisp Normandy-butter shortcrust shells filled to order with whipped fruit cremeux, torched meringue, and single-origin chocolate ganache." Three white cards (radius 16px, padding 30px, 1px rgba(39,30,46,.08) border) with a 270px frame tinted #F2DCE7, #F7ECD2 or #E8DED5 holding the plate 225px wide, a Syne 700 22px title, text, price and an ink "Add to box" button: "Raspberry Pistachio" ($11) "Silky emerald Bronte pistachio cream crowned with fresh ruby raspberries, roasted nibs, and rose petal."; "Torched Yuzu Meringue" ($10) "Bright Kochi yuzu curd beneath geometric caramelized meringue peaks and grated green citrus zest."; "Dark Valrhona Hazelnut" ($12) "70% Guanaja mirror ganache over dark cocoa pastry finished with caramelized Piedmont hazelnuts and 24k gold leaf."
  Band #EFE7E1, two columns (1.1fr/1fr, gap 60px): "Reserve the Paris Trio Box", "All three seasonal tartlets nestled in a linen-bound magnetic box ready for same-day boutique pickup on Rue des Martyrs or SoHo." and "Open Wednesday through Sunday, 9:00 AM until sold out. Shells are glazed with thin cocoa butter so every bite stays shatteringly crisp."; beside it an ink card (radius 18px, padding 40px) with "Seasonal Trio — $30" (Syne 800 32px), "Includes Raspberry Pistachio, Torched Yuzu Meringue, and Dark Valrhona Hazelnut.", three slots (rgba(255,255,255,.08), radius 12px, a 72px plate over "Raspberry", "Yuzu", "Valrhona") and a full-width #E9C692 button "Reserve box for pickup" (ink text, 700 15px).
  Footer #1B1420: "LUNE ATELIER" (Syne 22px, white) and "© 2026 Lune Patisserie · Paris & New York".

ASSETS
Three overhead plate cut-outs from one template: a matte ivory porcelain plate with a thin brushed gold rim, shot straight down, each holding one tartlet (raspberry pistachio with a rose petal, torched yuzu meringue, dark chocolate hazelnut with gold leaf). The plate is part of the image, so every silhouette is a clean circle. See the asset prompts.

HOW IT RENDERS
- One renderAt(t) per frame sets the hero background colour, the vein layer's rotation and each plate's width, z-index and transform; nothing else changes.
- Orbit: RADIUS 338px around the ring centre. For plate i, rel = ((i - idx - tr) mod 3), shifted into (-1.5, 1.5] by subtracting 3 when above 1.5. angle = 90° - 74°·rel (screen y points down, so 90° is straight below the centre); x = cos(angle)·338, y = sin(angle)·338. heroFactor = clamp(1 - |rel|); width = lerp(258, 448, heroFactor^1.3); y += heroFactor·18; rotation = -24°·rel + sin(0.9t + i)·3°; z-index = round(12 + 20·heroFactor). Each plate is translate(-50%, -50%) then translate3d(x, y). At rel 0 the plate sits at (0, 356); at rel ±1 at (±325, 93). The plate leaving the left slot keeps climbing to rel -1.5, above the top edge, and re-enters at +1.5 on the right, so the wrap happens almost entirely out of frame.
- Veins rotate by (idx + tr)·120°, a third of a turn per step, in step with the plates.

INTERACTION
- "Next tartlet →" adds 2.6s to the clock offset: the page cuts to the same moment one slot later.
- The slot dots and a click on any plate re-phase the clock to i·2.6s, so that tartlet is at the front at once and the loop runs on from there.
- "Add to box" adds one to "Tasting Box (N)" and reads "Added" for 1.2s. "Reserve box for pickup" changes to "Trio Box reserved for today".
- No pointer-follow or scroll effects; anchors scroll smoothly. Under 960px the wordmark drops to 56px, the copy block moves to left 24px, bottom 160px, and the grids go to one column.

MOTION
- STEP 2.6s per slot, TRANS 0.85s at the end of each step, loop 7.8s. tr = easeInOutCubic(clamp((local - 1.75)/0.85)), with easeInOutCubic(t) = t < .5 ? 4t³ : 1 - (-2t + 2)³/2. The background is an RGB lerp between the current and next slot colour by tr. Title, note and active dot switch at tr > 0.5.
- Each turn moves all three plates one slot clockwise on screen: the right plate swings down into the front slot, growing from 258 to 448px and lowering 18px, while the front plate shrinks as it swings up the left side, its tilt turning 24° per slot.
- Idle: each plate rocks ±3° on its own sine phase; requestAnimationFrame runs renderAt((now - t0)/1000 + offset) forever.

RECORDING MODE
?capture=1 skips the loop and renders t = 0.2 once. window.__ready() returns true when every img is complete with a natural width (also wait for document.fonts.ready); window.__seek(t) renders t seconds. There is no cursor script: seek t = f/60 for f = 0..468 to record one full 7.8s turn of three slots that ends where it began.

QUALITY BAR
- 60 fps at device-pixel-ratio 2: per frame only transforms, widths, z-index, the hero background colour and one rotation change.
- Plates are clean circles with no white halo; the gold rim and the tart detail stay sharp at 448px.
- The ring reads as a carved matte marble band with a real drop shadow, not a flat white stroke; the veins stay faint.
- The pastel grounds stay soft with slightly darker edges; "LUNE ATELIER" is the only large text.
- No badges, pills or labels beyond the copy above.
```

### Asset prompts

#### tart_raspberry.png, tart_yuzu.png, tart_chocolate.png (782×774, 791×804, 763×759, PNG with alpha)
One plated tartlet per slot, used on the orbit, on the cards and in the Trio Box slots. Generated on white with any image model, then the background removed and the image trimmed to the plate's circle.

```text
Straight-down 90-degree flat-lay overhead studio photograph of a single minimalist matte ivory porcelain plate with a thin brushed gold rim holding [DESSERT_OR_DISH], centered on a PURE SOLID FLAT WHITE (#FFFFFF) background with ZERO ground shadow. Razor-sharp patisserie photography, clean circular silhouette, zero forks, zero text.

Variants:
- tart_raspberry.png: DESSERT_OR_DISH = one small round raspberry pistachio tartlet in a golden shortcrust shell, filled with bright green pistachio cream, ringed with fresh raspberries and chopped pistachios, a single pink rose petal in the centre
- tart_yuzu.png: DESSERT_OR_DISH = one small round torched yuzu meringue tartlet in a golden shortcrust shell, bright yellow yuzu curd under piped meringue swirls torched golden-brown at the tips, fine grated zest and a tiny mint leaf
- tart_chocolate.png: DESSERT_OR_DISH = one small round dark chocolate hazelnut tartlet in a dark cocoa shortcrust shell, glossy black mirror ganache, a scatter of caramelised whole and halved hazelnuts to one side, flaky salt and flecks of gold leaf
```
