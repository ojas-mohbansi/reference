## 06 · Verdant Rooftop Seed
> A blue-sky wildflower meadow hero with photoreal blooms standing both in front of and behind a serif headline; sweep the cursor through them and the stems whip, the heads spin and petals fly, and "Explore the seed" bursts the whole meadow at once.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for "Verdant", a rooftop wildflower seed brand: a meadow hero drawn in plain WebGL2 on two transparent full-screen canvases, one behind the headline and one in front of it. It loads assets/sky_meadow.jpg as the backdrop and the photoreal cut-out sprites in assets/meadow/ (12 flower species as stem + head, 2 grass tufts, 12 petals).

LOOK
- Body #0D4FA8, white text, Inter 400/500/600 and Instrument Serif from Google Fonts, antialiased, no scroll, no selection.
- Backdrop: fixed full-screen sky_meadow.jpg at center bottom / cover, under linear-gradient(180deg, rgba(6,40,104,0.30) 0%, rgba(12,70,160,0.08) 42%, transparent 64%).
- Top bar: fixed, top 22px, centred, width min(580px, 90vw), pill, background rgba(8,36,76,0.28) with backdrop blur(14px), 1px border rgba(255,255,255,0.30), padding 8px 10px 8px 22px. Left "Verdant" (Instrument Serif 20px, letter-spacing 0.01em); middle "Seed Mixes", "Rooftops", "Field Notes" (Inter 12px 500, gap 22px, rgba(255,255,255,0.94)); right "Order Pack" (white pill, text #122E1A, Inter 11.5px 600, padding 8px 16px).
- Headline block: fixed, centred at 50% / 34.5%, width min(760px, 88vw). H1 "Your city roof would" / "rather be a meadow." in Instrument Serif 400, clamp(50px, 5.8vw, 86px), line-height 0.96, letter-spacing -0.02em, text-shadow 0 4px 26px rgba(6,42,96,0.50), 0 1px 4px rgba(6,36,82,0.34). 24px below, the button "Explore the seed": white pill, text #122E1A, Inter 13.5px 600, padding 13px 26px, shadow 0 14px 32px rgba(6,44,92,0.30), hover translateY(-2px) scale(1.03) over 0.25s cubic-bezier(0.22,1,0.36,1).
- Stack (z-index): backdrop 1, #back canvas 2, headline 4, #front canvas 6, ground shade 7 (bottom 22%, gradient rgba(14,40,10,0) → rgba(14,40,10,0.22) at 60% → rgba(8,26,6,0.42)), top bar 25. Canvases ignore pointer events.
- Real photographic flowers sharing one light (upper left), haze on the far blooms, lens blur on the near ones, and type threaded through the meadow: two blooms rise from behind the middle of the words, the rest stand in front.
- Meadow layout on a 1440×900 design frame (x scales by W/1440; y and all sizes by H/900). Items have root r, head pivot p, head width hw (grass: height ht), resting tilt (rad), optional turn (x-squash), blur, shade. 54 items:
  - Far, back canvas: 16 small blooms, hw 24–36, tilt ±0.05–0.3, roots y 626–770, heads 60–90 px above, across x 70–1410: daisy, buttercup, cosmos, rudbeckia, cornflower, aster, daisy, bell, buttercup, scabious, wcosmos, poppy, cornflower, daisy, echinacea, calpoppy.
  - Mid, back canvas, behind the middle of the words: scabious r (640, 1010) p (652, 318) hw 74 tilt -0.25 turn 0.92; calpoppy r (842, 1010) p (820, 262) hw 84 tilt 0.3.
  - Mid, front canvas: 21 sharp blooms, hw 62–124, tilt ±0.1–0.35, roots y 980–1070 (below the frame). Framing the headline, left: bell p (262, 128), cosmos (196, 228), echinacea (318, 344), daisy (80, 420); right: scabious (1398, 150), rudbeckia (1218, 214), cornflower (1344, 304), aster (1094, 346). Under the button, heads at y 474–690: poppy, daisy, wcosmos, buttercup, scabious, aster, bell, daisy, rudbeckia, poppy, cornflower, cosmos, calpoppy. Four have turn 0.86–0.9.
  - 5 mid grass tufts, front, ht 300–360, shade 0.92, at x 372, 600, 770, 912, 1120.
  - Near, front, out of focus: poppy r (70, 1300) p (96, 770) hw 270 blur 9; calpoppy r (330, 1260) p (300, 905) hw 230 blur 8; cosmos r (1400, 1300) p (1362, 730) hw 290 blur 10; daisy r (1170, 1200) p (1196, 892) hw 240 blur 8.
  - 6 near grass tufts in front of everything at x -20, 250, 560, 1020, 1262, 1470, ht 330–620, blur 5–7, shade 0.78–0.82.

ASSETS (see the asset prompts below)
- sky_meadow.jpg, 1376×768: blue sky, one cloud, rolling grass hills.
- meadow/<species>_stem.webp (1000 px tall) + <species>_head.webp for cosmos, wcosmos (white cosmos), daisy, poppy, calpoppy (California poppy), rudbeckia, buttercup, echinacea, cornflower, bell, aster, scabious. Stem sprite = stem and leaves; head sprite = the bloom.
- meadow/grass1_stem.webp, grass2_stem.webp: tufts, no head. meadow/petal01–12.webp (128 px): 01–03 pink, 04–06 white, 07–08 red, 09–10 orange, 11–12 gold.
- A META table measured per stem sprite in image px: w, h, root (stem base, y 988), pivot (where the head attaches), head [x, y, w, h] (head sprite position in stem coordinates), hc (head centre, the spin axis). Cosmos: w 512, root (252.5, 988), pivot (243.5, 249.6), head [1, 0, 389, 345], hc (189.5, 167.5). Grass: pivot y 0.

HOW IT RENDERS
- One WebGL2 sprite renderer per canvas (premultipliedAlpha, antialias), DPR capped at 2. Vertices [x, y, u, v, fade] in CSS px go into one Float32Array of triangle strips, uploaded once per frame, one drawArrays per strip. Textures premultiplied on upload, mipmapped (LINEAR_MIPMAP_LINEAR), clamped; blend ONE, ONE_MINUS_SRC_ALPHA. Fragment: c = texture(tex, uv, bias) * tint; c.rgb = mix(c.rgb, hazeCol * c.a, haze); out = c * alpha * fade, hazeCol (0.56, 0.68, 0.66). Far blooms: haze 0.2, mip bias 0.35. Stems and grass tinted (shade, shade, 0.96·shade); heads untinted.
- Stem as a bendable ribbon: spine angle phi(u) = K(2u − u²) + B·u², u = s/Lb (held at 1 past Lb), K = c + A (rest curvature + root mode), B = whip mode. Integrate from the root in midpoint steps of at most 14 px. Emit 27 rows up the sprite (plus rows every 28 px where the stem is stretched below the sprite to reach its root, sampling the bottom row), each two vertices along the normal (cos phi, sin phi) at the sprite's left and right edges. Fade = smoothstep(0, fadeLen, s): far blooms min(0.42·length, 70 px), so stems melt into the photographed grass; others 26 px.
- Layout solve: scale = hw / head sprite width; 40 iterations find extension E and rest curvature c that put the pivot on p (c += 0.9·ex/Lb; E = max(0, E − 0.9·ey)). Grass: scale = ht / root y.
- Head: one quad about the pivot, rotated by tip angle + hinge Hg + tilt; about the head centre, x-squashed by turn·cos(T) (a fake 3D turn), spun by S, scaled 1 + 0.12·P, offset (ox, oy).
- Near items: stem and head merged on a half-resolution canvas with ctx.filter blur (design px converted to sprite px), padded 2.6×blur, cached.
- Draw order: back canvas by depth, flowers before grass, then root y; front canvas mid items, then petals, then near items. A petal overlapping a guard box (below) is drawn on the back canvas, so it passes behind the letters and the button.

INTERACTION
- Pointer velocity: exponential average (k 0.55) of move deltas, decaying ×0.6 per frame after 60 ms still; pointerleave deactivates.
- Contact (speed > 30 px/s): test the segment from 38% up the stem to the head centre (grass: 45% to 75% up). If its distance d < reach (80 px + 0.8·head width; grass 80 px): w = (1 − d/reach)²·(0.45 + 0.55·u), u = position along the segment (grass: no u term); drive = 0.85·vx + 0.35·speed·side; push = 0.03·drive·min(speed, 2600)·w / max(Lb, 60), ×1.4 grass, ×0.45 near.
- Burst: hit = hit·e^(−3dt) + |push·dt|. When hit > 2.6, at most every 1.2 s, a far or mid bloom bursts with m = clamp(speed/1700, 0.45, 1): spin target = nearest whole turn + side·2π (two turns if m > 0.72 and mid), spin velocity += side·(12 + 6r)·m, turn velocity ±(7 + 5r)·m, head kick (far 150, mid 380 + 200r)·m as x 0.8·side, y −0.55, pop velocity += 3.2·m, petals far 1 + round(2r·m), mid round((6 + 4r)·m).
- "Explore the seed" click: every item gets m = clamp(1.15 − d/(0.75·max(W, H)), 0.3, 1) from its head's distance to the button, root velocity += 7·side·m (near ×0.4), whip velocity += 6·side·m, and a burst.
- Headline guard: per line, measure the first and last letter (skip trailing punctuation) with DOM Ranges, height trimmed 14% top / 12% bottom, padded 10 px across, 8 px vertically. A mid or near head (looked 0.06 s ahead, box ±0.55·head width) about to overlap a box is pushed ±420 away from its centre and its velocities toward it damped (×0.6; offset ×0.5). The type is never covered.

MOTION
- Fixed step 1/120 s, at most 12 per frame. Randomness from a mulberry32 per item seeded 1000 + i·7919, so runs are deterministic.
- Breeze: target = (0.7·sin(t·2π/4 + 3.1·x/W + phase) + 0.3·sin(t·2π/2 + phase2))·amp, phase = i·2.399963, phase2 = i·1.7137; amp far 0.05, mid 0.028, near 0.02, grass 0.045. The 4 s and 2 s periods close the loop exactly at 4 s.
- Root mode A: a = −wA²(A − target) − 2·0.22·wA·(vA − target velocity) + push + guard. Whip B: a = −wB²·B − 2·0.26·wB·vB − 0.3·aA + 1.2·push. wA = 9.5·slow, wB = 15·slow, slow = (100/size)^0.28, size = hw (grass 0.35·ht). Clamp |A| ≤ 1.05, |B| ≤ 0.95, bounce −0.3.
- Head springs (ω, ζ): hinge 18, 0.3, driven by −0.0175·tip acceleration, clamped ±0.5 rad; spin 6.5, 0.5 toward its target; turn 9, 0.25, clamped ±1.15; offset 8, 0.42; pop 14, 0.3.
- Petals: length = head width·(far 0.4, else 0.27)·(0.75–1.25); launched at −π/2 + 0.75·side + (r − 0.5)·2.4 rad, (150–450)·(0.55 + 0.45·m) px/s (far ×0.5), plus 0.35 / 0.25 of the head velocity. vy += (300 − 1.7·vy)·dt, vx −= 1.36·vx·dt, sway 20–65 px/s at 2.5–6 rad/s, spin ±4.5 rad/s decaying e^(−0.6t), flip 4–10 rad/s drawn as a y-squash cos(flip) (at least 0.16) shaded 0.72 + 0.28·|cos|. Life 2.1–2.8 s, fade in 0.06 s, out over the last 0.55 s. Within a guard box grown by 0.7·size + 22 px, pushed sideways at 5200 px/s², fall damped e^(−3dt). Petals by species: cosmos pink; wcosmos white (1, 0.97, 0.97); daisy white; poppy red; calpoppy orange; rudbeckia gold; buttercup gold (1, 1.04, 0.8); echinacea pink (0.92, 0.74, 0.96); cornflower, bell, aster, scabious white tinted (0.34, 0.5, 1.0), (0.58, 0.46, 0.98), (0.66, 0.54, 0.96), (0.8, 0.7, 0.98).

RECORDING MODE
?capture=1 shows a fake cursor (40 px SVG arrow, fill #0B0C0E, 2.6 px white stroke, drop shadow). window.__ready() is true once images, fonts and textures are in. window.__seek(t) replays the simulation from a reset at 120 steps/s up to t (resetting when t goes back), cursor velocity by central difference, then renders. Script (4 s): 0–0.66 s the cursor rests at (0.155W, 0.5H) with a tiny drift; 0.66–1.51 s one fast flick to (0.885W, 0.555H) through the blooms under the headline (trapezoid speed, 0.16 s cosine ease-in, 0.3 s cosine ease-out, sagging 0.06H mid-way); then it eases back (−0.008W, −0.01H) over 1.6 s while the meadow springs back. Record at 1440×900.

QUALITY BAR
- 60 fps at DPR 2 with all 54 items and every petal: one buffer upload and one pass per canvas, no per-frame canvas filters.
- Stems bend as one smooth curve from the root, leaves riding along; heads stay on the pivot; spins settle face-forward.
- The first and last letter of each headline line are never covered by a bloom or petal.
- Far blooms sit inside the photo (hazed, soft, stems fading into the grass); near blooms read as real lens blur.
- Petals tumble and flutter, never slide like flat confetti.
- Avoid cartoon or vector flowers, stems drawn as lines, shadows on the sky, glow, extra UI or labels.
```

### Asset prompts

#### sky_meadow.jpg (1376×768, JPEG)
The photographed backdrop, drawn full-screen at center bottom / cover behind both canvases. Any image model, 16:9.

```text
Photorealistic low-angle landscape photograph, 16:9, of a summer meadow under a deep, clear cobalt-blue sky. The sky fills the upper half of the frame: a smooth gradient from deep ultramarine (#0A3A8C) at the top to a clear lighter blue (#3D7FD2) near the hills, no haze, no sun in frame. Two smooth rounded grassy hills meet in a soft V-shaped dip just right of centre: the left hill's crest is about 43% down from the top at the left edge, the right hill rises higher toward the top-right corner (about 35% down). One single bright white puffy cumulus cloud sits low in the dip between the hills, right of centre, its base hidden behind the slopes. The hills are short, bright green turf lit by warm afternoon sun from the left, with soft shading in the folds. The lower 40% is a foreground slope of long, fresh wild grass blades in sharp focus, sprinkled with small white clover heads, tiny white daisies and a few small yellow buttercups; every flower is small, no big blooms. Camera at ground level in the grass, wide lens, everything sharp, rich natural colours. Keep the upper middle of the sky empty for a headline. No people, no buildings, no trees, no text, no logos, no watermark.
```

#### meadow/{species}_stem.webp + {species}_head.webp, 12 species (stems 360–542×1000, heads 256–415×205–345, WebP with alpha)
Twelve photoreal flower cut-outs, each generated whole on a transparent 1024×1536 portrait canvas (cosmos first, then every other species with the cosmos image as a reference so the set shares its light), cropped, scaled to 1000 px tall and split by hue and connectivity into a bendable stem-and-leaves sprite and a spinning head sprite.

```text
Photorealistic botanical cut-out of ONE single [SPECIES] Shown full length from the clean cut end of the stem at the very bottom of the frame up to the top of the bloom, filling almost the full height of the tall portrait frame with a small margin, the stem rising from the bottom center. Bright natural summer daylight from the upper left, soft realistic shading, crisp macro botanical photography, everything in sharp focus, true natural colours. Isolated single plant only: no ground, no soil, no grass, no pot, no vase, no other flowers, no cast shadow. No text, no labels, no logos, no watermark. It will be cut out and composited into a sunlit green meadow website hero under a deep blue sky, shown 150-600 px tall.

[SPECIES] is one of these, one image each (file prefix: text):
- cosmos: wild pink cosmos flower (Cosmos bipinnatus): eight broad notched petals in soft pink #F09AC0 deepening to magenta #D9488E near the golden-yellow centre #E2A81C. The bloom is turned three-quarters to the left and tilted gently upward, so the face is seen at an angle, not straight on. It sits on a long, thin, gently curving green stem (#4E8A2E) with three fine feathery thread-like cosmos leaves along it and one small closed bud on a short side stalk.
- wcosmos: white cosmos flower (Cosmos bipinnatus 'Purity'): eight broad notched pure white petals #F8F6F2 with faint pink blush at the base and a golden-yellow centre #E2A81C. The bloom faces to the right and is tilted back, seen at a steep three-quarter angle, not straight on. It sits on a long, thin, gently curving green stem (#4E8A2E) with three fine feathery thread-like cosmos leaves along it.
- daisy: wild oxeye daisy (Leucanthemum vulgare): bright white petals #F7F7F2 around a domed golden-yellow centre #E9B81E. The bloom is seen in near side profile, facing to the right and tilted slightly up, so the petals read as a shallow saucer from the side, not a flat front view. It sits on a long, thin, slightly wavy green stem (#4E8A2E) with three narrow toothed leaves along the lower and middle stem.
- poppy: wild red corn poppy (Papaver rhoeas): four silky crumpled scarlet petals #D8231C with a dark centre and black stamens, the cup-shaped bloom turned three-quarters to the right and tilted up. It sits on a long, thin, finely hairy, gently curving green stem (#5A8F36) with two deeply lobed poppy leaves low on the stem and one small nodding hairy bud on a short side stalk.
- calpoppy: California poppy (Eschscholzia californica): four satiny cup-shaped petals in bright orange #F28A12 deepening to deep orange #E25F0A at the base, the cup turned three-quarters to the left and tilted up. It sits on a long, thin, smooth blue-green stem (#6F9C62) with feathery finely divided blue-green leaves low on the stem and one slender closed pointed bud on a side stalk.
- rudbeckia: black-eyed Susan (Rudbeckia hirta): golden-orange petals #F2A516 slightly drooping around a dark chocolate-brown domed cone #3A2413. The bloom is seen from a low side angle, facing to the left and tilted up, so the cone and drooping petals read in three quarter profile. It sits on a long, thin, slightly bristly, gently curving green stem (#4E8A2E) with three narrow hairy lance-shaped leaves along it.
- buttercup: meadow buttercup (Ranunculus acris): five glossy rounded butter-yellow petals #F5C912 forming a shallow shiny cup, facing up and turned slightly to the right. It sits on a long, very thin, gently curving green stem (#4E8A2E) with two deeply cut palmate buttercup leaves along it.
- echinacea: purple coneflower (Echinacea purpurea): long reflexed rose-purple petals #C8579A hanging slightly down from a spiky copper-orange cone #B5541C. The bloom is seen in side profile facing to the left. It sits on a long, thin, sturdy, gently curving green stem (#4E8A2E) with three long narrow lance-shaped leaves along it.
- cornflower: wild blue cornflower (Centaurea cyanus): a ruffled ring of frilly cobalt-blue florets #2F5FD0 with a violet-blue centre #4B3FA8, the bloom turned three-quarters to the right and tilted up. It sits on a long, thin, slightly wavy grey-green stem (#6A9A52) with three long narrow lance-shaped grey-green leaves along it.
- bell: wild bellflower (Campanula patula): one open, upward-facing, five-pointed violet bell #7B5CD6 with paler lilac inside #B7A2F0, seen from the side and tilted slightly toward the viewer so the inside of the bell is visible. It sits at the top of a long, very thin, gently curving green stem (#4E8A2E) with three small narrow leaves along it.
- aster: purple aster (Michaelmas daisy, Symphyotrichum): a ring of many thin lavender-violet ray petals #8F6AD8 around a small golden-yellow centre #E4B42A, the bloom turned three-quarters to the left and tilted slightly up. It sits on a long, thin, gently curving green stem (#4E8A2E) with three narrow lance-shaped leaves along it.
- scabious: field scabious (Knautia arvensis): a domed pincushion flower head of soft lilac-mauve florets #A58BD0 with pale pink-white stamens, seen in three-quarter view facing right and tilted up. It sits on a long, thin, slightly hairy, gently curving green stem (#4E8A2E) with two pairs of narrow lobed leaves along it.
```

#### meadow/grass1_stem.webp (659×1000, WebP with alpha)
A bendable grass tuft with seed heads (no head sprite), generated at 1024×1536 on transparency with the cosmos image as reference, cropped and scaled to 1000 px tall.

```text
Photorealistic botanical cut-out of ONE single tuft of tall wild meadow grass: eight to ten long, thin, tapering grass blades in fresh green #5E9E34 to yellow-green #8DBA45, gently arching outward and curving in different directions, plus two slender grass seed heads on fine stalks, all rising from one narrow base at the bottom centre of the frame. Shown full length from the base at the very bottom of the frame to the blade tips, filling almost the full height of the tall portrait frame. Bright natural summer daylight from the upper left, soft realistic shading, crisp macro photography, sharp focus. Isolated grass tuft only: no soil, no ground, no flowers, no cast shadow. No text, no labels, no logos, no watermark. It will be cut out and composited in the foreground of a sunlit meadow website hero.
```

#### meadow/grass2_stem.webp (661×1000, WebP with alpha)
A second bendable tuft of flat blades, made the same way.

```text
Photorealistic botanical cut-out of ONE single clump of tall meadow grass blades: six to eight long, thin, flat grass blades in deep green #3F7D26 to bright green #6FAE3A, some arching left and some right, one blade folded over near its tip, rising from one narrow base at the bottom centre of the frame. Shown full length from the base at the very bottom of the frame to the blade tips, filling almost the full height of the tall portrait frame. Bright natural summer daylight from the upper left, soft realistic shading, crisp macro photography, sharp focus. Isolated grass only: no soil, no ground, no flowers, no seed heads, no cast shadow. No text, no labels, no logos, no watermark. It will be cut out and composited in the foreground of a sunlit meadow website hero.
```

#### meadow/petal01.webp – petal12.webp (92–128 × 117–128, WebP with alpha)
One 1536×1024 transparent flat lay, split into twelve petals by connected components and scaled to 128 px on the long side: 01–03 pink cosmos, 04–06 white daisy, 07–08 red poppy, 09–10 orange California poppy, 11–12 gold black-eyed Susan. The page uses them as the falling, fluttering petals.

```text
Photorealistic flat lay of exactly twelve individual loose single flower petals, arranged in a loose 4 by 3 grid with wide empty space between them, none touching or overlapping, each petal fully inside the frame: three soft pink cosmos petals (#F09AC0 with magenta base), three white oxeye daisy petals (narrow, #F7F7F2), two silky crumpled scarlet poppy petals (#D8231C), two satiny orange California poppy petals (#F28A12), two golden-yellow black-eyed Susan petals (#F2A516). Each petal slightly curled with fine natural veins, lit by bright natural daylight from the upper left, crisp macro photography, sharp focus. No stems, no leaves, no whole flowers, no cast shadow. No text, no labels, no logos, no watermark. Each petal will be cut out and used as a fluttering falling petal in a website animation.
```
