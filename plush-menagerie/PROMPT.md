## 10 · Lazuli Figures
> A designer-toy shop hero where three glossy figures stand on a terrazzo studio turntable: drag, scroll or tap a figure and the table spins it to the front, each figure turning for real as it travels, with the wall colour, a giant serif name and the key light following along.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that shows a toy studio's hero: three collectible figures standing on a lit terrazzo turntable that you spin by dragging. Plain DOM + one 2D canvas. Fonts from Google Fonts: Instrument Serif (regular + italic), Geist (400, 500) and Geist Mono (400, 500). It loads assets/platter.webp and, per figure, assets/<name>/still.webp plus assets/<name>/y01.webp … y47.webp (names: ripple, nimbus, moss).

LOOK
- Full-viewport hero, no scrolling. Everything sits in a 1440x900 design frame scaled by max(innerWidth/1440, innerHeight/900) and centred, so it covers the viewport.
- Seamless studio wall: radial-gradient(110% 90% at 50% 34%, light 0%, mid 48%, dark 100%). Each figure owns a colour world:
  Ripple (sea otter): wall #E2AA62 / #BE803C / #784A1E, giant name #F4C484.
  Nimbus (polar cub): wall #465076 / #282E4A / #121526, giant name #56618C.
  Moss (tree frog): wall #BE84A2 / #925878 / #5A3048, giant name #CE9CB6.
- Giant name behind the turntable: Instrument Serif italic 318px, letter-spacing -0.025em, centred, top 96px of the design frame, tone-on-tone in the figure's name colour. The front figure overlaps it.
- Top bar (padding 34px 56px): left wordmark "Lazuli figures" in Instrument Serif 30px ("figures" italic at 78% opacity); right nav "Figures", "Studio", "Journal", "Bag (0)" in Geist 13px 500, 34px gaps.
- Bottom-left spec (left 56px, bottom 50px): a Geist Mono 11.5px line (tracking .06em, 72% white) followed by a 36px hairline, then Geist 15px, line-height 1.45:
  "No. 01 — Sea otter" / "Mint vinyl under a clear coat. 18 cm, edition of 300."
  "No. 02 — Polar cub" / "Hand-groomed white flock. 17 cm, edition of 240."
  "No. 03 — Tree frog" / "Lime resin, high gloss. 14 cm, edition of 300."
- Bottom centre: a double arrow and "Drag to turn" (12.5px, 78% white). Bottom-right: a 34px dial (circle, 24 ticks, a needle that turns with the table) and a Geist Mono readout of the table angle, "000°" … "359°".
- Turntable (design px): top centre (720, 688), radius 540, seen at an ellipse ratio K = 0.19, 30 px thick. Top = honed pale grey terrazzo, side = satin graphite band.

ASSETS
- platter.webp (2048x2048): square terrazzo texture, see asset prompts.
- <name>/still.webp: the sharp figure cut-out, resampled to 2x of the figure's crop box, pixel-registered with the frames.
- <name>/yNN.webp: RGBA frames of the figure turning on its own axis, NN x 7.5 deg (y01-y47), cut from an image-to-video turntable clip and cropped to one box per figure: ripple 651x885, nimbus 585x849, moss 618x700 (clip pixels). The still stands in for y00.
- Inline META per figure: crop w/h and the pivot (spin axis x, ground row y) inside the box: ripple (314.8, 853), nimbus (287.5, 828), moss (307.5, 684). Computed offline from the alpha.

HOW IT RENDERS
- One canvas covers the viewport at min(devicePixelRatio, 2); setTransform maps design px to device px. Draw order each frame:
  1. Plinth floor shadow: radial ellipse under the table (black .30 to 0, radius 1.14R, squashed by 1.25K), shifted opposite the key light.
  2. Side band: the lower half of the top ellipse joined to the same ellipse 30 px lower. Horizontal gradient #17181B → #3A3C41 → #7B7E85 (at the key light's x) → #3A3C41 → #141518, a bottom darkening, then the wall's mid colour at 60% in soft-light.
  3. Top: translate to the centre, scale(1, K), clip a circle of R, rotate by the table angle and draw the terrazzo over 2R. Over it: the wall light colour at 30% in multiply (bounce), a white pool (.26 → 0) under the key light, a rim darkening (radial .78R → R, 0 → .22 black) and a back-to-front shade. A 1.3 px white chamfer line along the front lip, brightest at the light.
  4. Contact shadows for each figure: two radial ellipses (squashed by 1.9K) at its foot, ambient radius .62 x footprint at .30, core .36 x footprint at .62, both shrinking and fading as the figure lifts.
  5. Figures, sorted back to front.
