## 01 · Strata Pour
> A layered iced coffee builds itself in a tall glass as you scroll, one filmed pour at a time, and tips on its foot when you hover it while the layers stay level.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework, one 2D canvas) for an invented coffee bar called "Halden" that sells one drink, "The Strata". It loads five photographs of the same glass (assets/s0.webp, s2.webp, s4.webp, s6.webp, s7.webp) and four pour clips shipped as WebP frame sequences (assets/pour/t1..t4/000.webp...). Scrolling scrubs the pours; hovering the glass tilts it.

LOOK
- Full-bleed dark studio photograph: one tall, clear highball glass, side-on, dead centre, on a deep slate blue-grey cove (#12161B, soft cool glow pool upper left). The page background is #12161B.
- All photographs are 1920x1080 in "image space" and drawn with object-fit cover: scale C = max(W/1920, H/1080), centred. Every coordinate below is in image space. Glass: outer walls x 793..1127, rim y 198, foot y 958, axis x 960; inside of the glass x 810..1110, floor y 858.
- Header 32px from the top, side padding 6vw: "Halden" in Fraunces 500 (opsz 48) 26px on the left; nav on the right in Hanken Grotesk 13.5px at 60% white: "Drinks", "Beans", "Visit", and "Order ahead" in full white with a 1px underline at 40% white.
- Left column (left 6vw, vertically centred, max 420px): the headline "The Strata" in Fraunces 400 (opsz 144), one upright style, clamp(56px, 6.6vw, 104px), line-height .92, letter-spacing -.025em. Body in Hanken Grotesk 15px/1.6 at 62% white, max 33ch: "An iced coffee poured in five layers, heaviest first and never stirred: burnt caramel, oat milk, eighteen-hour cold brew, brown-sugar cream and cold foam. Every sip goes through all five." Then "€ 6.40" (Hanken Grotesk 500 16px, tabular figures) and an "Order for pickup" text link with a 1px underline.
- Footer 30px from the bottom at 46% white: left "Scroll to pour. Hover the glass to tilt it." (fades to 45% once pouring starts), right "Halden Coffee Bar, Hafenkante 12".
- Text #EEF0F2. No boxes, pills, badges, step numbers, arrows, italics, separator dots or glow orbs.
- Hairline labels to the right of the glass, one per layer. Each is a 3px white dot on the right wall, a 1px line at 34% white running to a column 150 image-px right of the glass, then the name in Hanken Grotesk 500 14.5px and a detail line in Hanken Grotesk 12.5px at 52% white. Layers, as (band centre y, text):
  815 "Burnt caramel" / "20 ml with sea salt"
  705 "Oat milk" / "90 ml, poured cold"
  556 "Cold brew over clear ice" / "80 ml, steeped 18 hours"
  428 "Brown-sugar cream" / "30 ml, whipped to ribbon"
  342 "Cold foam" / "40 ml of aerated oat milk"
  the garnish label anchors at the tip of the stick (1146, 128): "Cassia quill" / "split by hand".

ASSETS
- s0.webp, s2.webp, s4.webp, s6.webp, s7.webp, each 3200x1800: the five settled states, pixel-registered: empty; caramel + oat milk; + ice and cold brew; + cream and foam; + cinnamon quill. See the asset prompts.
- pour/t1 (84 frames), t2 (64), t3 (56), t4 (34), each 520x720 WebP: video clips of each pour cropped to the glass column. Every sequence starts on its start photograph and its last 9 frames dissolve into the next photograph. They are drawn at image rect x 570, y 0, 780x1080.

HOW IT RENDERS
- One canvas, devicePixelRatio capped at 2. Each frame: fill #12161B, draw the current photograph covered.
- Progress P runs 0..4. Pour k plays while P goes from k to k+1, and the page rests on a sharp photograph at every whole number (s0, s2, s4, s6, s7). Inside pour k, u = P - k picks frame f = u * (n - 1). It draws frame floor(f) and blends the next one by the fraction, so scrubbing is smooth at 60 fps. Video alpha is smoothstep(0, 0.025, u).
- Glass layer: while pouring or tilted, paint an offscreen canvas covering image rect x 600, y 40, 720x1040: the photograph, then the pour frames. Feather its left, right and top edges over 60 image-px with two gradient masks (destination-in), so it melts into the photograph underneath.
- Tilt: draw that layer rotated by angle a around the corner of the foot that stays down: (1121, 958) when leaning right, (799, 958) when leaning left.
- Level liquid: inside the rotated frame, clip to the inside of the glass from (liquid top - 74) down to the floor. Redraw the liquid in 2-image-px columns, each shifted vertically by dy = -tan(a - phi) * (x - 960), so every interface stays level in the world. The bottom (caramel) layer is stretched instead of shifted, so it still meets the floor and becomes a wedge. The 48 px above the surface are drawn in four 12px bands with dy scaled 1/8, 3/8, 5/8, 7/8, so there is no seam. Liquid top / caramel line per state: s2 645/780, s4 465/775, s6 and s7 295/760, interpolated through each pour.
- Page tint: after each layer settles, the backdrop takes its colour. Use a full-screen fill with globalCompositeOperation "color" at alpha 0.28, with a horizontal gradient that drops to 12% over the glass, ramping across 170px on each side. No extra glow: the light comes from the photograph. Tints: caramel #C46A24, milk #B8B4AC, cold brew #8A4218, cream #B98656, foam #8EA2B6 (cool, and it stays for the final state).
- Labels are HTML, placed from image space through the same tilt rotation and cover transform. Their wall anchor moves with the level slope.
- First paint: a CSS cover background of s0.webp (preloaded) shows before JS, then the canvas draws s0. The other stills load next, then all frames.

INTERACTION
- Scroll: the page is 100vh + 4 x 90vh tall and the stage is position: fixed. The scroll target is Pt = scrollY / (0.9 * innerHeight). P chases it at 0.75 per second forward (a pour plays at its natural pace however fast you scroll) and 1.6 per second back (it drains).
- Hover: if the pointer is inside the glass box (x 773..1147, y 110..968), the target tilt is sign(n) * |n|^0.7 * 4.2 degrees, with n = (pointer x - glass centre) / half width. The glass leans toward the pointer. Leaving it sets the target back to 0. Touch works the same while a finger is down.

MOTION
- Tilt spring: a'' = 70 (target - a) - 2 * 0.62 * sqrt(70) * a'.
- Slosh: the liquid's world angle phi is a damped pendulum driven by the glass: phi'' = -w^2 phi - 2 * 0.12 * w * phi' + 1.15 * a'', with w = 2 pi * 1.25. The layers lag, overshoot and rock back as the glass tips. Fixed 1/60 s steps.
- Labels reveal with smoothstep(p - 0.04, p + 0.12) of P, where p is the point the layer settles: caramel 0.42, milk 0.96, cold brew 1.95, cream 2.93, foam 2.97, quill 3.62. The line scales from its left end (ease-out cubic) and the text slides in from -10px.
- The live loop repaints only when P, the tilt or the slosh changed.

RECORDING MODE
- ?capture=1 adds body.is-capture, shows a scripted arrow cursor #capCursor, and exposes window.__ready() (true once every image is decoded) and window.__seek(t). __seek simulates from t = 0 in 1/60 s steps (cached), sets window.scrollTo to match, and draws.
- 7 s timeline. P keyframes: 0 until 0.12 s, then 1 at 1.8, 2 at 2.92 (rest until 3.12), 3 at 4.3, 4 at 5.05. Each pour eases in over its first 12%, then runs steadily.
- The cursor rests near the right at (80%, 70%) with small press pulses at each "scroll notch". At 5.05 to 5.55 s it moves onto the right side of the glass (the glass leans right), at 6.3 s to the left side (it rocks left and the layers slosh), then it leaves to the lower left by 7.0 s and the glass settles back.

QUALITY BAR
- 60 fps at DPR 2. No canvas work while idle.
- Resting states are the sharp photographs. The soft 720p pour frames appear only during motion and dissolve into the next sharp state.
- No visible seam at the edge of the tilting layer or at the liquid surface. The layers are level whenever the glass is still.
- Labels never overlap; the copy stays clear of the glass at 1440x900. On narrow screens the body copy hides and labels lose their detail line.
- Photographic glass, liquid and ice only. No drawn or vector stand-ins.
```

### Asset prompts

#### s0.webp (3200×1800, WebP)
The empty glass: frame 0, and the start frame of the first pour.

```text
Low-key dark studio product photograph, 16:9, the whole frame is DARK: deep slate blue-grey backdrop (#12161B, corners #0A0D11), never white. One tall, empty, perfectly clear highball glass seen exactly side-on (camera at the glass's mid height, tilted down about 4 degrees so the rim reads as a very thin ellipse), standing alone in the exact horizontal centre of the frame. Slim, straight-sided, very slight taper (wider at the rim), thin walls, smoothly rounded rim, a thick heavy perfectly clear solid base about one eighth of its height. The glass fills about 66% of the frame height; its base sits at 86% down the frame; plenty of empty dark space above the rim. It stands on a dark matte slate surface (#1A1F26) that curves softly into the backdrop. Lighting: one large soft light behind and upper left makes a gentle cool-grey glow pool on the backdrop behind the glass (centre about #2A3038) and bright thin rim lines along both glass edges; two tall narrow strip softboxes left and right make long crisp vertical white reflections on the glass walls; clean dark contact shadow under the base and a faint bright refraction caustic on the floor just in front of the base. Real glass: refraction of the backdrop through the walls and the heavy base, crisp edges. Extremely sharp, high-end commercial drinks photography, 85 mm lens, no props, no liquid, no ice, no straw, no text, no labels, no logos.
```

#### s2.webp, s4.webp, s6.webp, s7.webp (3200×1800, WebP)
The four filled states, each made as an edit of s0 so they stay pixel-registered. Every variant uses the same prompt with a growing list of contents.

```text
Edit the reference photograph. Keep EVERYTHING identical: same camera, same framing, same glass shape, size and position (pixel-registered), same dark slate backdrop, same lighting, glow pool, reflections, floor, shadow. Only add contents inside the glass. Photoreal high-end drinks photography, crisp, no text, no labels, no logos, no hands, nothing outside the glass changes. Heights are measured as a fraction of the glass's inner height, from the top of the thick clear base up to the rim. Contents: {CONTENTS}. The surface above the top layer is perfectly level with a soft thin meniscus against the glass. The glass above the liquid stays empty and clear.

Content pieces, in order:
A: a bottom layer of glossy translucent amber burnt-caramel syrup (#B8641F, glowing orange where light passes through, deep #5A240A in the middle) from 0% to 12%
B: above it a clean band of opaque cold oat milk (#EFE9DF, soft cool white) from 12% to 36%, with a crisp, slightly soft horizontal boundary to the caramel
C: above it a band of dark translucent cold brew coffee (#2A140A, reddish amber glow at the glass edges) from 36% to 60%, a crisp horizontal boundary with the milk
D: three large clear hand-cut ice cubes with slightly rounded edges inside the cold brew band, pressed against the front of the glass, stacked loosely and slightly rotated, the top cube just breaking the surface; the liquid is seen through the clear ice as a paler, refracted tone with bright crisp ice edges
E: above it a band of smooth brown-sugar cream (#C8946A, semi-opaque, silky) from 60% to 72%
F: topped by a band of dense white cold foam (#F5F2EE) from 72% to 85% with fine micro-bubbles visible against the glass and a soft domed top; the ice cubes now sit under the cream, still visible through the glass in the cold brew band
G: one long cinnamon quill (rolled cassia bark, warm reddish brown, curled layered ends) resting diagonally in the drink, lower end in the foam, upper end leaning to the right and sticking out above the rim by about 15% of the glass height

s2 = A; B. Nothing else, the glass above 36% is empty
s4 = A; B; C; D. Nothing above 60%
s6 = A; B; C; D; E; F
s7 = A; B; C; D; E; F; G
```

#### pour/t1 … pour/t4 (520×720 WebP frame sequences, 84 / 64 / 56 / 34 frames)
Four video clips, each bridging two photographs. Made with an image-to-video model in start-frame + end-frame mode (16:9, 720p, 8 s). Each was cropped to the glass column (x 380–900 of 1280), resampled to the frame count, and its last 9 frames dissolve into the end photograph. Used source ranges: t1 0–7.2 s; t2 1.0–2.3 s and 4.55–7.3 s joined by a 0.3 s crossfade; t3 0.8–4.6 s; t4 0.6–2.25 s.

```text
t1 (start frame s0, end frame s2): Locked-off static camera, the glass and lighting never move. A thin glossy stream of amber caramel syrup pours straight down from above the frame into the centre of the empty glass, splashes gently and settles as a level bottom layer, then the stream stops and its tail falls in. Next a smooth stream of cold white oat milk pours straight down from above, splashes softly and settles on top of the caramel as a separate white layer with a clean horizontal boundary. For the last second everything is completely still. Realistic fluid physics, high-end drinks commercial, slight slow motion, no hands, no bottles or jugs visible, no camera movement, no text.

t2 (start frame s2, end frame s4): Locked-off static camera, the glass and lighting never move. Three large clear ice cubes drop one after another from above the frame into the glass, plunge into the white milk layer with a small splash, then bob up and settle against the front of the glass. Then a thin stream of dark cold brew coffee pours straight down from above, splashes gently, briefly swirls into the milk in soft dark clouds, and settles as a separate dark amber layer on top of the milk with a crisp horizontal boundary, the ice cubes resting in it. The stream stops and falls in. For the last second everything is completely still. Realistic fluid physics, high-end drinks commercial, slight slow motion, no hands, no jugs visible, no camera movement, no text.

t3 (start frame s4, end frame s6): Locked-off static camera, the glass and lighting never move. A smooth stream of silky brown-sugar cream pours straight down from above the frame onto the cold brew, splashes softly, sends a few light-brown clouds down into the coffee, and settles as a level tan layer on top. The stream stops. Then a thick ribbon of dense white cold foam pours down from above, folds onto the cream and settles into a soft white domed foam layer with fine micro-bubbles against the glass. The ice cubes stay in place in the coffee. For the last second everything is completely still. Realistic fluid physics, high-end drinks commercial, slight slow motion, no hands, no jugs visible, no camera movement, no text.

t4 (start frame s6, end frame s7): Locked-off static camera, the glass, drink and lighting never move. A single long cinnamon quill falls from above the frame, tumbles once, drops into the white foam with a tiny soft puff, rocks gently and comes to rest leaning diagonally against the rim, its upper end sticking out to the right. The foam settles. For the last two seconds everything is completely still. Realistic physics, high-end drinks commercial, slight slow motion, no hands, no camera movement, no text.
```
