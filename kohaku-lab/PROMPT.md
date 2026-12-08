## 06 · Kohaku Lab
> A white studio table of photoreal translucent fruit jellies that wobble when you poke or drag them and split into wet-edged halves when you drag a chef's knife across them.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) called "Kohaku Lab": a white table of translucent fruit jellies (kohakutou) that wobble when touched and split cleanly under a knife. It uses plain WebGL2 (no libraries), Google Fonts Inter (500, 600, 900), and seven transparent WebP photos from assets/: yuzu.webp, jade.webp, plum.webp, bloom.webp, bloom2.webp, melon.webp and knife.webp.

LOOK
- One full-window WebGL2 canvas showing a virtual 1440x900 table fitted with "contain"; numbers below are table px.
- Table: radial gradient from (40%, 34%) out to 0.62 x the diagonal, #FAFAFA -> #F3F3F3 at 0.55 -> #E3E4E5, plus a seeded 192 px noise tile in overlay at 2.8% opacity.
- The wordmark is painted into the table texture (so jellies refract it): "KOHAKU" / "LAB" in Inter 900, size clamp(viewport width x 0.076, 64, 112) px, letter-spacing -0.045em, #111111, left edge at 40 px (offset by the glyph's actual left bearing), first baseline at 58 px + 0.74 em, second line 0.86 em lower.
- DOM mark above it at top 27, left 40: a filled 7 px dot, a 7 px ring (1.5 px stroke), then "kohaku / lab" in Inter 13px/600, 0.01em, #1C1C1F.
- Dock 26 px from the bottom, centred: a frosted capsule (rgba(255,255,255,.74), backdrop blur 20px saturate 1.5, 0.5 px hairline rgba(17,17,17,.12), shadow 0 14px 34px -16px rgba(17,17,17,.30), 4 px padding). Inside: a segmented control "Play" | "Knife", a 1x16 px divider, then "Shake" and "Reset". Labels Inter 13px/500, -0.005em, #505056 (hover #111111), padding 10px 17px. The selected segment is a #141416 pill that slides; it holds a white copy of both labels counter-translated by -x inside an overflow-hidden thumb, so label colour flips exactly at the pill edge.
- Seven jellies to start: yuzu (446,208, -0.10 rad), kiwi "jade" (226,566, 0.16), plum (652,336, 0.20), plum (774,606, -0.28, scale 0.92), cherry blossom "bloom" (1008,300, 0.10), plum blossom "bloom2" (1040,572, -0.18), bloom (1272,512, 0.42, scale 0.84). The yuzu overlaps the end of "KOHAKU" so the type shows softly through it.

ASSETS
Six top-down jelly photos with alpha and a santoku knife (1200x193), lit from the top-left (see asset prompts). Longest side on the table: yuzu 236, jade 284, plum 212, bloom 236, bloom2 218, melon 292; knife 404 long. Transmission per kind: 0.30 (yuzu, plum), 0.36 (melon), 0.38 (jade), 0.40 (blooms).

HOW IT RENDERS
- On load, per jelly: a 96-ray outline polygon from the alpha centroid; scale from the opaque bounds; shadow tint = pow(average opaque colour, 1.5) x 0.92. Shadow texture at 1/3 resolution with padding: R/G/B = alpha blurred with sigma 2.6 / 11 / 26 table px (3-pass box blur). Knife: sigmas 2 / 7 / 16, and its cutting edge found at 70% of its length is the point under the cursor.
- Each piece is a 28x28 grid mesh over its photo; vertex shader: r = |local| / radius, dome = clamp(1 - r^2); p = local x (1 + squash x (0.6 + 0.4 dome)); p += lean x (0.1 + 0.9 dome); p *= 1 + ripple x sin(7.5 r - phase) x min(r, 1.2); rotate, scale by 1 + 0.0012 z (height), place.
- Pass 1, offscreen scene texture: the table, then shadows multiplied (DST_COLOR, ZERO). Contact: R channel, neutral, strength 0.34 fading out by z 22, offset (1.5 + 0.3z, 2.5 + 0.4z). Soft: G mixed toward B by height, jelly-tinted, strength 0.62 x (1 - 0.45 zf), offset (9 + 0.26z, 13 + 0.36z), zf = min(z/120, 1).
- Pass 2: copy the scene to the screen. Pass 3: jellies, premultiplied alpha with mipmaps. The fragment shader samples the scene behind the pixel, offset by -0.09 x dome x the vertex's offset from the piece centre (magnifies toward the middle), with a 7-tap frosted blur of radius 2.2 px, and multiplies the photo by clamp(behind / 0.962, 0, 1.12) weighted by transmission x (1 - highlight mask).
- Slicing is clipping: each piece keeps up to 4 cut half-planes in local space (1 device-px anti-aliased edge). Beside a cut the jelly darkens 18% over 6 px and a white wet lip (66%) fades over 0.85 px. Below every cut edge that faces down-screen, draw an 8 px wall: project the pixel up onto the cut line, sample the photo there and 9 px deeper (textureLod with explicit LOD, never implicit derivatives inside branches), apply pow 1.45, darken to 70% toward the bottom, add a 0.30 sheen band at 30% height and a bright top edge.
- While the blade is inside a jelly, draw a score line: a 50% darker core with a thin white rim.
- Pass 4: knife shadow (multiplied, tint (0.62, 0.64, 0.68), offset (6 + 26 lift, 9 + 36 lift)), then the knife sprite rotated to its heading and flipped vertically when pointing left, so the edge always leads.
- DPR min(devicePixelRatio, 2); clear to #F2F2F2 on resize so nothing flashes black.