- Figures sit at orbit radius 316 on the table. Figure i has a home angle phi = 0, 120, 240 deg; its on-table angle is a = phi + theta. Position x = 720 + 316 sin a, y = 688 + 316 K cos a; depth z = cos a; scale = 0.56 x (0.64 + 0.36 (1 + z) / 2).
- Each figure turns with the table: its view yaw = -(a + idle yaw). Index p = yaw / 7.5 mod 48; frames floor(p) and the next are crossfaded with w = smoothstep(.25, .75, fract(p)): first layer source-over at 1-w, second 'lighter' at w, so two RGBA frames sum to a true crossfade without ghosting. Index 0 is the sharp still, so a figure at rest in front is crisp.
- Each figure is painted into its own offscreen canvas (crop box x 0.56 x 1.08 x scale x DPR) and only repainted when its frame, blend, haze or tint changes. In the offscreen, after the frames, 'source-atop' adds the wall's mid colour as bounce light (bottom 34% → 0 at 65% height) and a depth haze of 0.30 x (1 - (1+z)/2).
- Wall, name and spec mix with the table angle: weight per figure = smoothstep(.28, .72, 1 - |a|/120), normalised, and the wall's three colours are mixed by those weights. Each giant name moves translateX(a/120 x 340 px) with opacity (clamp(1 - 1.35|a/120|))^2; each spec fades with clamp(1 - 2.2|a/120|) and rises 8 px.
- Key light: a 1100px soft-light radial disc (white .55 → .18 → 0) follows the pointer (eased, rate 7/s); it also shifts the wall gradient centre by ±6% / ±4%, the platter's light pool, the side band's highlight and the shadow offsets.
- First paint is immediate: the wall colour is in the CSS, the canvas draws a flat plinth until the texture decodes, and the images load stills first, then the 120/240 deg rest views, then every 4th, then the rest. A figure always draws the nearest loaded yaw frame.

INTERACTION
- Drag anywhere on the stage: theta follows the pointer at 0.22 deg per design px. On release the table projects 0.16 s of the release velocity and snaps to the nearest multiple of 120 with a spring that starts from that velocity.
- Wheel (either axis, |delta| ≥ 4, 650 ms lock) and arrow keys step one figure. A tap (no movement) on a back figure spins it to the front.
- Autoplay steps one figure after 6 s without input.

MOTION
- Table spring: damped, omega 8.6 rad/s, damping ratio 0.6, x(t) = e^(-zeta w t)(x0 cos(wd t) + ((v0 + zeta w x0)/wd) sin(wd t)).
- The front figure starts a small idle move 0.35 s after the table settles (fades in over 0.25 s): Ripple glances, yaw ±21 deg on a 1.6 s sine (using the turn frames) with a 0.6% breathe; Nimbus waddles, rotating ±3.4 deg about its foot on a 0.92 s cycle and lifting 7 px per step; Moss hops: crouch (scaleY -7%, scaleX +5%) for 0.14 s, a 54 px parabolic hop from 0.18 to 0.62 s with a 5% stretch, a landing squash to 0.86 s, its shadow shrinking while airborne. Idle repeats every 3.4 / 3.0 / 2.6 s.

RECORDING MODE
?capture=1 adds body.is-capture and shows a soft white 22 px dot cursor. window.__ready() turns true when the texture, fonts and all 144 images have decoded. window.__seek(t) renders a pure function of t on a 6.53 s loop: the cursor rests on the table while Ripple glances, presses at 0.55 s and drags left 360 px until 1.15 s (theta follows to -79 deg), releases with velocity and springs to -120 (Nimbus); Nimbus waddles 2.0-3.0 s; a wheel step at 3.05 s springs to -240 (Moss); Moss hops at 3.98 s; at 4.80 s the cursor taps the back-right otter and the table springs to -360 (Ripple), whose glance starts at 5.62 s and wraps into frame 0. The key light follows the cursor 0.14 s behind.

