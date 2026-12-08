## 10 · Bubble Rise
> A bath-oil bottle rises through sunlit water, breaks the surface with a splash and lands on a marble shelf as you scroll; touch a bubble and it pops.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that renders a scroll-driven product scene in plain WebGL2 with two passes, using three images and one video clip exported as WebP frames from assets/: assets/bottle.webp, assets/shelf.jpg and assets/water/w00.webp to w83.webp.

LOOK
- Brand "Ostra", product "Ostra Bath Oil" (sea fennel). One fixed full-screen canvas; DOM text on top.
- Fonts (Google Fonts): Cormorant Garamond 300/400/500 for display (no italics), Manrope 400/500/600 for text.
- Nav, fixed, 84px tall, 64px side padding: wordmark "Ostra" (Cormorant 500, 30px, +0.02em) on the left; links "Bath oils", "Rituals", "Journal", "Bag (0)" on the right (Manrope 500, 12.5px, +0.05em, 36px gap, opacity .82). The nav colour is a CSS variable that blends from #EEF8F8 to #13292D as the waterline passes from 26px to 70px from the top.
- Hero (left 72px, vertically centred, 500px wide, white #F1FAFA): h1 "Bath oil that comes up warm from the water" in Cormorant 300, 76px, line-height .98, -0.015em, one style throughout. Body (Manrope 14px/1.72, rgba(236,249,249,.84), max 336px): "Ostra is a bath oil of sea fennel, cedar and cold-pressed camellia. It blooms into a fine veil in warm water and leaves skin soft, never slick." Then a plain 12px line, 34px below: "Scroll down to bring the bottle up, or touch a bubble to pop it."
- Closing lockup (left 72px, top 22vh, 560px wide, ink #13292D): h1 "Ostra Bath Oil" (Cormorant 400, 78px, one style). Body (#4E5F62, 14px/1.7): "Bath oil with sea fennel, Atlas cedar and camellia seed. Four capfuls under warm running water." Row with 26px gaps: price "$42" (Cormorant 34px) with "100 ml" (Manrope 12px); button "Add to bag" (#0F4A53, hover #12606B, 3px radius, 15px 24px padding, 150px min width) that swaps to a check icon + "Added"; underlined text link "Ingredients".
- Palette: deep teal water from the clip, darkened at depth; cool grey plaster wall, white Carrara marble, amber glass. No borders, no pills, no tags.

ASSETS
- bottle.webp (592x2024, transparent): amber bath-oil bottle, blank paper label. At load it is drawn into a 2D canvas and the label is printed with the page fonts, centred at x=288: "OSTRA" (Cormorant 500 118px, 22px letter-spacing, y 1018), a 68x2 rule at y 1060, "Sea Fennel" (Cormorant 400 58px, y 1152), "BATH OIL" (Manrope 500 25px, 6px spacing, y 1252), "100 ML   3.4 FL OZ" (Manrope 400 22px, y 1296), ink rgba(24,40,42,.9). The canvas is the bottle texture (mipmapped).
- shelf.jpg (2880x1800): sunlit bathroom wall, floating marble shelf at 64.7% image height (top surface), empty gap centred at 67.5% width.
- water/w00-w83.webp (1280x720): 7 s of a static underwater clip at 12 fps, surface band at the top, sun rays from the upper left.

HOW IT RENDERS
- Canvas at min(devicePixelRatio, 2). Pass 1 renders into an RGBA8 framebuffer the size of the canvas; pass 2 blits it and draws instanced quads that sample it for refraction.
- Shared GLSL: waterline y(x) = uWater + s*(1.4 sin(0.012x/s + 1.6t) + 0.8 sin(0.029x/s - 2.2t) + 0.45 sin(0.067x/s + 3.3t)), s = viewportHeight/900, plus up to two splash ripples: A*s*e^(-1.4 tau)*sin(0.045 dx/s - 10 tau)*e^(-dx/(0.3W)), cut off behind a front moving at 0.7W per second. The same function exists in JS for hit tests.
- Caustic function: the classic 4-iteration "tileable water caustic" loop, result pow(c, 8).
- Scene shader: above the waterline sample shelf.jpg; add moving caustics reflected onto the wall, strength 0.30*e^(-d/0.15H), and a 10% contact shade right at the water. Below it sample two consecutive water frames and crossfade them (12 fps clip, fractional mix), multiply by mix(1, 0.80 - 0.26*depth, uDeep) for depth, then a dark meniscus line and a thin bright line 3px under the surface.
- Bottle pass (alpha blend): a quad rotated about its centre. Below the waterline: refraction wobble on both axes (uv.x += 0.005 sin + 0.0022 sin at two frequencies, uv.y += 0.0012 sin); absorption rgb * exp(-(0.90, 0.38, 0.34) * (0.22 + 0.80*d)) * 1.12 with d = depth below the surface (capped at 0.55), mixed 8-24% toward water colour #125766; two layers of caustics (scales 0.085H and 0.135H, drifting) at 0.5 strength, stronger on the sun side; a soft rim light from the surface found from the bottle's own alpha (alpha minus alpha 1% higher for the top edges, minus left/right neighbours for the sides), tinted #B3F0F2; and the bright parts of the water clip added on top (0.22) so the sun rays pass in front of it. A meniscus highlight follows the waterline across the glass. Just above the water the glass looks wet (vertical streaks, decaying with a 1.6 s time constant after the splash). Before it, a wall shadow (bottle alpha at mip level 4, 30%, offset 0.13h right, clipped above the shelf top) and an elliptical contact shadow (55%) once it is within 0.08H of the shelf.
- Layout as a function of scroll p: the clip is "cover" sized and zoomed 1.42x to 1.0x over p 0-0.40 (anchored at the bottom, so the surface descends into view); from p 0.40 to 0.80 everything slides down with easeInOutCubic until the waterline sits at 1.07H, just below the fold, so the final shelf scene has no water in it. The waterline sits 4.5% into the clip. shelf.jpg is drawn 1.7H tall, its gap centre at 65.5% of the width, its top at waterline - 1.482H, so the shelf top ends at about 69% of the screen.
- Bottle: centre x 0.63W, base 0.83H, height 0.62H underwater; between p 0.36 and 0.64 it rises to base 0.40H and shrinks to 0.355H (easeInOutCubic). From 0.64 to 0.84 it drops onto the shelf: easeInOutSine for 62%, then a hop 1 - 0.07|sin(2 pi v)|e^(-3.5v). Underwater it bobs 6px and sways about 2 degrees.
- Bubbles: 118 (70 on narrow screens), seeded (mulberry32). Radius (2.2 + 24 rnd^3)*(0.7 + 0.45 par) px, the first ten 11-21px. Speed min(320, 58 + 8.5r) px/s. y = mod(y0 - speed*t + par*rise(p), 1.3H) - 0.12H + slide, with rise(p) = 1.45H*easeSine(p/0.64), so the field streams down as the camera climbs. x drifts sinusoidally. Bubbles above the waterline are hidden; ones that just reached it draw a flattened ring on the surface.
- Bubble shader (air in water): minified upright image (sample at centre + n*R*1.9), a silver total-internal-reflection rim brighter on top, a dark edge, a specular dot at (-0.36,-0.44) and a faint caustic crescent below. Bubbles over 9px wobble (2nd and 3rd harmonic of the angle) and flatten by up to 12%.
- Bubbles with parallax under 0.9 sit behind the bottle: the instance shader samples the bottle alpha at its own pixel (same centre, size and rotation) and fades them where the glass covers them, and dims them slightly. The rest pass in front.
- Eighteen small bubbles cling to the glass (seeded points inside the bottle alpha, near the edges, off the label) and vanish above the water.
- Splash: crossing the surface with the bottle top fires 46 drops (vy 0.50-1.25 H/s, gravity 5.2 H/s^2, radius 2.8-12px) and a ripple of amplitude 9; the base crossing fires 18 drips and a ripple of 4.5. Drops refract an inverted image, are tinted toward #4D9EA8, have a dark rim and a highlight, and leave a small surface ring when they fall back.

INTERACTION
- Scroll (track 520vh) drives p with exponential smoothing (rate 5.5/s). Nav links scroll to p 0, 0.3 and 1.
- Pointer/touch: any visible bubble within r + 6px of the pointer pops: hidden until its next cycle, replaced by an expanding ring with seven micro droplets (0.42 s) that also refracts the scene.
- "Add to bag" increments "Bag (n)" and shows "Added" for 2.2 s. "Ingredients" scrolls to the top.

MOTION
- The water clip plays forward and backward (ping-pong) so it never jumps. The hero copy fades out over p 0.28-0.42 as the waterline comes down; the closing lockup fades in over p 0.82-0.95 as the bottle lands (opacity only, no slide). A CSS poster of the first water frame shows until WebGL paints; the bottle fades in over 0.45 s when loaded.

RECORDING MODE
- ?capture=1 adds is-capture, fixes the page height and shows #capCursor. window.__ready() is true once fonts, all frames, the bottle and the shelf are loaded and the timeline is precomputed; window.__seek(t) renders frame t purely from t.
- Scroll p(t) is a monotone cubic through (0,0) (0.3,0.012) (1.9,0.24) (2.9,0.47) (3.6,0.62) (4.6,0.82) (5.4,0.96) (6.0,1.0). The cursor hunts four larger bubbles at 0.62, 1.02, 1.42 and 1.84 s (pops are found by stepping 60 fps), rests during the rise, then moves to "Add to bag" at 5.95 s and clicks at 6.12 s. Splash times come from the same stepping, so they land near 3.1 and 3.5 s.

QUALITY BAR
- 60 fps at DPR 2. Bubbles must refract the real scene, the bottle must look submerged below the line and dry above it, and it must sit on the shelf with a shadow on the wall.
- No popping while assets stream, no text over the towel, no cartoon bubbles, no flat outlines.
- No italic words in headlines, no arrows, no interpunct separators, no numbered product names, no hint rules.
```

### Asset prompts

#### bottle.webp (592×2024, WebP with alpha)
The product. The page prints the label text onto it at load.

```text
Product photograph of a single bath-oil bottle, standing upright, perfectly frontal, eye-level camera, centred with generous padding, full bottle visible top to bottom. Tall slim cylindrical bottle of thick amber glass (#B8621B to #E39A3A where light passes through), filled to the shoulder with clear golden oil, rounded shoulders, heavy clear glass base about 1 cm thick, a short neck with a smooth matte stone-grey ceramic cap (#8E9296) with fine vertical ridges. A small rectangular matte cool-white paper label (#F2F3F1) wrapped around the middle third, completely blank. Soft large key light from upper left, crisp vertical specular highlight down the left side of the glass, subtle rim light on the right edge, light passing through the amber glass glows warm. Photoreal, premium skincare studio product shot, sharp focus everywhere. Isolated on a fully transparent background, no shadow, no reflection on the floor, no props. No text, no labels with writing, no logos, no numbers.
```

#### shelf.jpg (2880×1800, JPEG)
The bathroom wall and shelf above the water, where the bottle lands.

```text
Photoreal interior photograph, straight-on frontal elevation of a sunlit bathroom wall, wide 16:10 frame, camera level and square to the wall, no perspective tilt. The wall is smooth pale cool-grey lime plaster (#DCE0E2 to #EEF0F1). Warm morning sunlight comes from an unseen window at upper left and casts a large soft rectangle of light with the faint shadow of window mullions and a few leaves across the upper wall. At about 68 percent of the image height a long floating shelf of white Carrara marble with soft grey veining (#F4F5F5 with #9AA3A8 veins), 6 cm thick, runs from about 34 percent of the width all the way to the right edge; the left third of the wall above and below has no shelf and stays calm and empty. On the shelf: a neatly folded thick white waffle-cotton towel at about 42 percent width, a small matte white stoneware pot with a trailing pothos plant at about 86 percent width, and a clear empty gap on the shelf between 52 and 74 percent width with nothing in it. Below the shelf the wall continues as pale cool-grey plaster to the bottom edge, which is softly lit. Soft contact shadows under the towel and pot, gentle shadow under the shelf. Calm, minimal, airy, premium skincare brand photography. No bottles, no products, no text, no labels, no logos, no people, no mirrors.
```

#### water/w00.webp – w83.webp (1280×720, WebP, 84 frames)
The underwater video clip (first 7 s at 12 fps), crossfaded in the shader. Made with an image-to-video model from this start frame:

```text
Photoreal underwater photograph, side view through perfectly clear calm water, as if looking horizontally through the glass wall of a deep sunlit pool. Wide 16:9 frame, camera level, nothing in the water. The water surface seen from just below runs across the very top 10 percent of the frame as a bright, softly rippled silver-aqua band with total internal reflection. Warm sunlight from upper left enters through the surface and falls in soft slanted god rays down through the water, fading with depth. Colour goes from luminous aqua just under the surface (#7FD0D2) through clear teal (#2A8C98) to deep blue-green at the bottom (#0A3B47). Fine suspended specks catch the light here and there, very sparse. Large empty open water in the middle of the frame. No bubbles, no fish, no people, no floor, no walls, no objects, no text, no logos. Clean, calm, premium, natural colour, soft depth haze.
```

Video clip prompt (8 s, 16:9, start frame above):

```text
Locked-off static camera, no camera movement at all. Calm clear underwater view through the side of a sunlit pool. The water surface at the top of the frame ripples gently and continuously, its bright silver reflections sliding slowly. The slanted sunbeams from the upper left shimmer and sway softly as the surface moves, with gentle moving caustic flicker inside the rays. A few tiny specks drift very slowly upward. Slow, serene, natural real-time motion, no bubbles, no fish, no objects, nothing enters the frame. No sound.
```
