## 06 · Verve Botanics
> A sparkling-tonic hero that runs a three-act camera move on a 7.8-second loop: nine fluted bottles in a sunlit arc on a glowing ring, a macro push onto the lead bottle with two spec beats, then a diagonal shelf on deep crimson; the A/B/C rail and "Next View" jump between the acts.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework, plain HTML/CSS/JavaScript, no canvas or WebGL) for Verve, a sparkling botanical tonic brand. It loads Google Fonts (Barlow Condensed 800/900, DM Sans 400/500/600/700) and three transparent PNG bottle cut-outs from assets/: bottle_orange.png (320x1078), bottle_yuzu.png (326x1100), bottle_berry.png (301x1024). The hero is a 7.8s autoplaying three-act camera move driven by one function of time.

LOOK
- Tokens: ink #361912 (dark brown), muted #6E4A3E, cream #FDF6F0 (body background). Body text DM Sans.
- Hero: 100vh, min-height 760px, overflow hidden, user-select none, background linear-gradient(165deg, #FCD8BE 0%, #F4B994 58%, #EA9F7C 100%), a peach sunset. Layers: sun glow (z2) radial-gradient(circle at 50% 52%, rgba(255,248,238,.78) 0%, rgba(255,235,218,.18) 46%, rgba(210,115,75,0) 76%) that backlights the bottles; crimson shelf mood (z3) linear-gradient(155deg, #420F0A 0%, #862115 48%, #280805 100%) at opacity 0 until act C; floor ring (z8); bubbles (z12); bottles (z16, lead bottle z24); lineup title (z25); spec columns (z30); rail and shelf caption (z32); header (z40).
- Header (82px tall, padding 0 54px, space-between): left links "Botanicals", "12-Pack" (white 600 14px, gap 28px, 210px wide); centre wordmark "VERVE" (Barlow Condensed 900 38px, letter-spacing .08em, white, text-shadow 0 4px 16px rgba(110,36,16,.22)); right buttons "Next View" and "Case (1)" (gap 12px; padding 9px 18px, radius 8px, 1.5px rgba(255,255,255,.68) border, rgba(255,255,255,.16) fill, backdrop blur 8px, 600 13px white).
- Lineup title (left 54px, top 102px): "BLOOD ORANGE / ROSEMARY" on two lines in Barlow Condensed 900 74px, line-height .92, ink.
- Floor ring: a 245x54 ellipse centred at left 50%, top 77%, with a 2.5px rgba(255,255,255,.92) border and a 0 0 32px rgba(255,255,255,.65) glow: the glowing plinth under the lead bottle.
- Bottles: nine img elements centred at left 50%, top 52% (translate(-50%, -50%) then offsets), filter brightness(1.03) contrast(1.08) saturate(1.12) drop-shadow(0 30px 36px rgba(90,26,12,.32)). Slots -4..4 from left to right: berry, yuzu, berry, yuzu, the lead orange, yuzu, berry, yuzu, berry.
- Act rail (left 48px, vertically centred, a column with gap 12px): three 42px squares "A", "B", "C" (radius 10px, 1.5px rgba(255,255,255,.68) border, rgba(255,255,255,.16) fill, 700 13px white); the active one has a white fill, a #B93522 letter and scale 1.06.
- Spec columns (left 53%, vertically centred, 520px wide): a tag row (a 12px square, radius 3px, #CC4328, then 700 13px text, letter-spacing .08em, #8C331E), an h1 (Barlow Condensed 900 118px, line-height .9, ink, uppercase) and a body (500 17px/1.6, rgba(54,25,18,.84), max 440px). Spec A: "BOTANICAL INFUSION", "REAL HERBS", "Cold-pressed Tarocco blood orange steeped with crushed garden rosemary and crisp spring water in fluted apothecary glass." Spec B: "MICRO-CARBONATION", "CRISP FIZZ", "Champagne-fine carbonation with 3.8g raw fruit sugar per 100 ml and zero artificial sweeteners or synthetic flavor drops."
- Shelf caption (right 54px, bottom 48px, max 440px, right-aligned, #FDF6F0): "THREE FLUTED / POURS" (Barlow Condensed 900 64px, line-height .92) over "Chilled straight from the bottle or poured tall over clear ice." (16px, rgba(253,246,240,.82)).
- Bubbles: 24 circles, i = 0..23, size 6 + (11i mod 14) px, radial-gradient(circle at 30% 30%, rgba(255,255,255,.92), rgba(255,255,255,.16)) with a 1px rgba(255,255,255,.68) border, rising through every act.
- Below the hero (max-width 1220px, padding 112px 48px; h2 in Barlow Condensed 900 66px, line-height .94, uppercase; leads 17px/1.6 muted, max 520px):
  "The Sparkling Trio" / "Pressed citrus, steeped culinary herbs, and fine sparkling spring water sealed in reusable fluted 330 ml glass." Three white cards (radius 16px, padding 30px, 1px rgba(54,25,18,.08) border) with a 310px stage tinted #FDE0D2, #F9F0CE or #EBD9F5 holding the bottle 268px tall, a Barlow Condensed 800 32px uppercase title, text, "$36 / 12-pack" and an ink "Add case" button: "Blood Orange Rosemary", "Bright ruby citrus peel balanced with aromatic coastal rosemary needles and a dry bitter finish."; "Yuzu & Sweet Basil", "Electric Kochi yuzu zest layered over crushed Genovese basil leaf and bright white tea tannins."; "Blackberry Thyme", "Crushed Pacific Northwest blackberries infused with wild lemon thyme and crisp mineral effervescence."
  Pack band #361912, two columns (1.2fr/1fr, gap 60px): "Build Your Variety 12-Pack" / "Mix all three fluted botanical bottles in any ratio. Free cold shipping across the continental US." A card (rgba(255,255,255,.08), radius 16px, padding 36px) with three ruled rows (flavour name, "−", count 4, "+", 30px buttons), then a full-width #F4B994 button with ink text "Order 12-Pack — $36".
  Footer #210E0A: "VERVE BOTANICS" (Barlow Condensed 28px, letter-spacing .06em, white) and "© 2026 Verve Beverage Co. · Portland, Oregon".

ASSETS
Three bottle cut-outs from one template: a tall, slim, vertically fluted clear glass bottle with a crown cap, glowing tonic, condensation and an off-white label "VERVE / SPARKLING BOTANICAL / <flavour> / 330 ml": ruby red with a red cap (Blood Orange Rosemary), golden yellow with a gold cap (Yuzu & Sweet Basil), violet with a navy cap (Blackberry Thyme). See the asset prompts.

HOW IT RENDERS
- One renderAt(t) places every element with width, translate3d/rotate, opacity and z-index. It is a pure function of t, so any frame can be drawn directly.
- Act weights, with ct = t mod 7.8 and ease = easeInOutCubic(clamp(x)), easeInOutCubic(t) = t < .5 ? 4t³ : 1 - (-2t + 2)³/2: toMacro = ease((ct - 1.90)/0.85), toSpec2 = ease((ct - 3.70)/0.65), toShelf = ease((ct - 5.05)/0.90), back1 = ease((ct - 7.15)/0.60). macro = toMacro·(1 - toShelf); shelf = toShelf·(1 - back1). Every pose is lerp(lerp(arc pose, macro pose, macro), shelf pose, shelf).
- Flank bottle in slot s, a = |s|: arc width lerp(176, 100, (a - 1)/3), arc x = s·(148 - 6a), arc y = -20a + sin(1.8t + s)·4. Shelf index k = s < 0 ? 5 + a : s; shelf width lerp(280, 114, clamp((k - 1)/7)), shelf x = -255 + 136k, shelf y = 66 - 18k. x = lerp(arc x + sign(s)·macro·720, shelf x, shelf); y = lerp(arc y, shelf y, shelf); width = lerp(arc width, shelf width, shelf); rotation lerp(0, -4°, shelf); opacity = lerp(lerp(lerp(.96, .72, (a - 1)/3), 0, clamp(1.6·macro)), 1, shelf); z-index = shelf > .4 ? 24 - k : 16 - a. So the arc fans out and up with the outer bottles smaller and fainter; in the macro act the flanks fly 720px outward and fade; on the shelf all eight line up on one diagonal rising to the right, the nearest largest and on top, the far ones cut by the right edge.
- Lead bottle: width lerp(lerp(212, 470, macro), 328, shelf); x lerp(lerp(0, -255, macro), -410, shelf); y lerp(lerp(14, 42, macro), 80, shelf) + sin(2t)·5; rotation lerp(lerp(0, -4.5°, macro) + toSpec2·3.5°·macro, -6°, shelf). At 470px wide it is cropped by the top and bottom of the hero: the macro shot.
- Scene layers: shelf mood opacity = shelf; floor ring opacity clamp(1 - 2.1·macro - 2.1·shelf) and scale lerp(1, 1.8, macro); lineup title opacity clamp(1 - 2.2·macro - 2.2·shelf) and x = -90·macro; caption opacity clamp((shelf - .35)/.65) and y = (1 - shelf)·28px.
- Bubbles: bubble i starts at x0 = (63i + 40) mod 1380, y0 = 97i mod 900 and rises at 34 + 16·(i mod 5) px/s: y = ((y0 - t·speed) mod 960) - 30, x = x0 + sin(1.4t + y0)·10.

INTERACTION
- "Next View" steps through the clock times 0.6, 3.0, 4.4 and 6.2s (arc, spec A, spec B, shelf), re-phasing the clock to the next one on each click; the first click goes to 3.0.
- Rail squares A, B and C re-phase the clock to 2.8, 4.4 and 6.0s. Every jump is a cut to that moment, and the loop runs on from there.
- 12-pack builder: "−" (minimum 0) and "+" per row update the count and the button text "Order N-Pack — $X" with N the total bottles and X = 3N. Clicking it adds one to "Case (N)" and reads "Added to chilled dispatch". A card's "Add case" adds one case and reads "Added" for 1.2s.
- No pointer or scroll effects; anchors scroll smoothly. Under 960px the header links hide, the spec h1s drop to 64px and the grids go to one column.

MOTION
- Act A, the arc (0 to 1.9s): the lead bottle stands 212px wide on the glowing ring with the eight flanks fanned around it.
- Push to macro (1.9 to 2.75s): the lead grows to 470px, slides 255px left and tilts -4.5°; the flanks fly out and fade; the ring scales up and fades; the title slides 90px left and fades; the rail fades in from -32px (opacity clamp((macro - .45)/.55)); spec A rises into view: opacity clamp((macro - .42)/.5)·(1 - clamp(1.9·toSpec2)), y = (1 - opacity)·28 - toSpec2·36.
- Beat B (3.7 to 4.35s): spec A fades and lifts 36px; spec B rises in: opacity clamp((toSpec2 - .25)/.65)·(1 - clamp(2.2·toShelf)), y = (1 - opacity)·32; the bottle rolls back 3.5°.
- Shelf C (5.05 to 5.95s): the crimson gradient fades in over the peach, all nine bottles settle into the diagonal at -4° (the lead at -6°, 328px wide, far left), spec B fades out fast, the caption rises in.
- Return (7.15 to 7.75s): the shelf eases straight back into the arc, ready for the next loop.
- Rail state: A is active while toSpec2 < .5 and shelf < .3, B while toSpec2 ≥ .5 and shelf < .3, C while shelf ≥ .3.
- Idle: the flanks bob ±4px, the lead ±5px and the bubbles rise at all times; requestAnimationFrame runs renderAt((now - t0)/1000 + offset) forever.

RECORDING MODE
?capture=1 skips the loop and renders t = 0.5 once. window.__ready() returns true when every img is complete with a natural width (also wait for document.fonts.ready); window.__seek(t) renders t seconds. There is no cursor script: seek t = f/60 for f = 0..468 to record all three acts in one 7.8s loop.

QUALITY BAR
- 60 fps at device-pixel-ratio 2: only transform, width, opacity and z-index change; the gradients are static layers faded by opacity.
- The bottles look like one photo set: the same fluted glass, crown caps, condensation and label layout, with clean alpha edges that hold up at 470px wide and on the dark crimson ground.
- The arc reads as a curved lineup in depth (outer bottles smaller, higher and fainter) and the shelf as a real diagonal in perspective with the nearest bottle on top.
- The spec columns never overlap the lead bottle.
- No badges, pills or labels beyond the copy above.
```

### Asset prompts

#### bottle_orange.png, bottle_yuzu.png, bottle_berry.png (320×1078, 326×1100, 301×1024, PNG with alpha)
The lead bottle (orange) and the eight flank bottles (yuzu and berry) in all three acts, plus the product cards. Generated on white with any image model, then the background removed and the image trimmed to its alpha.

```text
Studio product photograph of a single tall, slim, vertically fluted clear apothecary glass bottle filled with glowing sparkling [FLAVOR_COLOR] botanical tonic covered in chilled condensation droplets, matte [CAP_COLOR] crown cap, minimalist off-white cotton label reading "[BRAND] / SPARKLING BOTANICAL / [FLAVOR] / 330 ml". Centered on pure #FFFFFF white with zero ground shadow and generous margins.

Variants (BRAND = VERVE):
- bottle_orange.png: FLAVOR_COLOR = ruby red blood orange, CAP_COLOR = red, FLAVOR = Blood Orange Rosemary
- bottle_yuzu.png: FLAVOR_COLOR = golden yellow yuzu, CAP_COLOR = gold, FLAVOR = Yuzu & Sweet Basil
- bottle_berry.png: FLAVOR_COLOR = violet blackberry, CAP_COLOR = deep navy, FLAVOR = Blackberry Thyme
```
