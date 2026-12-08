## 01 · Caldera
> A sunlit mossy highland with a frosted glass emblem in the sky; scroll and the camera tips nose-down into a rift, dives a fern-lined basalt chasm, passes a misty stone arch and levels out in an emerald tunnel where a quiet glass card waits.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) titled "Caldera · Geothermal data vaults beneath the highlands": a scroll-driven camera plunge through three photographs projected into 3D. Use three.js 0.170 as an ES module through an import map ("three": https://unpkg.com/three@0.170.0/build/three.module.js, "three/addons/": https://unpkg.com/three@0.170.0/examples/jsm/) and mergeVertices from BufferGeometryUtils. Fonts from Google Fonts: Instrument Serif (roman and italic) and Inter 300-600. The page loads from assets/: highland.jpg, highland-rift.png, shaft.jpg, tunnel.jpg, fern.webp, vines.webp, grass.webp.

LOOK
- One fixed full-screen WebGL canvas; html and body overflow hidden, background #0b1510, touch-action none, user-select none. Ink #fbfaf1, accent mint #9fe7c0.
- Top bar, padding 28px 40px. Left: a 19px white four-petal mark and "Caldera" in Instrument Serif 29px (the back-to-surface button). Right: a white pill "Menu" (38px tall, Inter 500 13px, #0d150f, two 14px bars that cross into an X when open).
- Hero, centred, bottom 10.5vh, width min(1180px, 94vw). Two lines of Instrument Serif, clamp(60px, 7.1vw, 118px), line-height .9, nowrap: "<em>A quieter</em> CLOUD," and "<em>cooled by</em> BEDROCK". The italic words take letter-spacing -0.024em; the caps words are 0.93em with 0.012em tracking. Soft dark text shadow. Below, 26px down, Inter 500 10.5px, line-height 2, tracking .26em, uppercase, rgba(251,250,238,.86): "Geothermal data vaults set 420 m into basalt" / "Cooled by groundwater, powered by the heat below". Behind it a 52vh bottom scrim, rgba(16,22,8,.52) to transparent.
- Vault card, centred at top 52% over the black tunnel mouth: 312px wide, padding 24px 26px 18px, radius 16px, background linear-gradient(180deg, rgba(12,34,24,.40), rgba(3,12,8,.58)), 1px hairline rgba(196,242,218,.13), backdrop-filter blur(18px) saturate(1.25), a deep soft drop shadow and an inset top highlight. Contents: a 22px icon of two concentric rings (r 10.2 and 6, mint-white strokes) with a pulsing mint core (r 1.9 + 0.35·sin(2.2t)); the title "Silence, <em>at depth.</em>" in Instrument Serif 31px; body Inter 13.5px/1.58, max-width 248px, text-wrap balance, rgba(214,234,223,.76): "Vaults cut 420 m into basalt and cooled by groundwater all year round. No chillers, no hum."; a hairline row with "VAULT DEPTH" (Inter 500 10px, tracking .2em) and a button with a 6px glowing mint dot and the live depth "−420 m" (12.5px, tabular numbers, mint on hover).
- Menu overlay: rgba(4,12,8,.8) with blur(22px), fading in over .34s; a 520px list of hairline rows, Instrument Serif 38px names and small mint depths: Highland 0 M, The rift −115 M, Mist gate −250 M, The vault −420 M.

ASSETS
- highland.jpg, shaft.jpg, tunnel.jpg (3840×2160 photographs), highland-rift.png (1920×1080 mask, white where the rift opens), fern.webp 1536², vines.webp 1024×1536, grass.webp 2048×1024 (transparent cut-outs). Prompts below.

HOW IT RENDERS
- Renderer: antialias, autoClear false, output in display space (all textures NoColorSpace), DPR min(devicePixelRatio, 2). Plates: mipmaps, anisotropy 8, mirrored repeat.
- Camera projection mapping. Each plate is a grid (240×135 highland, 240×200 shaft, 240×170 tunnel) in plate screen space x, y in [-ext, ext] with vertical half-FOV tangent 0.364 and aspect 16/9. Each vertex is pushed along its own ray to a depth d: position (x·0.364·16/9·d, y·0.364·d, −d), uv = (x, y)·0.5 + 0.5. Depth models: highland = flat ground 1.7 below a camera pitched −4.16°, sky capped at 230; shaft = an elliptical tube (radius 1.6, x stretch 1.6, centre y −0.044) closed by a floor at 26 through a smooth minimum (k 4.5), near clamp 2.1; tunnel = a cylinder (radius 1.9, x stretch 1.5) joined by smooth minimum to a floor 1.35 below the axis and an end wall at 30. smin(a,b,k): h = clamp(.5 + .5(b−a)/k), mix(b,a,h) − k·h·(1−h).
- Three scenes in three rigs: highland rig pitched −4.16°; shaft rig at (−0.42, −0.75, −9.6) pitched −34°; tunnel rig 18 units further along the same axis. Draw tunnel, then shaft, then highland, clearing depth between them. The highland plate is front-side only; its alpha is cut by the rift mask times a hole factor, so the shaft shows through the crack.
- Plate shader: per-vertex screen velocity from the previous frame's view-projection; 9-tap motion blur along velocity × shutter 0.2, capped at 16px × DPR, stepped in uv through dFdx/dFdy. Take derivatives before any branch and sample with textureGrad so mips stay continuous (otherwise a seam ring appears around the focus of expansion); cap the uv step at 0.03. Then grade: saturation, tint, exposure, exponential distance fog, a mist mix, and a fade to an edge colour outside the photo.
- Emblem: four almond petals (Bezier shapes, tip at 0.92), extruded depth .02 with a .2 bevel, 16 bevel segments, welded with mergeVertices and smooth normals, scale 3.9, 42 units out, high in the sky. Two passes, back faces at 40% then front faces. It refracts the highland photo with per-channel eta 1/1.42, 1/1.45, 1/1.48 (sharp sample at mip bias 1, frosted at 4.2, mixed 68% frost), adds 11% warm white, a sun backlight, fresnel pow 2.4 × .42 and a pow-80 specular; alpha .6 + .36·fresnel. A soft additive halo and a large sun glow sit behind it.
- Atmosphere: a 256px fbm mist texture drawn at load from seeded value noise; 5 rising puffs in the rift, 5 shaft veils, 2 tunnel veils, no depth test. 70 golden pollen motes over the highland, 110 mint spores in the tunnel.
- Foliage cards with wind sway in the vertex shader: two grass fringes in the highland foreground, two ferns and three hanging vines on the shaft walls, four ferns and two vines in the tunnel. Fern roots and vine tops fade out on a soft ragged edge (bottom 22-25%, top 14%).
- Post quad: mist veil, vignette smoothstep(.42, 1.15, r) rising from .28 to .62, grain .045.

INTERACTION
- Wheel and trackpad move a target u by deltaY/2600; vertical drag (mouse or touch) moves it by dy/(0.9·height). ArrowDown/Up ±0.1, PageDown/Space/PageUp ±0.2, Home 0, End 1.
- Pointer position steers the camera ±2.1° yaw and ±1.25° pitch, the hero 7px/4px and the card 5px/3px.
- "Caldera" returns to the surface; the depth button flies to the vault or back; menu rows fly to their depth; Escape or a click on the backdrop closes the menu.

MOTION
- u follows its target with 1 − exp(−4.4·dt); pointer parallax with 1 − exp(−5·dt). The live shutter scales by (1/60)/dt, at most 2.
- Camera path over u with monotone cubic (PCHIP) tracks: hold at the surface; drift forward and pitch to −15° by u .17; meet the shaft axis at u .225; dive along it to 10.8 units by u .45 and 18 by u .53 (the tunnel rig's origin, so its arch takes over from the shaft's arch); relative to that shared axis the camera dips 5° at u .53, settles to −1.6° by .6 and +0.3° by 1, gliding to 22.9 units. Roll 3°·sin(π·smoothstep(.17,.56,u)); FOV kick 6% around u .38; a slow breathing drift at both ends.
- Light: highland exposure 1 → .78 by u .27, rift hole opens u .13–.225, highland gone by .285; shaft exposure 1 → .9; mist gate: shaft mist .5 over u .485–.54 plus a .2 screen veil peaking at u .535, then the tunnel clears from mist .62 to 0 over u .515–.6. Clear colour goes from deep sky green to mist to near-black.
- Hero lines lift 70px and 56px, blur to 8px and fade over u .012–.085 and .022–.1; the sub-line over 0–.07. The card rises 14px, scales .965 → 1 and fades in over .75s once u passes .93 (ease-out cubic).

RECORDING MODE
- ?capture=1 adds is-capture to the body, which hides the real cursor and shows a 56px white arrow with a black stroke. window.__ready() is true once fonts, textures and the first frame are done; window.__seek(t) renders time t (0–7.4s) as a pure function of t: camera state at t and t − 1/60 for the blur, parallax lagged 0.18s.
- Time → u (PCHIP): 0→0, .85→.008, 1.3→.058, 1.78→.18, 2.06→.255, 2.62→.45, 3.0→.545, 3.45→.65, 4.3→.8, 5.25→.93, 6.0→.985, 6.6→1. The card eases in from 5.45s over .75s. Cursor (% of viewport): 0s 21,80; .95s 56,70.5; 1.6s 53,72; 3.3s 50,70; 4.6s 36,60; 5.55s 46,57; 6.3s 58.4,61.2 (over the depth button, which takes its hover colour); 7.4s 59.2,61.6.

QUALITY BAR
- 60 fps at DPR 2 on a laptop; plates crisp at 2880×1800.
- The photographs must move with real parallax, never like a flat zoom; no seams, folds or rings at depth creases; no floating rocks or cut lines on foliage.
- The emblem reads as thick frosted glass; scrolling feels weighted and never steps.
```

### Asset prompts

#### highland.jpg (3840×2160, JPEG)
The hero plate; projected onto a ground plane so the camera can move into it, and refracted through the glass emblem.

```text
Photoreal cinematic landscape still, 16:9, used as a full-screen website hero. Eye-level camera about 1.7 m above the ground, 28 mm lens, looking straight ahead along a gentle valley in a mossy volcanic highland in golden morning light. A narrow trodden path of dark soil and flat stones runs from the bottom centre of the frame toward a deep dark rift in the valley floor: an irregular crack about 4 m wide, its centre at 50% across and about 58% down the frame, its lips overhung with thick moss and grass, pale mist breathing up out of it, its interior near-black. Rolling hummocks of thick moss and tall grass with scattered moss-covered basalt boulders on both sides; soft low ridges on the horizon at about 40% down the frame, fading into atmospheric haze. The sun sits low just above the horizon at the centre behind thin haze and makes a large soft golden-white glow (#FFFCE6, #F3EFC4) that blooms into the sky; the upper sky grades to deep forest teal-green (#265336) at the top corners. Warm backlight, glowing rim light on grass blades, long soft shadows toward the camera. Palette: sunlit moss #7B9A3E and #5C7A32, haze #D9E3B5, shadows deep olive #2E3A1C. Keep the upper-centre sky clean and open (a large translucent glass emblem will float there) and keep the band from 65% to 90% down the frame calm and slightly darker (a centred headline sits there). Soft, slightly out-of-focus grass in the two bottom corners. Natural real-photograph look, fine sharp detail, no people, no animals, no buildings, no fences, no text, no logos, no watermark.
```

#### highland-rift.png (1920×1080, PNG)
The hole mask for the rift in highland.jpg. Made in code, not with an image model: a hand-placed polygon around the crack, minus the bright moss pixels on its lips (keyed by saturation and value), closed and blurred, then multiplied by a vertical smoothstep so the far end of the crack stays solid.

#### shaft.jpg (3840×2160, JPEG)
The chasm plate; projected onto an elliptical tube with a floor so the camera can dive down it.

```text
Photoreal cinematic still, 16:9. The camera looks straight down (nadir view) into a deep, narrow vertical chasm in a mossy volcanic highland, with strong one-point perspective converging on the exact centre of the frame. Thick sunlit moss, grass and small ferns overhang the rim along all four edges of the frame (closest to the camera, warm sunlit yellow-green #9DB65A and #7B9A3E). Below the rim, terraced dark wet basalt walls (#2B2B22, #1E2A1C) with moss ledges, hanging roots and small ferns drop away on every side, getting darker and mistier with depth. Far below, at the exact centre, a small old mossy stone archway on the chasm floor is wrapped in pale glowing green mist (#C9DDB0 fading to #6B7E58). Soft daylight falls from above; thin pale mist layers float between the walls. Real-photograph look, deep depth of field, fine sharp detail on the rim, no people, no text, no logos, no watermark.
```

#### tunnel.jpg (3840×2160, JPEG)
The final plate; projected onto a vaulted tunnel with a floor and an end wall, with the card over its black arch.

```text
Photoreal cinematic still, 16:9, used as a full-screen website background. Eye-level camera inside a long stone tunnel under a mossy highland, looking straight ahead, strong one-point perspective toward the exact centre of the frame. The tunnel is an old arched passage of dark damp basalt blocks and raw rock (#0B2114, #10291A) thickly grown with moss; ferns, small pale-mint blossoms (#C9F2D4) and trailing vines line the lower walls and hang from the ceiling. Deep in the centre the passage ends in a smaller arch whose opening is pitch black (#020503); a hidden light around that arch's rim throws a luminous emerald glow (#2BB669, #1D8A4E) across the ceiling and walls, falling off to near-black at the frame edges. Thin low mist; a shallow puddle on the floor reflects the green glow. Moody, quiet, premium. Keep the black arch opening in the exact centre clean (a small text card will sit over it). Real-photograph look, fine sharp detail, no people, no text, no logos, no lamps, no cables, no watermark.
```

#### fern.webp (1536×1536, WebP with alpha)
Fern cards on the chasm and tunnel walls; the rock at its base is faded out in the shader.

```text
A lush clump of fresh fern fronds (lady fern) with a few tiny pale-mint wild blossoms, growing out of a small moss-covered rock, seen from the side at eye level, fronds arching outward and up. Soft diffuse green-white light from the upper right, gentle rim light on the frond edges, natural colours (fresh green #5E8C3A to deep green #1F3D1E). Photoreal macro-nature photograph, crisp detail on every leaflet, the whole plant fully in frame with padding. Isolated on a fully transparent background, no ground plane, no shadow, no text.
```

#### vines.webp (1024×1536, WebP with alpha)
Hanging vine cards in the chasm and the tunnel; the top edge is faded out in the shader.

```text
Several strands of trailing ivy and moss vines hanging straight down from the top edge of the frame, different lengths (the longest reaching 80% of the frame height), small heart-shaped leaves and tufts of moss, a few tiny pale-mint buds. Soft diffuse light from the front, gentle rim light. Natural greens #4F7A33 to #1B3418. Photoreal botanical photograph, crisp detail. Isolated on a fully transparent background, no wall, no shadow, no text.
```

#### grass.webp (2048×1024, WebP with alpha)
The backlit grass fringe in the two bottom corners of the highland, swaying in the wind.

```text
A foreground fringe of wild highland grass: dense tall grass blades, a few seed heads and small fern tips rising from the bottom edge of the frame, spanning the full width, densest along the bottom 20% and thinning upward to fine single blades that reach about 70% of the frame height, gently leaning to the right. Backlit by a low golden morning sun: glowing golden-green rim light along every blade (#E8E6B0, #9DB65A), blade bodies sunlit moss green #5C7A32 and #7B9A3E, deep olive shadows #2E3A1C at the base. Photoreal nature photograph, crisp detail. Isolated on a fully transparent background: no sky, no haze, no glow halo, no smoke, no ground plane, no text.
```