QUALITY BAR
- 60 fps at DPR 2: per frame only the canvas, a few transforms and colours change; nothing decodes during playback.
- Figures are clean cut-outs with no grey rim on any wall colour, lit by the wall's bounce, and they stand on the stone with contact shadows. The table's stone visibly turns; the figures turn with it and show their sides and backs.
- No pills, no step numbers, no badges; colours stay calm and deep (no beige, no neon).
```

### Asset prompts

#### platter.webp (2048×2048, WebP)
The turntable's top surface; drawn rotated and squashed to an ellipse, then lit in code.

```text
Flat top-down orthographic material texture photo of honed terrazzo stone, square, filling the entire frame edge to edge. Base: pale cool dove grey #CFCFCF cement matrix with a fine soft grain. Scattered chips of different sizes (2 to 14 mm at a 40 cm field of view): white marble, light warm grey, mid grey, a few charcoal chips and a very few muted slate-blue chips, irregular angular shapes, evenly distributed, moderate density, honed matte satin finish. Completely even, flat, shadowless lighting with no vignette, no reflections, no gradient, no perspective. No text, no labels, no logos. It will be used as a tileable surface texture for a rotating turntable platter on a website, drawn at about 1:1.
```

#### ripple/still.webp, nimbus/still.webp, moss/still.webp (2x crop box, WebP with alpha)
The sharp front view of each figure, made in two steps (generate, then move it onto a flat grey backdrop), then cut out.

```text
Step 1, 1440x2560: Glossy collectible designer-toy figurine, 3D CGI render, Pixar-quality, soft vinyl and resin materials with clear-coat specular highlights and gentle subsurface softness. Vertical 9:16 portrait frame. Straight-on FRONT view, camera at the figure chest height, 50mm lens, no perspective distortion. The figure is centred horizontally and its full body fills about 64% of the frame height, with its feet resting on an invisible ground line at 82% of the frame height; wide empty margin on every side so it can rotate without leaving the frame. Background: one perfectly flat, even, seamless neutral studio grey #8E9298 filling the whole frame edge to edge: no floor, no horizon, no gradient, no vignette, no props, no shadow, no turntable. Lighting: neutral white studio light, large soft key from upper left at 45 degrees, soft fill from the right, thin bright rim light from behind. Sharp focus everywhere, crisp clean silhouette edges, high detail. No text, no labels, no logos, no watermark. It will be cut out and placed on a rotating studio turntable on a website. Subject (one per figure):
- ripple: a chubby glossy mint-teal sea otter (mint teal #7FD6CF body, cream #F3EEDB belly and face, dark nose, round shiny black eyes, long tapered tail), STANDING upright on its two hind feet in a calm proud idle pose, both front paws held together at its chest, long tail curled around on the ground beside its feet, gentle closed-mouth smile, looking straight at the camera.
- nimbus: a fluffy white polar bear cub toy (dense soft white groomed fur, black button eyes, small black nose, soft pink-grey paw pads), STANDING upright on both hind feet, feet slightly apart and flat on the ground, one front paw raised to shoulder height in a small friendly wave, the other arm relaxed at its side, small happy smile, looking straight at the camera.
- moss: a glossy lime-green tree frog toy (lime #9BD12E back, pale cream-yellow belly, orange toe pads, big glossy black-and-gold eyes, wide smile), SITTING upright on its haunches, front legs straight down with hands flat on the ground between its feet, chest lifted, calm content smile, looking straight at the camera.

Step 2, same size, with the step-1 image as reference: Edit the reference image. Keep the toy figure exactly as it is: identical pose, shape, size, position in the frame, colours, materials and details. Change ONLY the background: replace the white with one perfectly flat, even, seamless mid-grey studio colour #7C8189 filling the entire frame edge to edge, no gradient, no vignette, no floor, no horizon, no shadow. Light the figure as if it stands in that grey studio: soft neutral key light from upper left, thin rim light from behind, a faint grey bounce on the underside. Vertical 9:16, same framing. No text, no labels, no logos.
```

Cut out with a local background remover, fill any holes in the matte, remove the grey from the soft edges, then resample into the figure's crop box at 2x.

#### <name>/y01.webp … y47.webp (crop box, WebP with alpha)
47 views per figure, 7.5 deg apart, from one video clip per figure; the page crossfades between them as the table turns.

```text
Image-to-video model, 9:16, 8 s, 720p. Start frame: the step-2 grey-backdrop image above.
Product turntable shot. The toy figurine stands (moss: sits) on a hidden motorised turntable that rotates it one full 360-degree turn, smoothly and at a perfectly constant speed across the whole clip: it starts facing the camera, turns to show its left side, then its back, then its right side, and ends facing the camera again. The figurine is a rigid solid toy and stays completely frozen in its pose: no limb movement, no blinking, no expression change, no bouncing (moss: no hopping). Locked-off static camera, no zoom, no camera move, no cuts. The figure stays centred at the same size. The flat plain grey studio backdrop stays perfectly even and unchanged: no turntable visible, no floor, no shadow, no props. Fixed soft studio lighting. Clean, sharp, high-quality 3D product render.
```

Find the frame where the turn completes (frame 176 for ripple and nimbus, 170 for moss, at 24 fps), sample 48 frames evenly over the turn, cut each out the same way as the still, and crop all of them to one shared box.
