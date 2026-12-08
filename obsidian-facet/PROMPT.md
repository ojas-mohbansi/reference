## 09 · Teselle Pond
> A sunlit floor of thick iridescent glass blocks seen in perspective: move the pointer and ripples run through it so each block tilts, catches the sun and flashes a rainbow; click to drop a stone and send a ring out, all the way into the headline.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for "Teselle", a maker of iridescent glass tiles. The hero is a floor of thick glass blocks seen by a tilted camera, ray-cast in one plain WebGL2 fragment shader. The ripple field is computed in JavaScript and uploaded each frame as a small float texture. There are no image files: the pool floor and its caustic light are procedural. Load Instrument Serif (regular and italic) and Geist (400, 500) from Google Fonts.

LOOK
- Page background #F2F4F6, ink #0E141A. The page is a fixed full-viewport column: a 68px top bar, the pond (flex 1, edge to edge, no frame or rounded corners, fallback background #2C4A50) and a 236px bottom band.
- Top bar: padding 0 56px, three-column grid. Left wordmark "Teselle" in Instrument Serif 27px, letter-spacing -0.01em. Centre nav in Geist 13px #56616B with 34px gaps: Surfaces, Pools, Studio, Journal. Right "Contact" in the same style. Hover turns links #0E141A.
- Bottom band: padding 34px 56px 40px, grid columns 1fr 300px 220px, 56px column gap, items aligned to the bottom.
  - Headline "Light, laid flat." with "laid flat." in italic: Instrument Serif 400, clamp(64px, 7.2vw, 108px), line-height 0.92, letter-spacing -0.018em, no wrap.
  - Copy in Geist 14px / 1.6, #5A6570: "Thick-cut glass tiles with a thin film of colour, for floors, pools and quiet rooms. Each one leans into the light on its own."
  - Right column, right-aligned: a dark pill button "Order a sample set" (44px tall, radius 22px, padding 0 24px, #0E141A, text #F4F6F8 Geist 500 13.5px, hover #24313C) and under it a text link "See the range" (13px #36414B, 1px bottom border rgba(14,20,26,0.22)).
- The pond: a floor of square aqua glass blocks receding into the distance like a sunlit pool. You can see each block's top face and the near side wall that shows its thickness. Dark teal cement joints run between them, and a moving caustic light network shows through every block from the floor below. Far blocks catch a glitter path of sun near the top left. When a ring passes, the blocks along its crest tilt, brighten, catch the sun and show a thin-film rainbow (magenta, blue, green, gold bands) sweeping across each face. The water behind the crest stays calm.

HOW IT RENDERS
- World units are px at the screen centre. Blocks are 104 square with 10 joints (pitch 114), 24 thick, corner radius 10.
- Camera: pitch 0.80 rad below the horizon (SA = sin, CA = cos), focal length FOC = 1.35 x pond height, height HC = FOC * SA above the joint plane z = 0.
  - Ray for a pond pixel: u = (x - w/2) / FOC, v = (h/2 - y) / FOC, d = normalize(u, CA + v SA, -SA + v CA).
  - The same mapping in JS (hit the plane z = 0) turns pointer and letter positions into world positions.
  - The grid is offset so one block is centred under the pond centre.
- Tile state texture: RGBA32F holding one texel per cell for the visible trapezoid plus the type band below it (screen y up to pond height + 320), read with texelFetch. Cells outside it are at rest.
  - r = height h; g/b = tilt = -grad(h) * 7.0, by central differences over +/-10.
- Ripple field (JS, a pure function of time and a source list [x, y, t0, amp, kind]). For age = t - t0, r = distance and x = r - c * age:
  - env = exp(-x^2 / (2 sigma^2)) * exp(-age * decay) / sqrt(1 + r / 300) * min(1, age / 0.10);
  - sigma is sigma_front (ahead of the crest) or sigma_back (behind it), so the leading crest is sharp and the tail short;
  - h += amp * env * cos(2 pi x / lambda).
  - Wake: c 300, lambda 210, sigma 46 / 80, decay 1.7, life 2.4 s. Stone: c 340, lambda 250, sigma 50 / 120, decay 0.26, life 6 s, amp 2.0.
  - The pointer also lifts nearby blocks: + 0.22 * lamp * exp(-d^2 / (2 * 70^2)).
- Fragment shader, per pixel:
  1. Intersect the ray with the top plane z = 24 and find the cell and its rounded-box SDF dT. Footprint pw = t / (FOC * dpr) * (1 + 0.6 |d.y / d.z|). If dT < pw, shade the top face.
  2. If dT > -pw, march the ray from the top plane down to z = 0 in 10 steps, then bisect 6 times. Hitting a block gives its side wall, with the normal from the SDF gradient; otherwise you reach the joint.
  3. Blend top and below by smoothstep(-pw, pw, dT) for clean edges at any distance.
- Top face shading:
  - Normal: bevel 6 (roll = (1 - clamp(-d / 6, 0, 1))^2, gradSDF * roll * 1.4), plus the tile tilt, a +/-0.005 seeded per-tile variance, and a slight dome (q / 52 * 0.045, at 12% for shading and 100% for the glint).
  - Fresnel F = 0.04 + 0.96 (1 - N.V)^5.
  - Transmission: refract(d, N, 1/1.5) down 24 units to the floor; sample the floor at that point shifted by tilt * 140 (the light moves under a leaning block); tint by pow(vec3(0.86, 0.97, 0.95), path * 1.4 + roll * 3).
  - Pool floor: rgb(0.25, 0.53, 0.59) + rgb(0.55, 0.52, 0.42) * 0.55 * min(caustic, 1.4). The caustic is the classic tileable five-iteration warped-sine water caustic (uv = world / 430, time = t * 0.32 + 23, result pow(1.17 - c^1.4, 8)).
  - Sky in reflections: below the horizon rgb(0.22, 0.32, 0.35). Above, mix rgb(0.90, 0.94, 0.96) to rgb(0.36, 0.53, 0.64) by R.z^0.55, plus a low sun SUN = normalize(-0.30, 0.80, 0.40): pow(dot, 900) * 9 + pow(dot, 60) * 0.45 + pow(dot, 8) * 0.10, warm white.
  - Thin film:
    - lean = |tilt|, sheen = smoothstep(0.012, 0.085, lean);
    - thickness = 300 + 2600 lean + 170 * dot(q / 52, tiltDir) * sheen + 50 * rand nm, so the bands sweep across the face along the lean;
    - film = 0.5 + 0.5 cos(2 pi * 2 * 1.38 * thickness * cos(theta_t) / (650, 532, 450));
    - reflection tint = mix(1, film * 1.28, 0.08 + 0.55 sheen).
  - Composite:
    - col = mix(transmission, sky(R) * tint, clamp(1.5 F + 0.06 + 0.26 sheen, 0, 0.95));
    - add (film - 0.5) * sheen * 0.10;
    - multiply by 1 + 0.16 * clamp(h, -1, 1) (crests brighten);
    - add a sun glint pow(dot(Ndome, normalize(SUN + V)), 700) * 1.1 (warm white, 35% film);
    - add the cursor lamp at (pointer, 240 up): pow(N.H, 40) * 0.20 tinted plus pow(N.H, 500) * 0.35 white, each times a 230-unit gaussian falloff;
    - add a bright polished lip at 1.2 units inside the edge.
- Side wall: thick glass seen edge-on, mix rgb(0.03, 0.20, 0.21) to rgb(0.30, 0.68, 0.66) by (z / 24)^1.6, Fresnel sky reflection at 80%, and a bright arris line along the top.
- Joint: rgb(0.24, 0.38, 0.40) with ambient occlusion smoothstep(0, 6, sdf), a sun shadow (test the block SDF at three heights along SUN.xy / SUN.z, darken 45%) and a little caustic light where unshadowed.
- Aerial depth: blend toward rgb(0.80, 0.88, 0.91) by up to 30% between ray lengths 900 and 2600. Add +/-0.5/255 dither. Backing store = pond size x min(devicePixelRatio, 2).

INTERACTION
- Pointer move over the pond: the lamp follows with 1 - exp(-dt * 9.5) damping and fades in and out (rate 4/s) on enter and leave. Every 26 world units of travel (at least 30ms apart) add a wake source with amp = clamp(speed / 2600, 0.10, 0.30).
- Pointer down drops a stone (amp 2.0) at the world point under the pointer. Sources expire after their life; keep at most 140.
- Original detail: the field carries on past the pond edge into the type. Each headline letter is an inline-block span with a world position (projected through the same camera). Every frame it gets translateY(-clamp(h, -1.2, 1.2) * 14px) rotate(dh/dx * 240deg), so a ring lifts the letters one after another. Re-measure on resize and after the fonts load.

MOTION
- One rAF loop: rebuild the tile texture on the CPU, upload it, draw one full-screen triangle strip. The caustic floor animates with time. It costs about 3 ms per frame at DPR 2.

RECORDING MODE
- With ?capture=1 the body gets class is-capture, which shows a scripted dark arrow cursor (#0E141A fill, white 1.7px stroke). Without that class the cursor stays hidden.
- window.__ready() returns true after document.fonts.ready. window.__seek(t) is a pure function of t over 6.5 s, and the caustic time is t.
- Cursor path: Catmull-Rom through pond fractions with a cubic ease inside each span: (-1.10 s: 0.06, 0.80), (0: 0.18, 0.62), (0.80: 0.36, 0.48), (1.05: 0.415, 0.53), (1.40: 0.425, 0.545), (2.40: 0.60, 0.40), (3.00: 0.70, 0.50), (3.45: 0.71, 0.515), (4.75: 0.52, 0.80), (6.50: 0.28, 0.64). The path starts before 0 so frame 0 already has a wake.
- Wake sources are rebuilt on every seek by walking the path in fixed 1/30 s steps with the same 26-unit rule. Stones drop at 1.12 s and 3.20 s at the cursor, with a 0.32 s cursor press (scale down 16%). The lamp trails the cursor by 0.08 s.

QUALITY BAR
- 60 fps at DPR 2. On mute, a click must read within a second as a circular ring (an ellipse in perspective) running across the floor: crest tiles lit and rainbowed, calm behind.
- The blocks must read as thick glass: visible side walls, refracted moving caustics underneath, joint shadows, one consistent sun.
- The rest state is calm: no colour on still blocks. Sheen appears only where blocks lean.
- No labels, badges, pills or extra text on the pond. Seeded variance only, no Math.random in capture mode.
```

### Asset prompts

- No image files. The blocks, glass, thin-film sheen, sky, sun and the caustic pool floor are all drawn in a WebGL2 fragment shader; the ripple field is computed in JavaScript from the pointer's path and clicks.
