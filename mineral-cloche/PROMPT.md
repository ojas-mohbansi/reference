## 04 · Mineral Cloche
> A mineral dealer's page with one specimen under a glass cloche on a turned walnut base: pick a drawer label and the dome springs up, the stone sinks through the velvet, the next one rises turning to face you; move the pointer and a small lamp makes the facets flare and throws coloured caustics.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for "Lapide", a mineral cabinet, using three.js 0.170 from unpkg as an ES module (import map for "three", plus examples/jsm/environments/RoomEnvironment.js). It loads from assets/: walnut.jpg, five specimen stills spec_amethyst.webp, spec_pyrite.webp, spec_malachite.webp, spec_fluorite.webp, spec_opal.webp, and four turntable atlases turn_amethyst.webp, turn_pyrite.webp, turn_fluorite.webp, turn_opal.webp.

LOOK
- Cool light grey studio, no beige: radial-gradient(62% 74% at 38% 42%, #F2F4F6, #E3E7EA 52%, #D2D7DC) and a 5% multiply SVG fractal-noise grain. No glow behind the cloche; light comes from the scene.
- Fonts (Google Fonts): Newsreader 300/400 (upright only) and Manrope 400/500.
- Header, padding 30px 48px: brand "Lapide" in Newsreader 400, 27px, #14191E. Right nav, Manrope 13px #4A535D, 32px gaps: Collection, Provenance, Visit, Enquire (the last one #14191E with a 1px underline).
- The cloche is framed at 38% of the width (camera.setViewOffset shifted by 12% of the width). The specimen label sits at left 60.5vw, vertically centred, width min(400px, 31vw), with no kicker above it:
  - name, which is the headline: Newsreader 300, clamp(54px, 5.6vw, 84px), letter-spacing -.028em, #12171C;
  - a plain sub-line in Manrope 16px #4E5863;
  - a 1px rule at rgba(18,23,28,.14);
  - a two-column list (96px label column) with Manrope labels Locality, Hardness, Formula (13px #7F8992) and values (14px #1B2127);
  - under the hardness value, a 190px Mohs scale: hairline, 10 ticks, and a 9px dot in the specimen's colour at the hardness;
  - "Reserve this specimen" (Manrope 13px, underlined) and the price.
- Specimens (dot colour): Amethyst, "Quartz var. amethyst", Artigas, Uruguay, 7 Mohs, SiO₂, £ 1,280 (#7B4FC4). Pyrite, "Iron sulphide, cubic twins", Navajún, La Rioja, Spain, 6–6.5 Mohs, FeS₂, £ 640 (#A88534). Malachite, "Banded copper carbonate", Kolwezi, Katanga, DR Congo, 3.5–4 Mohs, Cu₂CO₃(OH)₂, £ 920 (#1E8E5A). Fluorite, "Zoned cubes on quartz", Rogerley Mine, Weardale, 4 Mohs, CaF₂, £ 1,450 (#3FA796). Opal, "Boulder opal in ironstone", Winton, Queensland, 5.5–6.5 Mohs, Hydrated SiO₂, £ 2,100 (#2C7FE0).
- Drawer labels: a centred row at bottom 34px, 14px gap, five 152×50 buttons. Each is a brass card holder (linear-gradient 162deg #E4CF9C, #B08F57 32%, #8C6D37 52%, #D7BF88 74%, #94753F; inset highlight and shadow lines) with two 3px brass screw heads, and an inset #F4F5F6 card showing only the specimen name, centred, in Newsreader 16px. The active drawer pulls up 6px on a spring, its shadow deepens, and its name turns #12171C. Bottom left: "Move the lamp across the glass" (Manrope 12px #7A848E).
- The lamp: a small light that trails the pointer, drawn as an 8px warm-white dot (#FFFDF7, 1px dark ring, warm glow) inside a 140px soft white halo.

ASSETS
- walnut.jpg 1024×512: straight-grain smoked walnut, wrapped around the base (repeat 3×1).
- spec_*.webp: background-removed specimen photographs, longest side 900px. Each has a crop box in its 1024px source (amethyst 21,10,999,1010; pyrite 103,3,898,1011; malachite 9,27,1014,988; fluorite 93,9,907,998; opal 85,2,931,1016), used to register the turntable frames to the still.
- turn_*.webp 3360×2800: 6×5 atlases of 30 background-removed 560px frames from a turntable video clip of each specimen (no clip for malachite).

HOW IT RENDERS
- WebGLRenderer, antialias, alpha, pixel ratio min(devicePixelRatio, 2), ACES filmic tone mapping at exposure 1.05, PCF soft shadows. RoomEnvironment through PMREM as the scene environment at intensity 0.55.
- Camera: FOV 24°, elevation 12°, framed to show 4.75 world units vertically, looking at (0, 1.30, 0).
- Lights: hemisphere #EEF2F6/#8A8F95 at 0.9; key DirectionalLight #FFF8EE at 2.4 from (-4.2, 7.5, 4.6) with a 2048 shadow map; a PointLight #FFF4E2 (intensity 7, distance 6) placed at the lamp.
- Ground: ShadowMaterial (opacity .16) plus two soft radial contact-shadow discs under the base.
- Base: LatheGeometry with 160 segments, 0.42 high, about 1.3 radius, with a foot bead, a cove and a top bead (arcs). MeshPhysicalMaterial with the walnut map, roughness .46, clearcoat .55. On top: a velvet disc r 0.985 (#121418, sheen 1, sheen colour #4A515B) and a dark groove ring 0.985–1.065 where the dome stands. A brass-lipped black aperture disc (r 0.77, lip r 0.80) scales open in the velvet during each exchange.
- Glass cloche: lathe profile with a rolled lip (r 1.025), a straight wall to y 1.12, a quarter-ellipse dome rising 0.84, and a glass finial knob (r 0.095 sphere on a neck). It is drawn twice with a custom ShaderMaterial (back faces at alpha ×0.55, then front faces), with no depth write. Fragment: Schlick fresnel 0.04 + 0.96(1−n·v)^5; environment grey #808A94 below the horizon to #F2F4F9 above; a tall softbox highlight from the key direction (-0.55, 0.62, 0.56), limited in xz angle and in height; a vertical strip light at the right; the lamp's reflection as pow(r·l, 900)·2.2 + pow(r·l, 60)·0.18; edges darkened toward #5C6B75. A diagonal glint band exp(−((0.62x + 0.48y − sweep)/0.085)²) runs on the front faces. Alpha = fresnel·0.9 + edge·0.1 + highlights·0.85 + 0.03, capped at 0.92.
- Specimen: a vertical plane 1.40 units tall standing on the velvet at z 0.02. A ShaderMaterial (not tone-mapped) discards below the velvet height, so specimens sink into the base. It builds a pseudo-normal from the photo's luminance gradient (±2 texels, strength 3.2), adds lamp diffuse (0.10) and a specular term pow(n·h, 38) gated by brightness, with 1/(1 + 0.22d²) falloff. For the opal, saturated pixels get a YIQ hue rotation driven by the lamp position and UV, so the play of colour shifts as the lamp moves. The atlas version of the same shader samples frame floor(f) and f+1 of the 6×5 grid and blends them.
- Facet sparkles: at load, draw each still at 160px, find bright local maxima (7×7 window, luminance > .5, opaque) spaced at least 5% apart, and keep up to 44. Give each a seeded normal and a size of 22–52px. Each frame, the intensity is pow(n·h, 70), with h the half vector between lamp and camera, plus distance falloff. Render them as THREE.Points with a canvas-drawn four-point star texture and additive blending.
- Caustics: a 9×9 ground quad with premultiplied custom blending. The pool sits 1.55–2.5 units from the base, on the side away from the lamp, inside an ellipse (0.50 × 0.36). The pattern is an iterated sin/cos water-caustic function sampled three times along the throw direction (dispersion offset 0.05, or 0.11 for opal) for red, green and blue fringes, shifted by the lamp position and tinted per specimen (e.g. amethyst 0.72, 0.50, 1.0 to 0.55, 0.40, 1.0).

INTERACTION
- Pointer move: the lamp follows with exponential easing (rate 7.5/s). It drives the point light, the glints, the specimen shading, the dome reflection and the caustic pool. After 3.5 s without movement it drifts in a slow Lissajous over the glass.
- Click a drawer label, click the cloche (next), or press the arrow keys to change the specimen. A click during an exchange is queued until it finishes (2.25 s). After 9 s idle the page advances by itself.
- Touch works through pointer events.

MOTION (seconds after the click; all analytic, a function of time since the click)
- Spring step response 1 − e^(−ζωt)(cos ω_d t + ζω/ω_d sin ω_d t).
- The dome lifts 0.80 units on spring ω 12, ζ .5, with a slight 0.022 rad tilt. It lowers at 1.18 s on spring ω 9.5, ζ .82, clamped so it lands firmly.
- The aperture opens 0.06–0.34 s and closes 1.42–1.80 s.
- The old specimen sinks 0.16–0.62 s (ease-in) while its turntable frames play forward from 0 to 11, so it turns away as it drops.
- The new specimen rises from 0.58 s on spring ω 8.5, ζ .74. Its atlas plays backwards from frame 29 to 0 over 1.32 s (ease-out), so it turns back to face you. It then crossfades onto the sharp still over 0.9–1.06 of that span. Malachite has no clip and instead un-squashes a 0.72 rad fake yaw.
- The glint sweep crosses the dome 1.50–2.25 s.
- Label: the old text erases from the end (0.05–0.41 s), then the new text types with a 1px caret: name from 0.74 s at 55 ms per character, sub-line 1.02 s, locality 1.22 s, hardness 1.40 s, formula 1.56 s, price 1.72 s. The Mohs dot springs to the new value at 1.40 s and takes the new colour at 0.70 s.

RECORDING MODE
- With ?capture=1, add body.is-capture, show a scripted arrow cursor #capCursor, and expose window.__ready() and window.__seek(t). Render frame round(t × 60) as a pure function of t: clicks at 0.86 s (Pyrite) and 3.80 s (Opal); the cursor sweeps over the glass, presses each drawer (scale 0.84 pulse) and sweeps again; the lamp eases toward the cursor in fixed 1/60 s steps, cached per frame. __ready waits for all textures and fonts.

QUALITY BAR
- 60 fps at DPR 2. The first frame paints fast (amethyst and walnut load first; the other stills and atlases stream).
- Specimens look like studio photographs, with soft key light from the upper left matching the 3D key light; contact shadows under base and stone.
- Glass reads through fresnel edges and long highlights, never as a frosted blob. Caustics are small coloured spots, not a white wash.
- No pills, kickers, numbering, italics, arrows, interpuncts, monospace spec captions or glow orbs; no overlap between the label column and the cloche.
```

### Asset prompts

#### spec_amethyst.webp, spec_pyrite.webp, spec_malachite.webp, spec_fluorite.webp, spec_opal.webp (up to 900 px, WebP with alpha)
Five specimen stills, generated at 1024×1024 on white, background removed, cropped; the page stands them on the velvet bed.

```text
Museum natural-history specimen photograph, a single mineral specimen standing upright, centred, filling about 78% of the frame height, its flat broken matrix underside resting level at the bottom (as if standing on a small plinth, base cut cleanly horizontal), camera at a slight 10-degree downward three-quarter view, 100mm macro lens, everything in sharp focus, soft large key light from the upper left plus a gentle white fill from the right, crisp specular glints on facets, true-to-life colours, high detail, photoreal, no plinth, no stand, no hand, no text, no labels, no logos.

Subjects (one image each):
- amethyst: a deep violet amethyst cluster, dozens of sharp terminated quartz points radiating upward from a grey-white geode matrix, colour from #4B1F6F to pale lilac #B9A2D8 at the tips, glassy translucent crystals.
- pyrite: a group of three interlocking brassy pyrite cubes with mirror-flat faces and fine striations, the largest cube tilted, colour pale brass gold #C9A85A to #8A6B2B, sitting on a small piece of dark grey shale matrix.
- malachite: a polished-and-natural malachite specimen, botryoidal rounded bubbles on top with a polished cut face on the front showing concentric banding in bright #1E8E5A, deep #0B4A33 and pale #6CC79A, silky lustre.
- fluorite: a cluster of transparent fluorite cubes with octahedral corners, colour zoned sea-green #4FB6A0 and violet #7D5BB8 edges, glassy translucent, light passing through the crystals, on a small white quartz matrix.
- opal: an upright piece of rough boulder opal: brown ironstone #5A3B24 host rock with a large exposed vein of precious opal on the front showing vivid play of colour flashes in electric blue #2C7FE0, green #3FC07A and orange-red #E8582C, glossy surface.
```

#### turn_amethyst.webp, turn_pyrite.webp, turn_fluorite.webp, turn_opal.webp (3360×2800, WebP with alpha)
Turntable video clips (16:9, 720p, 8 s) made with an image-to-video model. Start frame: the specimen's 1024 px source image centred on a 1280×720 pure white canvas. Frames 0–116 (every 4th) are cropped to the centre 720×720, scaled to 560 px, cut out, and packed into a 6×5 atlas that the page plays during the rise.

```text
Locked-off studio product shot. The mineral specimen slowly rotates on an invisible turntable, turning smoothly about its vertical axis by about 90 degrees over the clip, at constant speed. Camera completely still, same framing, same lens. Plain seamless pure white background stays pure white and even, no shadows on it, no floor, no plinth. Soft key light from the upper left stays fixed, so crisp specular glints travel across the crystal facets as they turn. The specimen keeps its exact shape, colour and size, sharp focus throughout. No camera movement, no zoom, no cuts, no text, no hands.
```

#### walnut.jpg (1024×512, JPEG)
Wood texture wrapped around the turned base.

```text
Seamless tileable flat texture of dark smoked walnut wood, straight fine grain lines running horizontally across the whole frame, satin oil finish, subtle chatoyance, colour range #2A1E17 to #5B4232, even flat lighting, no vignette, no knots, no seams, viewed straight on, fills the entire frame edge to edge.
```