PHYSICS (fixed 1/60 s steps, seeded mulberry32)
- Bodies: polygon, collision proxy of 1-5 inscribed circles along the principal axis, mass = area / 1000. Circle contacts: 30% positional correction, normal impulse factor 1.25 (restitution 0.25) with angular terms; contacts add a little squash. Walls at x 22 and 1418, y 74 and 866, bounce -0.3.
- Gravity 2400 on height z. Landing adds squash clamp(impact x 0.0058, 0.3, 3.4) and a ripple; impacts over 450 push neighbours within 400 px. Table friction exp(-4.2 dt), spin exp(-5.5 dt).
- Jelly springs: lean K 640, C 10.5, driven by -2.1 x acceleration, clamped to 0.14 x radius; squash K 900, C 12, clamped -0.12..0.16. Ripple decays exp(-4.5 age), phase 26 x age.
- A cut happens when the blade enters and then exits a piece: split the polygon (Sutherland-Hodgman); refuse halves under max(700 px^2, 6%). Halves get 62-84 px/s apart along the normal, 34 px/s along the stroke, 0.35-0.75 rad/s opposite spins, lean kick 150, squash +1.6, ripple 0.02. A scoring blade drags the jelly 7 px/s.

INTERACTION
- Play (default): moving onto a jelly pokes it (lean 90 px/s along the motion, squash +0.6). Pressing a jelly grabs it at that point (lifts to z 12, squash +1.1); it follows with a spring (target velocity 22 x offset, blend 0.36). A click on bare table (moved under 6 px, under 450 ms) drops the next jelly from height 260, in the order melon, yuzu, plum, bloom, jade, bloom2 (max 36 pieces).
- Knife (button or K): the system cursor hides; the knife follows the pointer, fades in at 0.24 per step, turns toward the motion (0.32 per step pressed, 0.12 hovering) and stays lifted (scale 1.035, longer shadow) until pressed. Drag across jellies to slice.
- Shake: every piece hops (vz 240-350, sideways 120-240 px/s, spin +-0.75, squash -1.5). Reset: pieces shrink 30% and fade over 0.18 s; the seven originals fall back from z 64 + 6i, 45 ms apart, scaling in from 0.9 over 0.14 s.
- Pointer events (touch-action none), so touch works.

MOTION
- Segment pill: 0.42 s, e = 1 - exp(-7.5u)(1 + 6.15u). Shake/Reset press: 6% scale dip and a 7% grey fill, 80 ms in, then exp(-14t)cos(18t) for 0.36 s.
- On load the seven jellies plop down one by one (0.18 s + 0.06 s each, from z 70 + 6i).

RECORDING MODE
?capture=1 adds is-capture to body, shows a 34 px black arrow cursor and plays a 7.4 s script. window.__ready() is true after fonts, images and toolbar measurement; window.__seek(t) re-simulates from snapshots cached every 15 frames and renders frame round(60t). Beats: idle wobble, hover poke on the plum blossom; 0.84 s click the table, the watermelon drops from 240; 1.24 s Knife; 1.54-2.10 s diagonal cut through watermelon and plum; 2.36-2.96 s long cut through watermelon, plum and both blossoms; 3.22-3.56 s vertical chop through the cherry blossom; 3.88 s Play; 4.18-4.80 s drag the kiwi; 5.14 s Shake; 5.90 s Reset, whole jellies back by 6.5 s. The arrow fades while the knife shows.

