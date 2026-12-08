## 02 · Kuro Ramen
> A ramen counter hero where two giant words, RAMEN and CRAFT, sandwich a pair of overhead bowls that trade places every 2.6 seconds under faint rising steam while the whole page shifts between crimson, amber and green; a broth tab jumps straight to that bowl.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework, plain HTML/CSS/JavaScript with one 2D canvas for steam, no WebGL) for Kuro, an 18-hour craft ramen counter. It loads Google Fonts (Anton, DM Sans 400/500/600/700) and three transparent PNG bowl cut-outs from assets/: bowl_tonkotsu.png (762x682), bowl_miso.png (691x613), bowl_yuzu.png (829x683). The hero autoplays a 7.8s loop through three broths.

LOOK
- Tokens: ink #181412, muted #5A514C, paper #FAF6F0 (body background). Body text DM Sans.
- Hero: 100vh, min-height 760px, overflow hidden, white text, user-select none. Its background colour is set every frame (see MOTION); over it sits radial-gradient(circle at 50% 48%, rgba(255,238,214,.24) 0%, rgba(16,8,6,.14) 100%), warming the centre and darkening the edges.
- Broth states (background, button text colour, title on two lines, ingredients, price, front bowl, back bowl):
  1. #B82E3A, #9E212D, "Crimson Chili / Tonkotsu", "18h pork broth, rayu chili oil, torched chashu, jammy ajitama egg", $19, tonkotsu, miso.
  2. #D48135, #A95C19, "Golden Roasted / Hokkaido Miso", "Seared miso tare, sweet charred corn, cultured butter, wavy noodles", $20, miso, yuzu.
  3. #2D6E55, #1E543F, "Emerald Yuzu / Herb Shio", "Clear dashi stock, fresh Kochi yuzu peel, herb oil, poached chicken", $18, yuzu, tonkotsu.
