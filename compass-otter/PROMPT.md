## 06 · Wayward Maps
> A honey-yellow 404 page for a maps company: a sea-otter explorer in brass goggles holds a treasure map in front of big soft 3D "404" numerals, its eyes and head follow your pointer, it blinks, and it perks up and looks straight at you when you press Take me home.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that renders a 404 page with three.js 0.170 from a CDN as an ES module (importmap for "three" and "three/addons/", plus RoomEnvironment from the addons). It loads three images from assets/: otter.webp (the otter cut-out), otter-iris.webp (a flat iris texture) and otter-eyes.png (an eye-area mask). Fonts: Plus Jakarta Sans (600/700/800) and Inter (400/500/600) from Google Fonts.

LOOK
Full viewport, no scrolling, html/body background #FFFFFF, text #19140D, user-select none, touch-action none.
Backdrop (fixed div), a sunlit honey wall that settles into a white studio floor: linear gradient top to bottom #F0C968 0%, #F3D37F 20%, #F6DD98 38%, #F9E8BC 54%, #FCF4DF 64%, #FFFCF5 71%, #FFFFFF 78-100%, plus two radial glows: ellipse 58% 44% at 50% 20%, rgba(255,244,204,.70) to rgba(255,238,186,.18) at 55% to transparent at 78%; ellipse 90% 26% at 50% 80%, rgba(255,255,255,.95) to .55 at 45% to transparent at 75%.
Over it one fixed transparent WebGL canvas (pointer-events none, DPR min(devicePixelRatio, 2)).
Header (fixed, padding 30px clamp(20px, 3.2vw, 46px) 0, space-between). Left: a 26px compass mark (ring r 11.2, stroke #2A2012 2.5; north needle #C45D14, south needle #2A2012; hub r 2 #F2D27C) and the wordmark "Wayward", Plus Jakarta Sans 800 22px, letter-spacing -0.03em, #2A2012, 10px gap. Right: a "Sign in" button, 38px tall, padding 0 18px, radius 11px, rgba(255,255,255,.62) with backdrop-filter blur(14px) saturate(1.2), 1px border rgba(42,32,18,.10), Inter 600 13.5px, shadow 0 1px 2px rgba(92,64,18,.08) plus an inset white top line; hover goes to .9 white and lifts 1px.
Bottom copy (fixed, centred, bottom max(28px, 3.3vh)): headline "Uh-oh! This chart is lost", Plus Jakarta Sans 700, clamp(28px, 2.75vw, 42px), line-height 1.08, letter-spacing -0.032em. Subcopy "We'll steer you back to familiar waters", Inter 400 clamp(14.5px, 1.1vw, 16.5px), #6E655B, 10px below. Button "Take me home" with a left chevron (15px, stroke 2.1), 22px below: 46px tall, padding 0 22px 0 17px, radius 12px, gradient #F9A64F to #EC8429, white Inter 600 15px, shadows inset 0 1px 0 rgba(255,255,255,.34), inset 0 -1px 0 rgba(150,66,0,.22), 0 10px 22px -8px rgba(214,108,18,.62), 0 2px 5px rgba(160,84,12,.16). Hover: translateY(-2px), brightness 1.03, a deeper shadow, chevron 2px left, 0.32s cubic-bezier(.22,1,.36,1). Press: scale .97, brightness .97, 0.08s. No other text, tags or badges.
Scene: the otter stands centred, goggles-to-feet height 72.5% of the viewport height (capped at 90% of the width), feet at 76% of the height. Behind it three cream 3D glyphs "404" stand on the floor: cap height min(50% of the height, 82% of the width / 2.49), baseline at 70.5% of the height. The otter hides most of the 0, so the two 4s frame it. On narrow screens, if the otter's ears would reach the wordmark or Sign in, scale it down so its head clears the header by 14px; below 600px wide the numerals use 94% of the width.

ASSETS
- otter.webp, 835×1624 RGBA, premultiplied on load, mipmapped, anisotropy 8: the front-facing otter. Its eye openings hold only a clean white with a soft rim shadow (no iris), so the page draws the eyeballs. Landmarks in image px: goggles top y 35, feet y 1609, centre x 418; eye centres (263.95, 396.74) and (570.14, 397.49), opening half widths 75.98 and 75.73, enclosing lid ellipses 80.14×69.30 and 79.03×67.78, iris radii 59.02 and 59.90.
- otter-iris.webp, 256×256: one flat amber iris filling 97.09% of the texture radius, pupil edge at 0.579 of the iris radius.
- otter-eyes.png, 977×311, covering image rect (173.72, 320.79, 488.4×155.4): R = eye-opening coverage, G = distance inside the opening / 12 px, B = a wider coverage, used where the lids close and for the socket shadow.

HOW IT RENDERS
One WebGLRenderer (antialias, alpha, premultiplied, NeutralToneMapping, sRGB output, VSM shadows), autoClear off. Each frame: clear, draw the numerals scene with a perspective camera, then the otter scene with an orthographic camera in CSS pixels.
Numerals (units, cap height 10). "4": polygon (0.1,2) (4.8,2) (4.8,0) (7.1,0) (7.1,2) (7.7,2) (7.7,4.2) (7.1,4.2) (7.1,10) (4.5,10) (0.1,4.2), every corner rounded with a quadratic curve (radii 0.3-0.9), with a rounded triangular hole (2.736,4.2) (4.8,4.2) (4.8,6.922). "0": superellipse at (3.85,5), radii 3.85×5, exponent 2.55, hole 1.55×2.85, exponent 2.35. Glyphs at x 0, 8.6, 17.2, shifted -12.45. ExtrudeGeometry depth 2.2, bevel thickness 0.8, bevel size 0.36, 12 bevel segments, 28 curve segments, for soft pillow edges. MeshPhysicalMaterial #FFF9EE, roughness .62, sheen .35 (#FFE9B8, sheen roughness .8), clearcoat .05. Environment: PMREM RoomEnvironment at intensity .42. Lights: hemisphere #FFFFFF/#F2CB78 2.2; point #FFF4DE 260 at (-11,17,15); key directional #FFF8EC 2.6 at (-5,40,13) aimed at (0,4,0), 2048 VSM shadow, radius 18, 25 blur samples, bias -0.0004, box ±17 × 15/-8, near 10, far 70; fill #FFE7B5 0.7 at (18,8,14). Floor: an 80×40 ShadowMaterial plane at y -0.36, colour #7A5414, opacity .15, so only the shadow lands on the CSS backdrop. Camera fov 22, distance set so one unit = capHeight/10 CSS px, looking at (0,0,9).
Otter: one quad (image plus 48px padding) whose fragment shader maps each pixel back into the image, sampled with textureLod at lod max(0, log2(1/(scale×dpr)) - 0.35). Backward warps, in order:
1. body: rotate by lean about the feet, scale by breathing, translate by the hop;
2. tail: rotate about (140,1486), weight disc at (63,1458) radius 95;
3. head, soft ellipse at (418,330) radii 400×330 (smoothstep .82-1.22): translate, roll about the neck (418,682), then parallax: subtract (yaw, pitch) × z, where z is a synthetic depth of bumps (1-d²)² for skull (418,400, 330×330, weight 1), muzzle (415,529, 170×112, .45) and nose (413.5,487, 62×54, .25), so the nose travels further than the cheeks;
4. ears: rotate about (140,249) and (695,249) inside radius-64 discs;
5. brows: lift bumps at (215,235) and (593,235), 92×40.
Eyes: each is a sphere of radius R = 1.24 × half width. For pixel l (in R units), n = (l, sqrt(1-|l|²)); r = angle(n, gaze) / asin(iris/R).
- Sclera: warm off-white (0.955, 0.922, 0.882) × gain (1.0 left, .93 right), lit as a sphere: × mix(0.80, 1.03, max(0, n·L)) with L = (-0.45, -0.53, 0.72) (upper left, y down), tinted toward (0.985, 0.925, 0.89) from |l| .30 to .90, and 10% darker just outside the iris (r 1-1.15).
- Iris: sample the iris texture in polar coordinates around the gaze axis, remapping r so the pupil can dilate; the right eye mirrors x. Limbal ring ×0.48 over r .76-1. A shallow bowl ×(0.78 + 0.24 smoothstep(-.9, .9, side)), where side = iris position · (0.52, 0.85), the direction away from the light. A faint caustic adds (0.26, 0.20, 0.06) × the iris colour on that side, between the pupil and r .94. Near-black pupil with a faint warm lift. Iris blends into the sclera over r .955-1.045.
- Occlusion, warm: multiply by mix(1, (0.50, 0.38, 0.31), occ), occ = 0.72(1 - smoothstep(0, .60, t))^1.4 + 0.14(1 - smoothstep(0, 1.1, t)), t = depth below the upper lid edge (so it follows blinks); at least 0.28(1 - smoothstep(0, .26, height above the lower lid))^1.5.
- Rim: mix toward a skin tone, (0.30, 0.19, 0.13) at the top to (0.47, 0.34, 0.26) at the bottom, by 0.92(1 - d/9px)^1.6 with d from the G channel. No hard line.
- Socket: just outside the opening the fur darkens toward (0.58, 0.45, 0.37) by 0.62 × smoothstep(.05, 1, B)^1.5 × (1 - R), fading out as the lids close (blink .24-.42).
- Catchlights sit on a cornea: a sphere of radius 0.62 R whose centre moves 0.22 × the gaze, so reflections stay with the light. Key: a soft box at half vector (-0.401, -0.441, 0.803), a superellipse (exponent 4) in the tangent plane of the cornea normal, half extents 0.20 × 0.16, soft edge .78-1.04, a little brighter at its upper left, strength .97 left / .90 right, plus a broad wet sheen (n·H)^18 × .10. Fill: a tiny disc at (0.499, 0.339, 0.798), angular radius .035-.075, strength .32. All screen-blended.
Lids sit on the enclosing ellipse: upper edge U = mix(-1, .62, blink) × sqrt(1-x²), lower Lo = mix(1, .62, smoothstep(.25, 1, blink)) × sqrt(1-x²), so the lower lid rises only in a real blink. Above U, fur from just above the crease slides down (offset .24, band .3), shaded toward the rim, with a soft lash line (0.14, 0.08, 0.045). Lid shading and lash lines fade in over blink .02-.18 (lower lid .30-.60), so the open eye keeps the image's own lashes.
Contact shadow: a second quad at the feet: broad ellipse 330×46 at .30, two foot ellipses 118×17 at .42, a core 250×20 at .22, colour (0.36, 0.24, 0.09), lightening as the otter hops.

INTERACTION
- Pointer move or touch drag: the eyes aim at the pointer, the head follows more slowly.
- Take me home: a joy kick (14px hop with stretch, ears flick out, brows up, pupils widen), then the otter looks straight at you for 1.4s and blinks 0.5s after the click.
- Sign in twitches the right ear; the Wayward wordmark twitches the left ear.
- Pointer leaves the window: idle starts 0.5s later.

MOTION
Springs in fixed 1/120s steps, v += ((target - x)k - vc)dt: eye look point k 280 c 26; head look point k 110 c 18; look-at-viewer blend k 70 c 16; ears k 85 c 9, pushed by head-yaw velocity × 1.6 and by kicks; lean k 40 c 12 (±0.032 rad toward the pointer side); joy k 60 c 7.5 (kick 9); brows k 120 c 16; pupil k 90 c 14 (0.579, +.07 joy, +.02 viewer).
Head: yawN = tanh((hx - headX)/480), pitchN = tanh((hy - headY)/420), both × (1 - .85 viewer). Translate (12 yawN, 8 pitchN - 3 joy) px, parallax (20 yawN, 12 pitchN), roll .07 yawN + .008 sin(.9t) + .02 joy. Ears .09 rad per unit, plus .10 × joy outward. Brow lift 7.5px × brow, target .6 × pointer-above-head + 1.2 joy + .25 viewer.
Eyes: yaw = atan2(ex - eyeX, 640) - .22 yawN, pitch = atan2(ey - eyeY, 640) - .16 pitchN, soft-clamped .52 tanh(yaw/.52) and .36 tanh(pitch/.36), per eye so they converge. Looking down droops the upper lids up to .22 (smoothstep .06-.36 rad).
Blinks: 0.2s; close .06s, hold .025s, open .115s; every 2.8-5.6s at random.
Body: breathing .28Hz (x -0.2%, y +0.55%), hop scale x -0.6%, y +1.2%; tail sway .05 rad at .45Hz plus .6 × lean.
Numerals camera drifts with the head look point: x tanh(offset/half width) × 2.2 units, y × 1.1, so the 404 parallaxes behind the otter.
Idle after 4s without input, a 7s loop: 2.6s looking down at the map with a slow sway, then 4.4s looking at the viewer.

RECORDING MODE
?capture=1 adds is-capture to body, shows a 50px black arrow cursor with a white stroke, and turns off the button transitions. window.__ready() is true once images and fonts are loaded and the first frame is drawn. window.__seek(t) re-simulates the springs from 0 in 1/120s steps (no wall clock). 7.4s path, viewport fractions, smootherstep between keys with slight arcs: (.24,.745) at 0, (.815,.70) at 1.25, (.30,.30) at 2.40, (.884,.235) at 3.60 under Sign in, (.506,.598) at 4.95 on the map, the button at 6.22; press at 6.40 (pressed .16s), joy at 6.46, look at viewer from 6.48. Ear kicks at 2.93 (left) and 5.32 (right); blinks at 1.47, 4.02, 6.98.

QUALITY BAR
- 60 fps at DPR 2. The otter comes from one sharp still, so fur, whiskers, goggle rivets and map lines stay crisp at 2x and at rest.
- The gaze plainly follows the pointer anywhere on screen, head trailing the eyes, with no tearing at the head edge.
- The eyes sit in the face: warm sphere-shaded whites, a soft lid and brow shadow, a feathered rim, a catchlight on the cornea. Never a flat white disc with an ink outline.
- The numerals read as soft matte 3D with a soft contact shadow, never as flat text.
- Warm honey into white, no neon, no pills, nothing extra on screen.
```

### Asset prompts

#### otter.webp (835×1624, WebP with alpha)
The otter the shader rigs. Generated on white with any strong image model, then cut out and cleaned by code.

```text
Premium 3D animated-feature character render of a young sea otter explorer, our own character. Full body, standing upright on its hind feet, perfectly front-facing and symmetrical, head facing the camera straight on (no turn, no tilt). Both eyes wide open and looking straight into the camera lens, irises exactly centred in each eye, a gentle curious, slightly puzzled expression, small closed mouth.

It holds an unfolded aged parchment treasure map with both front paws at belly height, the map facing the viewer and slightly creased along its folds, torn soft edges, tea-stained cream paper (#E8D6B4) with hand-inked brown line work: a compass rose, a dashed travel route between small islands, tiny waves and one bold red X (#C8322B). No letters, no words anywhere on the map. The map sits below the chin and leaves the neck and the cream chest fur visible above it. Short flat otter tail visible beside the left foot, small dark feet on the floor.

Brass aviator goggles pushed up on the forehead: two round polished aged-brass rims with rivets, thick glass lenses catching a soft highlight, a tan stitched leather strap running behind small round ears. The ears are clearly separate from the strap.

Fur: dense, fine individually groomed strands, warm chestnut brown body (#8A5530), cream face, muzzle, cheeks and chest (#EAD5B6), dark espresso paws (#3A2316), glossy dark nose with a small specular highlight, fine white whiskers. Eyes: large, glossy and wet, warm amber irises (#C47A22) with a darker limbal ring and fine radial iris fibres, big black pupils, one crisp soft-box catchlight upper-left in each eye, a thin dark lash line around each eye.

Lighting: soft large key light from the upper left, warm fill from the right, a gentle rim light separating the fur from the background. Physically based materials, subsurface scattering in the ears, razor-sharp focus everywhere, no depth-of-field blur, no motion blur.

Camera: eye level, long lens (85mm look), no perspective distortion, the otter centred with its full body in frame, about 86% of the image height, generous even margins on all sides.

Background: a plain solid white background (#FFFFFF), no gradient, no floor, no shadow, no props, no other objects.

No text, no labels, no logos, no watermark, no frame. The otter will be cut out and placed on a warm yellow web page at large size, so the fur edges must be clean and crisp.
```

Made by code after generation (2400×3000): background removed with a local matting model; white fringe removed by un-mixing white from edge pixels, F = (C - (1 - a)) / a; cropped to the figure and resized with premultiplied Lanczos to 835×1624. Inside each eye opening the painted iris and catchlight were replaced with a clean white (gain 1.00 left, 0.93 right) and a rim shadow of 1 - 0.80 × (1 - d/7px)^2.2, so the page can draw a moving eyeball there.

#### otter-iris.webp (256×256, WebP)
The iris the eye shader wraps around the eyeball. Made by code from otter.webp's left eye, no image model: the iris was unwrapped to polar coordinates, the 45-135° sector below the catchlight was tiled round the full circle with mirroring, smoothed across angle and evened out in brightness, then wrapped back to a flat round iris with the pupil edge at 0.579 of the iris radius.

#### otter-eyes.png (977×311, PNG)
The eye mask. Made by code from otter.webp, no image model, at twice the shipped resolution over the eye area: R is the eye-opening coverage (a convex hull of the white and iris pixels, grown about 3px and lightly blurred), G is the distance inside the opening divided by 12px (drives the occlusion), B is a wider coverage, used where the lids close and for the soft socket shadow around the eye.
