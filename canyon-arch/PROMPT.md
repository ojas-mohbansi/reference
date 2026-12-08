## 09 · Ossia
> A desert retreat page where scrolling walks you through three sandstone arches, from golden hour into blue hour, until a hidden oasis opens up. The cursor carries heat shimmer and a soft light.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for "Ossia", a twelve-room desert retreat, using three.js 0.170.0 from a CDN as an ES module (https://unpkg.com/three@0.170.0/build/three.module.js). It loads from assets/: arch1.webp, arch2.webp, arch3.webp, oasis.webp (keyed images with alpha), sand.jpg (tiling texture), poster.jpg (first paint) and flight/f000.webp to flight/f189.webp (190 frames of a video clip). Scrolling walks the visitor through a red-rock canyon: the two rest views (the canyon mouth and the spring) are a layered 3D scene, and the walk between them scrubs the video frames.

LOOK
- Full-bleed canvas, no page scroll (html/body overflow hidden), background #2A140E. poster.jpg sits behind the canvas as a cover background and fades out (0.6 s) once WebGL draws.
- Two gradient shades over the canvas: top rgba(20,8,5,.38) to transparent at 18 %; bottom rgba(16,8,8,.55) to .18 at 26 % to transparent at 44 %.
- Header, padding 30px 48px: brand "Ossia" in Newsreader 500 27px (letter-spacing -.01em) left; nav right, Hanken Grotesk 13.5px, gap 34px, rgba(255,247,239,.74): "The walk in", "Rooms", "Table", and "Reserve" in #FFF7EF with a 1px rgba(255,247,239,.5) underline.
- Headline block bottom-left (left 48px, bottom 52px, width min(760px, 62vw)). Five stacked scenes, one per depth. Each has a Newsreader 400 h1 (optical size 72, clamp(40px, 4.3vw, 70px), line-height 1.04, letter-spacing -.02em, max-width 13.5em, text-wrap balance, colour #FFF7EF, one roman style throughout, no italics) and a 15px/1.55 Hanken paragraph at 80 % opacity, max-width 430px. Headlines are plain full sentences:
  1. "A twelve-room retreat at the far end of a red-rock canyon." / "You reach Ossia on foot, through three sandstone arches and two and a half kilometres of sand."
  2. "The first arch catches the last of the sun." / "Walk in at golden hour. The sandstone glows for about forty minutes before it starts to give the heat back."
  3. "Past the second arch the canyon narrows to a slot." / "The wind-carved walls keep it ten degrees cooler, and you mostly hear your own footsteps."
  4. "By the last arch the light has turned blue." / "It opens at dusk, and you can smell wet stone and palm fronds before you see them."
  5. "The walk ends at a spring-fed pool with the lodge beside it." / "Fan palms, twelve rooms of rammed earth and glass, and no phone signal." plus a plain text link "Reserve a night" (14.5px, weight 500) with a 1px underline that brightens from 45 % to full on hover. No arrows, no separators, no badges.
- Bottom-right meta, 12.5px, 62 % opacity: a place label ("Canyon mouth", "First arch", "The slot", "Last arch", "The spring") and "X.X km walked in" (0.0 to 2.4 km with the walk). A 1px x 120px hairline track at the right edge, vertically centred, fills top-down with progress.
- No pills, tags, step numbers or boxes. Grain and a soft vignette finish the frame.

ASSETS
- arch1/arch2/arch3/oasis.webp: 3072x1920 photographs generated on flat chroma green, keyed to alpha in Python (green dominance g - max(r,b), soft ramp 0.08 to 0.38, 3px min-filter, 1.2px blur, despill g = min(g, max(r,b)*1.02+0.01)). Arch openings measured from the alpha (centre in image fractions): arch1 (0.490, 0.578), arch2 (0.527, 0.560), arch3 (0.451, 0.573).
- sand.jpg: 1024x1024 seamless ripple sand.
- flight/: 190 WebP frames, 1280x720, of an 8 s forward flight whose start frame is the page's own canyon-mouth render and whose end frame is its own spring render.

HOW IT RENDERS
- Renderer: antialias off, DPR min(devicePixelRatio, 2), sRGB output. The scene draws into a 4x MSAA render target, then a fullscreen post pass draws to the screen.
- Camera: perspective, vertical FOV 50 (widened up to 1.5x on screens narrower than 1.45:1).
- Sky: a screen-space quad at depth .9999, gradient from horizon to top, plus a sun glow exp(-r*3.2)*.55 + exp(-r*14)*.5 that moves from (0.10, 0.42) to (0.30, 0.30). Golden hour: top #7FA3CF, horizon #FFD3A0, sun #FFE2B8. Blue hour: top #1B2850, horizon #B98AA0, sun #8FA6D8.
- Image planes at measured depths, 16:10 each, the row "vg" sitting on the sand at y = 0: arch1 z 0, height 10, vg .866; arch2 z -15.3, height 18.5, vg .874; arch3 z -38.3, height 29, vg .834; oasis z -72.8, height 42, vg .975. Each plane's own sand runs 0.09 of its height under the 3D ground and fades into it. Sizes grow with depth so each arch fills the previous opening (from the canyon mouth you see arch two inside arch one, the slot beyond and the lodge far away). Planes are mirror-extended past their edges (MirroredRepeatWrapping, 22 % each side, 25 % on top for arch2/arch3, 25 % below for the oasis) with 0.06 feathered edges so no card edge ever shows.
- Plane shader: depth of field by mip bias, bias = clamp(log2(3.2 / distance) * 1.6, 0, 6); colour * tint * exposure, 14 % desaturated; exponential fog toward a haze colour (density .012 to .008, stronger near the sand); alpha fades out within 0.25 to 2.4 units of the lens. Warm tint #FFF8F0, cool #B8C2E4; haze #E8B58A to #6A7299. The oasis gets exposure 1.2 to 1.9 and a small blue lift.
- Ground: a 160x200 plane at y = 0, sand.jpg sampled twice (scale .16 and .037), large fbm dune shading, tiny contact darkening in front of each arch base, darker wet sand from z -52 to -70, fading out by z -70 so the pool image takes over.
- Haze sheets: four 60x16 fbm planes at z -7, -27, -50, -64, drifting at .035/s.
- Dust: 1100 seeded points (x ±13, y up to 12, a 84-unit z range), additive, size uPx*.012*rand/distance clamped .6 to 9 px, twinkle, drifting sideways; colour #FFD7A0 to #BFD0FF. During the walk their z is offset by s*16 and wrapped around the camera, so motes stream past the lens.
- The flight: progress s runs 0 to 4. Frame index = s/4 * 189; the two neighbouring frames are uploaded to two textures (only when they change) and cross-faded by the fraction. A screen-space quad draws them cover-fitted over the 3D scene with opacity smoothstep(0, .14, s) * (1 - smoothstep(3.86, 4, s)), so s = 0 and s = 4 show the sharp 3D views and everything between is the clip; dust renders on top. Frames load coarse to fine (every 16th, 8th, 4th, 2nd, then all, six at a time); a missing frame falls back to the nearest loaded one, and with no frames the 3D scene flies the whole path itself along a Catmull-Rom spline through the three opening centres.
- Post pass: heat shimmer offsets the UV by two fbm samples of vec2(x*46, y*13 - t*2.6), amplitude heat * (exp(-9 r^2) * .0065 around the cursor + .0016 on the lower half), heat 1.0 at golden hour down to .18 at blue hour. A cursor light adds exp(-5 r^2)*.55 + exp(-40 r^2)*.25 in #FFB466 (warm) to #9FB4FF (cool), strength .32 to .22. Vignette 1 - |v|^2*.55, grain ±.014.

INTERACTION
- Wheel/trackpad: target += delta * .0022 (clamped 0 to 4). Touch drag: .006 per px. Arrow/Page keys and Space step to the next or previous whole stop.
- Pointer: drives the heat shimmer and light (eased at rate 9/s) and a small 3D parallax at the rest views (camera ±.55 x, ±.32 y, eased at 4/s, damped while moving fast).
- Links prevent default (demo page).

MOTION
- The walk is a critically damped spring toward the target, k = 9, zeta = 1, fixed 1/60 s steps.
- Warmth k = smoothstep(.35, 3.7, s) drives sky, tint, haze, dust colour, heat amount and cursor light.
- Headline i is at full opacity at s = i and fades out between .2 and .5 away, sliding 12px; the first fades out from .18 to .5, the last fades in from -.5 to -.12.

RECORDING MODE (?capture=1)
- Adds body.is-capture and shows a scripted cursor #capCursor. window.__ready() turns true once fonts, images and all 190 frames are decoded; window.__seek(t) is a pure function of t: the state is re-simulated from frame 0 in 1/60 s steps and cached.
- 7.0 s timeline: cursor glides in over the sand (0 to .7 s); scroll target ramps 0 to 4 with small holds at each arch (keys at .75, 1.05, 1.95, 2.35, 3.05, 3.45, 4.15, 4.45 and 5.15 s); the cursor dips with each scroll nudge, drifts over the pool, then moves to "Reserve a night" at 6.55 s, whose underline brightens from 6.35 to 6.75 s.

QUALITY BAR
- 60 fps at DPR 2 on a laptop; first paint is the poster, never an empty screen.
- No visible card edges, hard ground seams or popping at any scroll position; the clip hands over to the sharp 3D views without a jump.
- Rock, sand and water read as photographs with one light direction (sun from the left), warm to cool as you go deeper.
- Type stays calm and readable over the image; nothing overlaps the nav or the meta.
```

### Asset prompts

#### arch1.webp, arch2.webp, arch3.webp (3072×1920, WebP with alpha)
The three arch layers. Generated on chroma green, keyed to alpha; each is a depth plane the walk passes through.

```text
Shared part for all three:
Photoreal landscape photograph, shot on a full-frame camera, 35mm lens, eye level about 1.7 m above the sand, straight-on frontal view, no tilt, perfectly level horizon. Golden hour: low warm sun from the LEFT side of frame, raking across the rock, long soft shadows falling to the right, warm bounce light in shadows. Materials: banded Navajo-style red sandstone with cross-bedding, desert varnish streaks, wind-polished curves, fine grain visible at full resolution; pale apricot sand with ripples; a few sparse dry sagebrush and rabbitbrush tufts. Palette: rock #B4532A #8E3B1F #D9824A, shadows #4A2016, sand #E3B48A. IMPORTANT KEYING RULE: every pixel where open sky would be visible, including the sky seen through the arch opening and above the rock, must be replaced by a perfectly flat uniform pure chroma green #00FF00 with no gradient, no clouds, no haze, no glow, crisp clean rock edges against the green. No people, no animals, no buildings, no text, no labels, no logos, no watermark.

arch1: A single massive natural sandstone arch fills the frame like a gateway. The rock arch spans the full width: thick legs run off both the left and right edges of the frame and the rock rises to about 12 percent from the top edge, with the top of the arch span sitting at about 14 percent from the top so only a thin strip of keyed sky shows above the span in the middle. The opening is a broad rounded parabola centred horizontally, spanning from about 30 percent to 70 percent of the width and from about 24 percent down to the sand at 86 percent of the height. Through the opening there is ONLY flat chroma green (nothing behind the arch: no distant rocks, no ground beyond the arch line - the sand floor ends in a clean straight edge at the base of the opening). Sand floor in the bottom 14 percent in front of the arch with ripples and two small sage tufts.

arch2: A tall narrow sandstone arch inside a slot canyon: two smooth curving red rock canyon walls fill the left and right thirds of the frame and continue off the frame edges, joined overhead by a thick rock bridge that runs off the top edge. The opening is a tall pointed lancet-like gothic shape centred slightly right of centre (centre at 54 percent of the width), spanning from about 36 percent to 72 percent of the width and from about 18 percent from the top down to the sand at 88 percent. Wind-sculpted flowing striations sweep around the opening. Light: low warm golden sun from the left grazes the right wall, the left wall is in warm reflected shade. Through the opening there is ONLY flat chroma green (nothing behind the arch, the sand floor ends with a clean straight edge at the base of the opening).

arch3: A deep rock tunnel mouth: a wide low elliptical window carved through a massive shaded sandstone wall that fills the entire frame on all four edges (rock everywhere except the opening). The opening is a smooth wide ellipse centred at 47 percent of the width, spanning from about 24 percent to 70 percent of the width and from about 28 percent to 84 percent of the height, with a smooth rounded polished rim and a soft inner thickness visible on its left side. The wall is in late dusk shade, cooler light: shadowed rock #6E2E1C #4B2117 with a faint pink-violet sky bounce from above and a thin warm rim light catching the right edge of the opening. A shallow sandy floor inside the bottom of the opening. Through the opening there is ONLY flat chroma green.
```

#### oasis.webp (3072×1920, WebP with alpha)
The spring at the end of the walk; its sky is keyed out so the shader sky shows through.

```text
A hidden green oasis at the end of a red-rock box canyon at BLUE HOUR: the sun has set, cool even twilight light, rock walls deep rust and plum #5A2A22 #3C1F22 rising on the left and right edges of the frame. In the middle a perfectly still spring-fed pool of dark water reflects the rock walls and palms like a mirror, filling the lower third. On the far bank: a cluster of tall fan palms and a few soft green cottonwoods #4F7A58 #2F5640, reeds at the water edge, and a small low modern retreat lodge of rammed-earth walls and large glass, six warm amber-lit windows #FFB46A, a flat roof, built low and calm into the base of the far wall, its warm lights reflected in the pool. Composition: pool centred, lodge slightly right of centre at about 58 percent height, palms frame it. The open sky between the canyon rims fills the top 30 percent of the frame. Photoreal landscape photograph, full-frame camera, 35mm lens, eye level, level horizon. Every pixel of open sky must be a perfectly flat uniform pure chroma green #00FF00 with crisp edges. No people, no animals, no text, no labels, no logos, no watermark.
```

#### sand.jpg (1024×1024, JPEG)
Tiling ground texture under the arches (generated at 2048, downscaled and blended with a half-offset copy so the edges tile).

```text
Seamless tileable texture, straight top-down orthographic view of fine desert sand with soft parallel wind ripples running diagonally, ripple spacing about 6 percent of the image width, a few tiny darker grains and pebbles, no footprints, no plants, no shadows from objects. Even flat neutral daylight with only the subtle ripple relief shading. Colour: pale apricot sand #D9A577 with slightly darker troughs #B9814F. Edges must tile seamlessly in both directions. No text, no labels, no logos.
```

#### flight/f000–f189.webp (1280×720, WebP, 190 frames)
The walk between the two rest views, scrubbed by scroll. Made with an image-to-video model in start-and-end-frame mode, 16:9, 8 s; start frame: a screenshot of the page's canyon-mouth view (UI hidden); end frame: a screenshot of the page's spring view (UI hidden). Exported frame by frame.

```text
One continuous smooth forward camera glide at walking height, no cuts: the camera moves straight ahead through the huge red sandstone arch, then through a second taller slot-canyon arch and a third dark elliptical rock window, each arch framing the next, real parallax between the rock layers, warm dust and haze drifting in the air. The golden-hour light slowly cools to blue hour as the camera goes deeper. The camera emerges from the last arch and settles gently on the hidden oasis: a perfectly still spring pool reflecting a low lodge with warm lit windows, fan palms barely moving. Photoreal, steady gimbal motion, no people, no text.
```

#### poster.jpg (1440×900, JPEG)
A screenshot of the page's own canyon-mouth view with the UI hidden, shown before WebGL draws. No prompt.
