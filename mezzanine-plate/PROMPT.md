## 06 · Rondel
> A restaurant menu served on a turning walnut table seen from a low three-quarter angle: drag, scroll or tap and the table swings round with weight and a spring detent, and the dish that stops at the front lifts, steams and takes the headline.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that shows a restaurant menu as a lazy-susan turning table, rendered with three.js 0.170.0 loaded from a CDN as an ES module (https://unpkg.com/three@0.170.0/build/three.module.js). It loads from assets/: walnut.jpg (turntable top), linen.jpg (tablecloth tile) and six transparent dish photos dish_lamb.webp, dish_mezze.webp, dish_broth.webp, dish_bread.webp, dish_bream.webp, dish_knafeh.webp.

LOOK
- Full-viewport, no scrolling. Behind a transparent WebGL canvas sits a dark wall: radial-gradient(120% 85% at 48% 28%, #1A2723 0%, #111B18 48%, #0A0F0D 100%), plus a faint warm glow radial-gradient(70% 55% at var(--lx) 26%, rgba(214,178,120,.10), transparent 70%) whose x position follows the light (see INTERACTION). A fixed SVG fractal-noise grain overlay at opacity .07, mix-blend overlay.
- The scene: a round dining table with a bottle-green linen cloth fills the lower two thirds and its far edge forms a soft curved horizon against the wall. On it stands a round oiled walnut turntable (radius 1.95, 0.085 thick, rounded edge) carrying six dishes in a ring (radius 1.32), one every 60 degrees. The front dish is largest, near the bottom centre; the back dish sits just under the headline.
- Fonts (Google Fonts): Fraunces 300 (roman and italic, optical size axis), Geist 400/500, Geist Mono 400.
- Header, padding 30px 44px: left the wordmark "Rondel" in Fraunces italic 300, 25px, #ECEAE3. Right a nav in Geist 13px, rgba(236,234,227,.62), gap 30px: "Menu", "Wine", and "Reserve a table" in #ECEAE3 with a 1px rgba(236,234,227,.38) underline.
- Headline, centred, top 9.6vh: the front dish name in Fraunces 300, opsz 144, clamp(54px, 6.7vw, 112px), letter-spacing -0.03em, colour #EFEDE6, first word roman and second word italic in #D8C59E (e.g. "Ember Lamb"). Below it, 18px gap, one centred line: the description in Geist 14px rgba(236,234,227,.58), a 26px hairline rule rgba(236,234,227,.26), and the price in Geist Mono 15px #D8C59E ("€ 34").
- Bottom left (44px, 32px): "Drag, scroll or tap a dish to turn the table", Geist 12px rgba(236,234,227,.42). Bottom right: "Tonight 18:00 – 23:00" in Geist Mono 12px, same colour.
- Dishes, in ring order: Ember Lamb, "Shoulder braised twelve hours, apricot, almond, pomegranate", 34; Garden Mezze, "Tahini, charred courgette, blistered tomato, vine leaves", 18; Saffron Broth, "Red lentil, roasted chickpea, yogurt, chili oil", 14; Fig Flatbread, "Wood-fired dough, za'atar oil, labneh, roasted fig", 16; Sea Bream, "Crisp-skin fillet, salsa verde, charred lemon, fennel", 29; Pistachio Knafeh, "Kataifi, orange-blossom syrup, pistachio, rose", 12.
- No pills, tags, cards or badges. The food and the wood carry the page.

ASSETS
- walnut.jpg 2048×2048: top-down photo of a round walnut turntable top filling the square (prompt below). Mapped on a CircleGeometry so the grain turns with the table.
- linen.jpg 1024×1024: seamless deep-green linen tile, repeated 7×7 on the dining table.
- dish_*.webp 1100 px wide (about 657–709 px tall), alpha: each dish photographed from about 30 degrees above the table, trimmed to the vessel. All six share camera angle, scale and light (from the upper left, slightly behind), so they can stand on the table as camera-facing cards.

HOW IT RENDERS
- WebGLRenderer(antialias, alpha), pixel ratio min(devicePixelRatio, 2), sRGB output, ACES filmic tone mapping, PCFSoftShadowMap.
- Camera: PerspectiveCamera fov 28, looking at (0, 0, -0.78) from 27 degrees elevation at distance 7.5 (multiplied by clamp(1.6/aspect, 1, 2.2) on narrow screens).
- Lights: HemisphereLight(#C9D6CF, #1A1410, 0.55); a warm SpotLight #FFEAD0, intensity 80, angle 0.62, penumbra 0.85, decay 1.6, at (-2.3, 6.2, -1.6) casting 2048 px soft shadows (radius 6); a cool DirectionalLight #9FB6AE 0.35 from (3, 2.5, 5) as fill.
- Dining table: CircleGeometry radius 4.6, MeshStandardMaterial with the linen map tinted #7E8E86, roughness .95, receives shadows; an open cylinder below it (height .5, tint #55665E) for the edge. A canvas-drawn radial alpha ring (darkest at 30% radius, fading to 0) lies under the turntable as its contact shadow.
- Turntable: a Group rotated about Y. Body = LatheGeometry (160 segments) from a profile with a 0.03 rounded top and bottom edge, side material = walnut texture repeated (6, 0.04) tinted #6E5446, roughness .42, casts shadows. Top = CircleGeometry radius 1.946 with MeshPhysicalMaterial(walnut map, tint #A89E96, roughness .38, clearcoat .35, clearcoatRoughness .32).
- Dishes are not 3D models: each is a PlaneGeometry DISH_W = 1.04 wide (height by image aspect) with its origin moved to the bottom edge, MeshBasicMaterial(map, transparent, depthTest false, toneMapped false). Every frame each card copies the camera quaternion (so it faces the camera) and stands on the front point of its vessel's foot: dish centre C on the ring, plus 0.33 × DISH_W towards the camera on the table plane. Cards are drawn back to front by camera-space depth (renderOrder). Their colour is multiplied by (0.62 + 0.42 × pool) × depthDim, where pool = exp(-d²/3.6) for the distance d from the light's aim point and depthDim runs 0.80 (back) to 1.0 (front), so dishes outside the light pool and at the back sit darker.
- Shadows on the walnut, as flat planes with a canvas radial alpha map (white-on-black luminance used as alphaMap, black colour): a contact shadow (0.8 × DISH_W, opacity .78), a soft shadow (1.3 × DISH_W, opacity .62) offset 0.2 away from the light, and a tight foot shadow (0.62 × DISH_W, opacity .9) at the front of the foot. All follow the dishes as the table turns.
- Steam: per dish a camera-facing plane (0.95 × 1.25 DISH_W) placed 30% up the card, ShaderMaterial with normal alpha blending, depthTest off, drawn after all dishes. Fragment: 5-octave value-noise fbm with domain warp, scrolled upward at 0.55/s, two sine sways growing with height, wisp = smoothstep(.34, .78, fbm), gaussian width mask widening from .13 to .32, fade in over the bottom 7% and out from 42% to 95% of the height, extra density near the base, colour (0.95, 0.93, 0.88), alpha × the dish's steam amount.

INTERACTION
- Drag (pointer events, works with touch, cursor grab/grabbing): while held the table aims at its angle at press + dx / pxPerRad, where pxPerRad is the projected pixels per radian at the front of the dish ring, so the front dish stays under the finger. On release it snaps to the nearest detent ahead of the throw: target = round((θ + ω × 0.3) / 60°) × 60°.
- Wheel or trackpad: every 36 px of accumulated delta (at most one notch per 240 ms) turns the target one dish; the target is kept within 2.6 dishes of the current angle so a long scroll builds weight instead of running away. Arrow keys do the same.
- Tap a dish (moved less than 6 px, under 0.4 s): the front-most dish whose screen ellipse contains the point turns to the front by the shortest way.
- The extra detail: the warm spotlight follows the pointer. Its position shifts by (x - 0.5) × 2.4 and (y - 0.5) × 1.6 and its aim by 1.3 / 0.9, eased with rate 3.2/s, so the pool of light slides across the wood and dishes, and the wall glow follows.
- After 6 s without input the table advances one dish every 4.5 s.

MOTION
- One fixed-step simulation at 1/60 s drives everything. Free spring towards the target: k 34, damping ratio 0.58 (one visible overshoot, like a detent settling). While dragging: k 160, damping ratio 0.95.
- Front lift: for dish i at angle φ = θ + i × 60°, front = max(0, cos φ)^40, slow = 1 - smoothstep(0.35, 1.4, |ω|). Lift springs (k 120, damping ratio 0.42, a small bounce) to front × slow. A lifted dish rises 0.11 units and grows 5%; its contact shadow fades by 75% and grows 12%, the foot shadow fades 55% (a visible gap opens), the soft shadow spreads.
- Steam eases to front × slow × heat (rate 1.3/s up, 3/s down); heat is 1 for lamb and broth, .85 bream, .75 flatbread, .5 knafeh, .2 mezze.
- Headline: u = -θ / 60°; the name shown is round(u), frac = u - round(u). Name opacity = 1 - smoothstep(.06, .46, |frac|), translateX = -frac × 150 px; the meta line fades faster (.03 to .30) and moves -frac × 70 px. So the title slides with the turn and swaps exactly at the half step.
- Boot: tone-mapping exposure 0.55 to 1.0 over 0.55 s (ease-out cubic), headline rises 24 px over 0.8 s, header and footer fade in from 0.15 s. The table starts 0.38 of a dish off and settles into the first detent.

RECORDING MODE
- With ?capture=1 the body gets is-capture, which shows a drawn arrow cursor. window.__ready() returns true once textures and fonts are loaded; window.__seek(t) re-runs the same simulation from t = 0 in 1/60 steps (states cached per frame) with scripted inputs, then renders. Clip 7.0 s.
- Script: the cursor rises to the front dish's right side and presses at 0.78 s, drags 330 px left until 1.30 s and lets go (the table throws on to Garden Mezze and settles with a bounce by about 2 s), drifts to the table centre and scrolls one notch at 3.00 s and another at 3.32 s (the table swings two dishes, past Saffron Broth, to Fig Flatbread), then moves to the dish waiting on the right and clicks it at 4.92 s (Sea Bream turns to the front, lifts and steams), and drifts away by 7.0 s. Press feedback scales the cursor down 15%.

QUALITY BAR
- 60 fps at DPR 2 on a laptop; textures with anisotropy up to 8; no layout shift when fonts load.
- The dishes must look photographed on the table: shared camera angle and light, three shadow layers, dimmer at the back and outside the light.
- The table must feel heavy: no linear tweens, the spring settles with one overshoot, a drag follows the finger exactly, the throw keeps momentum.
- Steam is gentle and only on the dish at the front once it has stopped.
- Avoid clutter: no pills, step numbers, badges or extra cards. Never beige or cream backgrounds.
```

### Asset prompts

#### walnut.jpg (2048×2048, JPEG)
The turntable top, mapped on the circle so the grain visibly turns with the table.

```text
Orthographic top-down photograph, exactly 90 degrees overhead, of a round solid oiled walnut lazy-susan turntable top. The circle is perfectly round and fills the square frame edge to edge (its rim touches all four edges). Three bookmatched walnut boards with straight, fine grain running in one direction, subtle chatoyance, warm mid-brown #5A3A24 to dark #2E1D12, a thin rounded chamfer ring along the very edge catching a little light. Even soft light, no hot spots, no vignetting, no objects on it, no shadow. Outside the circle pure black #000000. No text, no labels, no logos. Used as a texture on a 3D turning table seen from a low angle.
```

#### linen.jpg (1024×1024, JPEG)
The tablecloth, tiled 7×7 on the dining table under the turntable.

```text
Seamless tileable texture, exactly top-down: washed heavy linen tablecloth in deep bottle green #1E352F, fine visible slub weave, very soft natural creases, perfectly even flat lighting with no shading gradient and no vignetting, so it tiles without seams. No objects, no text, no labels, no logos. Used as a repeating texture on a 3D table surface.
```

#### dish_lamb.webp, dish_mezze.webp, dish_broth.webp, dish_bread.webp, dish_bream.webp, dish_knafeh.webp (1100 px wide, WebP with alpha)
The six dishes, generated on a transparent background (the lamb first, the others with the lamb image as a reference for angle, scale and light), trimmed to the vessel and resized to 1100 px wide.

```text
Three-quarter editorial food photograph of ONE dish. Camera elevated about 26-30 degrees above the table plane, looking straight at the front of the dish, 70mm lens, no tilt, so the round vessel reads as a wide ellipse plus the vessel's visible side wall below it. The whole vessel is centred horizontally, its rim spans 88% of the frame width, nothing cropped. Warm low key light from the upper-left and slightly behind, a soft fill from the front, glossy highlights on sauces and on the rim, real food volume and texture, restaurant plating, sharp edge to edge. Isolated on a transparent background: no table, no tablecloth, no cast shadow, no cutlery, no props, no steam. No text, no labels, no logos. Shown as a dish riding on a dark walnut turntable on a dark web page, at about 760 device pixels wide.

Variants:
- lamb: slow-braised spiced lamb shoulder in a glossy saffron-amber glaze in a wide speckled cream stoneware bowl with a raw-edged rim; caramelised apricot halves, toasted slivered almonds, pomegranate seeds, coriander, a cinnamon stick.
- mezze: tahini hummus swirled with olive oil and dukkah, charred courgette ribbons, blistered cherry tomatoes, olives, stuffed vine leaves, on a wide hand-painted cobalt-blue and white plate.
- broth: saffron red-lentil broth with roasted chickpeas, a yogurt swirl, red chili oil, coriander and a lemon wedge, in a deep terracotta bowl with a glazed interior.
- bread: wood-fired blistered flatbread brushed with green za'atar oil, labneh, roasted fig halves and flaky salt, on a round matte charcoal stoneware plate.
- bream: grilled sea bream fillets with crisp skin, charred lemon half, capers, salsa verde and shaved fennel, on a wide matte pale-grey stoneware plate.
- knafeh: round pistachio knafeh, golden kataifi top glistening with orange-blossom syrup, crushed pistachios, dried rose petals, in a round hammered copper pan.
```