- Header (padding 30px 56px 0, space-between, top-aligned): a 245px brand column with "KURO" (Anton 36px, letter-spacing .04em, line-height .92, 12px below) over the blurb "Eighteen-hour simmered broths, alkaline noodles cut each morning, and torched chashu served steaming at our counter." (DM Sans 500 13px/1.5, rgba(255,255,255,.88)); nav "Bowls", "18-Hour Broth", "Counters" (600 14px, gap 36px, 8px top padding); an "Order (2)" button (padding 10px 18px, radius 8px, 1.5px rgba(255,255,255,.52) border, rgba(255,255,255,.12) fill, 600 14px).
- Split type: Anton 244px, line-height .86, white. "RAMEN" sits at left 24%, top 13% of the hero, behind the bowls (z6). "CRAFT" sits at left 52%, top 47%, in front of the bowls and the steam (z22), with text-shadow 0 18px 42px rgba(48,10,14,.22). The words overlap the bowls from opposite corners, so the bowls read as wedged between them.
- Bowls: two img elements centred on the hero centre (translate(-50%, -50%) then an offset), filter brightness(1.04) contrast(1.08) saturate(1.12) drop-shadow(0 38px 48px rgba(36,10,12,.38)), a deep warm shadow on the coloured ground. Front bowl z16, back bowl z12. At rest the front bowl is 472px wide at (-96, 82) turned -5°; the back bowl is 334px wide at (114, -42) turned 9°, peeking out above and to the right.
- Buy bar (left 56px, bottom 44px, gap 22px): price "$19" (700 32px, letter-spacing -0.02em); a stepper "−" 2 "+" with 30px square buttons (radius 6px, 1.5px rgba(255,255,255,.55) border, transparent, 16px glyph, 600 15px count); and "Order Bowl" (white fill, text in the state's button colour, padding 15px 30px, radius 8px, 700 15px, shadow 0 14px 30px rgba(40,10,12,.22)).
- Meta box (right 56px, bottom 42px, 290px wide): tabs "Tonkotsu", "Miso", "Yuzu Shio" (600 13px, gap 14px, rgba(255,255,255,.62); the active one white with a 2px white underline); the title (700 28px, line-height 1.12, two lines); the ingredients (13.5px/1.45, opacity .9).
- Below the hero (max-width 1240px, padding 108px 48px; h2 in Anton 62px, letter-spacing .01em, line-height .98; subtitles 17px/1.6 muted, max 520px):
  Menu: "Three Signature Bowls" / "Every bowl is finished to order with house-aged tare, aromatic oil, and springy rye-alkaline noodles." Three white cards (radius 16px, padding 30px, 1px rgba(24,20,18,.08) border, hover lift 6px) with a 250px thumb tinted #F3D8DA, #F5E2C8 or #DAE8DB holding the bowl 225px wide, a 700 22px title, text, price and an ink "Add bowl" button: "Crimson Chili Tonkotsu" ($19) "Rolling-boil marrow broth finished with roasted garlic rayu, double torched pork belly, wood-ear mushrooms, and marinated egg."; "Golden Roasted Miso" ($20) "Sapporo red-and-white miso seared in a scorching wok with sweet charred corn, Hokkaido butter, nori, and thick wavy noodles."; "Emerald Yuzu Shio" ($18) "Crystal-clear dashi and heritage chicken stock scented with fresh Kochi yuzu peel, emerald scallion oil, and tender chicken breast."
  Dark band #161210: "Built Before Sunrise" / "Zero shortcuts, zero broth concentrates. Our kettles run through the night." Three ruled steps with Anton 40px #E28739 figures: "18 hrs", "Collagen-rich simmer", "Filtered water, roasted bones, and kombu slowly emulsify into silky broth with natural body."; "34%", "Low-hydration noodles", "Milled wheat blended with kansui mineral water and rested 24 hours for an unmistakable snap."; "6m 20s", "Jammy ajitama eggs", "Soft-boiled to exact custard yolks, chilled instantly, and cured overnight in smoky soy dashi."
  Visit: "Sit At The Counter" / "Walk-in counter seating every evening, plus chilled DIY ramen kits packed fresh for home." Two white cards: "Arts District — Los Angeles", "714 Mateo Street · Tue–Sun, 11:30 AM – 10:30 PM", "16 cedar counter seats facing the noodle boiler."; "East Village — New York", "108 E 9th Street · Daily, 12:00 PM – 11:00 PM", "Late-night yuzu shio and smoky miso service."; each with a #B82E3A "Join live waitlist" button.
  Footer #100D0C: "KURO RAMEN" (Anton 24px, letter-spacing .04em, white) and "© 2026 Kuro Noodle Bar · Los Angeles & New York".

ASSETS
Three bowl cut-outs from one template (a matte white stoneware bowl shot from a raised 55° three-quarter angle), so any pair matches in angle and light: tonkotsu (milky broth with red chili oil, torched chashu, egg, wood-ear, scallions), miso (amber broth, corn, butter, chashu, egg, nori), yuzu shio (clear broth, herb oil, chicken, egg, bamboo shoots, yuzu peel). See the asset prompts.

HOW IT RENDERS
- One renderAt(t) per frame sets the hero background colour, both bowls' width, transform and opacity, the two words' transforms, and redraws the steam.
- Only two bowl elements exist. At every frame their src is set to the current state's front and back image (only when it differs). Because each state's front bowl is the previous state's back bowl, the bowl that just came forward carries on as the new front and the next broth appears in the back slot.
- Background: an RGB lerp between the current and next state colour by tr, written to style.backgroundColor.
- Steam: a <canvas> with a fixed 1440x900 bitmap stretched over the hero (z19: above the bowls, under CRAFT); the wisps are soft, so it needs no device-pixel-ratio scaling. Each frame: clear, then 5 wisps s = 0..4 with life = (0.34t + 0.2s) mod 1; centre x = 620 + (s - 2)*36 + sin(5·life + 2t + s)*18, y = 480 - 240·life; radius r = 26 + 58·life; alpha = sin(π·life)*0.16*intro. Fill an ellipse (rx 0.7r, ry 1.15r) with a radial gradient from rgba(255,252,246,alpha) at radius 2 to transparent at r. The wisps rise about 240px above the front bowl, swelling and fading.

INTERACTION
- Broth tabs re-phase the clock to i*2.6 + 0.6s, so that state shows at once (a cut) and the loop runs on from there.
- Stepper: "−" (minimum 1) and "+" change the quantity. "Order Bowl" adds the quantity to the header count ("Order (N)") and reads "Added to counter order" for 1.6s.
- A card's "Add bowl" adds one and reads "Added" for 1.2s. "Join live waitlist" changes to "Waitlist spot held — 15 min" (Los Angeles) or "Waitlist spot held — 10 min" (New York).
- No pointer or scroll effects in the hero; nav anchors scroll smoothly. Under 960px both words drop to 120px and the grids go to one column.

MOTION
- STEP 2.6s per state, TRANS 0.74s at the end of each step, loop 7.8s. tr = easeInOutCubic(clamp((local - 1.86)/0.74)), with easeInOutCubic(t) = t < .5 ? 4t³ : 1 - (-2t + 2)³/2. The active tab, title, ingredients, price and button colour switch at tr > 0.5.
- Intro, once from t = 0: intro = easeInOutCubic(clamp(t/0.55)). The front bowl starts offset by (-280, +190)·(1 - intro), the back bowl by (+260, -170)·(1 - intro), "RAMEN" slides in from -360px and "CRAFT" from +360px, and both bowls fade in with intro.
- Front bowl (leaving): x = lerp(-96, -248, tr), y = lerp(82, 185, tr) + sin(2t)*7, width 472 to 355px, rotation -5° to -22°, opacity (1 - 1.35tr)·intro. It slides down and left, shrinks, turns and fades out.
- Back bowl (arriving): x = lerp(114, -96, tr), y = lerp(-42, 82, tr) + cos(1.8t)*6, width 334 to 472px, rotation 9° to -5°, opacity intro. Its z-index jumps from 12 to 18 once tr > 0.45, so it crosses in front of the leaving bowl.
- Words: both scale by 1 + sin(π·tr)*0.03, a small pulse during each swap.
- Idle: requestAnimationFrame runs renderAt((now - t0)/1000 + offset) forever; between swaps the bowls float on their sine terms and the steam keeps rising.

RECORDING MODE
?capture=1 skips the loop and renders t = 0.8 once. window.__ready() returns true when every img is complete with a natural width (also wait for document.fonts.ready); window.__seek(t) renders t seconds. There is no cursor script: seek t = f/60 for f = 0..468 to record 7.8s; starting at t = 0 includes the intro slide-in.

QUALITY BAR
- 60 fps at device-pixel-ratio 2: per frame only transforms, widths, opacity, one background colour and five canvas gradients change.
- The bowls look like one photo shoot: the same 55° angle, the same soft light, clean alpha edges with no white fringe, and a deep warm drop shadow on the coloured ground.
- The arriving bowl must pass in front of the leaving one, never behind it; CRAFT always overlaps the bowls and RAMEN always sits behind them.
- Steam stays faint (peak alpha 0.16) and soft, never a visible disc.
- No badges, pills or labels beyond the copy above.
```

### Asset prompts

#### bowl_tonkotsu.png, bowl_miso.png, bowl_yuzu.png (762×682, 691×613, 829×683, PNG with alpha)
The hero's front and back bowls (two at a time, swapping every state) and the menu card thumbs. Generated on white with any image model, then the background removed and the image trimmed to its alpha.

```text
Elevated 55-degree three-quarter studio food photograph of a single matte white minimalist stoneware bowl filled with [DISH_NAME], centered on a PURE SOLID FLAT WHITE (#FFFFFF) background with ZERO ground shadow. Ultra-sharp editorial culinary photography, crisp silhouette, generous white margin on all sides, zero utensils, zero text.

Variants:
- bowl_tonkotsu.png: DISH_NAME = crimson chili tonkotsu ramen: creamy pork broth streaked with red rayu chili oil, wavy noodles, two torched chashu pork slices, a halved jammy ajitama egg, wood-ear mushroom strips, a mound of sliced green scallions and toasted sesame seeds
- bowl_miso.png: DISH_NAME = golden roasted miso ramen: amber miso broth, thick wavy noodles, sweet corn kernels, a square pat of butter, torched chashu slices, a halved jammy ajitama egg, a sheet of nori standing at the rim, sliced scallions
- bowl_yuzu.png: DISH_NAME = emerald yuzu shio ramen: clear golden dashi broth dotted with green herb oil, thin straight noodles, sliced poached chicken breast, a halved jammy ajitama egg, menma bamboo shoots, sliced scallions and fine strips of yuzu peel
```
