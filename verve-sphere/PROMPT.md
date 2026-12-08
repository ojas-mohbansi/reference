## 08 · Asterly Sky Atlas
> Twelve photographs hang in a deep night sky as small glowing stars joined into four named constellations: drag to wander with parallax, hover a star to bloom it, click to fly inside the photograph.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that renders "Asterly", a night-sky atlas of twelve photographs, with three.js r170 loaded as an ES module from https://unpkg.com/three@0.170.0/build/three.module.js. It loads twelve square photographs, assets/plate_01.jpg … plate_12.jpg, and the Google Fonts Cormorant Garamond (400/500, roman and italic) and Manrope (400/500/600).

LOOK
- Full-bleed WebGL sky behind a quiet HTML layer. Page background #05070D. Palette: sky #04060B → #0A0E1B, starlight #E6EBF8, line light #CCD9FF, text #F1F3F8, muted text rgba(205,213,230,.58). No accent colour; the only warm colour comes from the photographs.
- Top-left wordmark: a 15 px four-point star glyph (curved SVG path, #EEF1F7) and "Asterly" in Cormorant Garamond italic 500, 27 px. Insets 56 px left/right, 40 px top.
- Top-right index: the four constellation names as plain text buttons, Manrope 500 12.5 px, rgba(214,222,240,.46), 30 px apart. The constellation nearest the view centre (or the one being viewed) turns #F1F4FA and gets a 1 px underline that scales in from the left (0.5 s, cubic-bezier(.2,.8,.2,1)).
- Bottom-left heading (56 px from left, 50 px from bottom): "Twelve places," / "drawn in starlight." in Cormorant Garamond 400, 58 px, line-height .98, letter-spacing -0.012em, second line italic #C9D3EA. Under it, Manrope 13 px, max-width 300 px: "A night atlas of field photographs. Drag the sky to wander, open any star to step inside it."
- Bottom-right readout: "Looking toward" (11 px, muted) over a live tabular coordinate such as "RA 04h 21m / Dec +18° 06′" (13 px, 500), computed from the camera position: RA hours = 4.35 + x·0.115, Dec degrees = 14 + y·2.4.
- Constellation names float in the sky beside their stars: Cormorant Garamond italic 19 px #DDE4F4, opacity 0.5, rising to 1 when that constellation is active; they fade out within 96–150 px of the top edge and 70–130 px of the bottom edge so they never touch the chrome.
- Under a blooming star: the photo title (Manrope 500 13 px) and place (11.5 px, 60 % opacity), centred 16 px below the thumbnail.
- Open caption, 56 px to the right of the open photograph and aligned to its top, 380 px wide: constellation name (Cormorant italic 18 px), title (Cormorant 400, 48 px, line-height 1), "Place · Season" (Manrope 13 px), "RA … · Dec …" (12 px, tabular), a 1 px rule rgba(220,228,245,.12), then a row of 42 px hairline circle buttons (previous, next, "1 of 3" counter, and close at the far right). Buttons: 1 px border rgba(225,232,248,.2), hover fill rgba(232,238,250,.1).
- Constellations (name: photographs in order, then plain stars):
  The Drylands: 01 Canyon at Last Light (Colorado Plateau, Late October), 08 The Listening Dish (Atacama, Chile, Dry season, dusk), 10 Meridian on Salt (Salar de Uyuni, Bolivia, July, high noon).
  The Ascent: 04 Ignition (Florida Space Coast), 05 Above the Weather (Nineteen kilometres over the Pacific), 06 Night Pass (Low orbit, flight deck).
  The Near Side: 02 Rover Tracks (Mare Serenitatis), 07 Full Moon Survey (Southern highlands), 03 Visor Dawn (Four hundred kilometres up).
  Seen From Above: 09 Braided Water (Skeiðarársandur, Iceland), 12 Window Seat (Cupola, orbital day), 11 Pillar of Dust (Six thousand light years out).
  Each constellation has three photo stars and three plain anchor stars, 5–6 edges. World positions (x, y, z) for The Drylands: canyon (-5.4, 0.9, 0.4), dish (-3.1, -1.4, -0.3), salt (-7.4, -1.8, 0.2), anchors (-4.3, 2.7, 0.1), (-1.6, 0.3, 0), (-8.6, 1.2, -0.2); the other three groups sit around x ≈ 3.5, x ≈ 10.5 and y ≈ -6 with the same spacing. Photo z values vary by ±0.5 so they parallax slightly against each other.

ASSETS
- assets/plate_01.jpg … plate_12.jpg, 1024×1024 JPEG photographs (see asset prompts). Each image's average colour is read at load (drawn into an 8×8 canvas) and used to tint its star's halo, so a desert star glows warm and an ocean star glows blue.

HOW IT RENDERS
- PerspectiveCamera fov 50, looking straight down -z; rest distance z = 10. Pixel ratio min(devicePixelRatio, 2). All transparent layers use depthTest off and explicit renderOrder.
- Sky: a full-screen triangle shader. Vertical gradient (0.016,0.022,0.040) → (0.040,0.055,0.105), a soft lift near (0.62, 0.72), and a faint galactic band rotated -0.42 rad: band = exp(-((q.y + 0.06 + 0.06 sin(1.7 q.x)) · 2.5)²), filled with 5-octave value-noise fbm and darkened by dust lanes (smoothstep(.52,.78, fbm(4.6q))·0.38). The band shifts by camera·0.016 so it is the farthest layer. Vignette 1 - 0.9·r², plus ±0.5/255 hash dither against banding.
- Stars: three seeded THREE.Points layers (mulberry32): 6400 far stars at z -14…-40 (1.3–2.4 px, 5 % large 2.4–3.8 px), 1700 mid stars at z -9…-1.5, and 70 near dust discs at z 2.6…7.4 whose size is attenuated by distance (soft disc, very low alpha). Colours: 62 % blue-white, 24 % warm white, 10 % pale blue, 4 % amber. Twinkle 0.74 + 0.26·sin(t·(0.7 + 2.6·seed)). Gaussian sprites, additive. Dust fades out when the camera comes within 0.7–3.2 units.
- Anchor stars: 30 px point sprites with a tight core exp(-170 r²), a soft halo, and thin four-way diffraction spikes.
- Constellation lines: one indexed mesh of screen-space quads (2.4 px wide at DPR 1, DoubleSide because the quads are built in screen space). The vertex shader projects both endpoints, trims each end by 0.24 world units at photo stars and 0.12 at anchor stars, and offsets along the screen normal. Alpha 0.17, 0.46 for the active constellation. A per-group draw progress (0→1) reveals lines from their start. During a flight along an edge, a bright pulse exp(-((t_line - progress)·7)²) travels down the line.
- Photo stars: three planes each. (1) The photograph: a rounded-box SDF morphs from a circle (corner 0.5) at rest to a rounded square (0.085) on bloom to 0.028 when open, anti-aliased with fwidth, with a fine white rim (55 % at rest, 14 % open). At rest it shows the centre 78 % of the image, cooled toward starlight (night mix 0.42 of luminance × blue tint), slightly brightened and twinkling; on bloom the night mix drops to 0.10, open shows the full image in true colour. (2) An additive halo using the same SDF as a distance field, exp falloff 0.11–0.16 units, tinted by the image's average colour. (3) A dark contact shade under the open photo (opacity 0.72), offset slightly down. World sizes: 0.36 at rest (≈35 px), 1.42 bloomed (≈140 px), 1.86 open.
- Open view: camera moves to star.z + 3.2, offset so the photo sits at 40 % of the width; the photo is ≈560 px square at 1440×900. All other photo stars drop to 16 % opacity and the lines and anchors dim, so the caption sits on clean sky.

INTERACTION
- Drag anywhere: the sky follows the pointer 1:1 at the photo plane (world units per pixel = 2·tan(25°)·camZ / innerHeight), with near dust moving about twice as fast and far stars a quarter as fast. On release the velocity carries on and decays by exp(-3.2·dt), blending into a slow drift of 0.05 units/s. Soft bounds x -10.5…11.5, y -6.2…3.6.
- Hover a photo star (hit box: max(20 px, half its current size)): it blooms on a spring (stiffness 260, damping 22), its constellation lights up, its label appears.
- Click a star: fly in. While open: next/previous buttons or arrow keys travel to the next photo of the same constellation, Escape, the close button or a click on empty sky flies back out. Moving the mouse while open nudges the camera by up to 0.08 units for a gentle parallax.
- Index buttons fly the sky to that constellation's centre in 1.1 s.
- Original detail, a gravitational lens: the cursor bends starlight. Every far and mid star within ~120 px of the pointer is pushed outward by up to 22 px·exp(-r²/(2·120²)), and stars on a ring at r ≈ 46 px brighten (×2.1) and swell by 45 %, so the cursor reads as a small invisible mass moving through the field. It fades in and out with the pointer.

MOTION
- Fly in (0.95 s): x/y on an easeInOutCubic, z on the same curve delayed by 8 %; the photo's open amount follows from 6 % to 94 % of the flight; caption lines fade and rise 10 px with a 5 % stagger once open > 0.55.
- Travel between photos (0.95 s): camera moves on easeInOutCubic with a z lift of 2.3·sin(π·e) so you rise above the constellation and see the line between the two photos; the first photo closes over the first 55 %, the second opens over the last 55 %, and the light pulse runs along their edge.
- Fly out (0.9 s): back to z = 10 just right of the star.
- On first load in live mode each constellation draws its lines in over 1.4 s, 0.18 s apart.

RECORDING MODE
?capture=1 adds class is-capture to body, which shows an SVG arrow cursor (hidden without that class). window.__ready() is true after fonts and all twelve textures (with tints) are loaded. window.__seek(t) renders a pure function of t over 6.5 s: 0–0.25 s slow drift; 0.25–1.15 s the cursor drags right and slightly down (position curve -0.4s³ + 1.4s², release velocity 1.6× average) then inertia decays with k = 4; 1.2–1.75 s the cursor glides onto Canyon at Last Light, which blooms (easeOutBack) from 1.6 s; 2.15 s click, fly in; 3.1–3.75 s cursor moves to the next button, 3.9 s click, travel along the line to The Listening Dish; 4.95–5.45 s cursor to close, 5.55 s click, fly out to 6.45 s. A whisper of drift (0.05·sin(0.7t), 0.03·sin(0.5t+1)) keeps the sky alive. The cursor scales to 0.86 on each click.

QUALITY BAR
- 60 fps at DPR 2 on a laptop; thumbnails and the open photograph sharp at 2× (never shown above ~1.1× image pixels).
- The constellations must read on mute in two seconds: clear lines, glowing photo stars, named groups.
- Depth must be real: dust, photo stars and far stars move at clearly different speeds when dragged.
- No pills, badges, neon borders or step numbers; no text overlaps a star or another text block.
```

### Asset prompts

#### assets/plate_01.jpg … plate_12.jpg (1024×1024, JPEG)
Twelve square photographs, one per star; they show as tiny round thumbnails at rest and as the full open photograph. Any image model. Use the shared prompt with each subject below.

```text
Editorial documentary photograph, square 1:1, natural light, rich tonal range, realistic lens and grain, no text, no labels, no logos. Subject:
01 golden-hour sandstone canyon mesas receding to a low sun, deep red-orange strata;
02 a white six-wheeled exploration rover crossing grey cratered lunar dust, crescent Earth in a black sky;
03 a white astronaut helmet in profile, its gold visor reflecting a sunlit blue planet, black space behind;
04 a heavy-lift rocket climbing on a bright flame above billowing exhaust at sunset, orange horizon;
05 a white delta-wing aircraft cruising above an unbroken sea of cloud at the edge of space, blue limb;
06 a spacecraft flight deck with amber and cyan backlit switch panels looking out at the curve of Earth;
07 a high-contrast black-and-white telescopic view of the full Moon's cratered southern highlands;
08 a massive concrete radio telescope dish in a desert at dusk under pink and violet clouds;
09 aerial view of turquoise braided glacial rivers cutting across black volcanic sand;
10 a lone astronaut standing on a cracked white salt flat under a deep blue sky, long shadow;
11 amber and gold interstellar dust pillars lit from within, scattered stars;
12 a round white spacecraft window with a thick rim looking down at blue ocean and cloud.
```