QUALITY BAR
- 60 fps at DPR 2 while slicing 30+ pieces.
- Reads as real agar: type and shadows seen through it, tinted soft shadows, wet cut walls, no white fringes.
- Cuts are clean anti-aliased edges with a wall, no seams.
- Nothing pops: short fades paired with scale.
- No hints, pills, step numbers or debug text.
```

### Asset prompts

#### yuzu.webp, jade.webp, plum.webp, bloom.webp, bloom2.webp, melon.webp (812×832 to 900×900, WebP with alpha)
The six jellies on the table. Each is photographed on white, cut out to a clean alpha (no white rim), cropped to the object plus 8 px and saved at a longest side of 900 px. The page outlines it, refracts the table through it and clips it when cut.

```text
Photoreal studio product photograph, camera directly overhead (straight top-down flat lay, 90 degrees), of ONE translucent kohakutou-style agar fruit jelly, centred with generous empty margin (the jelly fills about 78 percent of the frame), on a seamless pure white #FFFFFF background. Material: thick glossy wet fruit jelly, a 15 mm slab with softly rounded edges, translucent so light passes through and it glows from within (subsurface scattering), a slightly denser darker rim where the edge is thicker, a few tiny suspended micro bubbles. Light: one large soft box at the top-left, so there is a soft glossy specular highlight crescent on the upper-left of the top surface and a small crisp glint; the lower-right edge is slightly deeper in tone. No cast shadow and no reflection on the background (the jelly will be cut out and placed on a white table by code that draws its own shadow). Razor-sharp focus edge to edge, macro detail, real photograph, not illustration, not 3D cartoon, not vector, not clip art. No text, no labels, no logos, no plate, no props, no hands.

Make one image per subject:
- yuzu.webp. Subject: a round yuzu citrus wheel (a cross-section slice) made of jelly: ten translucent lemon-yellow segments #FFE04A to golden #FFC21A (clearly yellow like a yuzu or lemon, not orange), each with fine juice-vesicle texture, separated by milky translucent white membranes, a pale cream pith ring and a thin glossy golden-yellow rind #F2B400 at the outer edge, a small pale centre.
- jade.webp. Subject: a round kiwi-fruit cross-section slice made of jelly: translucent vivid green #6CC232 flesh with fine radial fibres, a lighter glowing chartreuse #D6F59A star-shaped core, a ring of small glossy black seeds #141A0E around the pale centre, and a slightly darker green #3E8E1E edge with no skin.
- plum.webp. Subject: a whole plum made of jelly, seen from above: a slightly oval dome with a soft suture crease running from top to bottom, deep translucent ruby #B80F2C to crimson #E8344F, glowing warm pink #FF8FA0 where it is thinner near the edge, and a pale amber plum stone #E9B872 suspended inside, softly visible through the jelly. No stem, no leaf.
- bloom.webp. Subject: a five-petal cherry blossom (sakura) shaped jelly: petals with small notched tips, translucent coral #FF6B4A deepening to #F0482A toward the centre and glowing peach #FFB08A at the petal edges, delicate petal veins, and a small cluster of pale yellow #FFE6A0 stamens suspended at the centre.
- bloom2.webp. Subject: a five-petal plum blossom (ume flower) shaped jelly with fully rounded petals: translucent rose pink #FF7A8A deepening to raspberry #E8405E toward the centre and glowing blush #FFC4C4 at the petal edges, delicate petal veins, and a small cluster of pale gold #FFE09A stamens suspended at the centre.
- melon.webp. Subject: a watermelon wedge (a triangular slice with a curved outer edge) made of jelly, the point at the top: translucent watermelon red #F23D5A flesh glowing lighter pink #FF8FA3 near the point, a band of pale translucent green-white #E3F5D8 rind and a thin glossy dark green #1F7A3E skin along the curved outer edge, and seven glossy black seeds #1A1014 suspended in the flesh.
```

#### knife.webp (1200×193, WebP with alpha)
The knife tool. It is cut out on white and cropped tight. The page rotates it to the stroke heading, flips it when it points left, and draws its shadow from the alpha.

```text
Photoreal studio product photograph, camera directly overhead (straight top-down flat lay), of ONE premium Japanese santoku chef's knife lying flat and perfectly horizontal, blade pointing right, cutting edge at the bottom, handle on the left, spanning about 88 percent of the frame width, centred on a seamless pure white #FFFFFF background. Blade: brushed satin stainless steel #C9CED4 to #EEF1F4 with a fine mirror-polished bevel along the straight cutting edge, a soft sheep's-foot tip, a subtle hammered texture near the spine, clean steel bolster. Handle: matte black pakkawood #1E1E1E with two polished steel rivets. Light: one large soft box at the top-left giving a long soft highlight along the blade face. No cast shadow and no reflection on the background (it will be cut out and placed by code). Razor sharp, real photograph, not illustration, not 3D render look, not clip art. No text, no logo, no engraving, no hands.
```
