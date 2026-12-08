## 03 · Corvale
> About 15,000 crisp triangles shape an anatomical 3D heart that beats in a real lub-dub rhythm; the triangles under your cursor burst outward on every beat and settle back, and scrolling opens the heart into a labelled exploded diagram of its chambers.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for a cardiology product called Corvale: a 3D anatomical heart drawn as instanced triangles in plain WebGL2, with a 2D canvas overlay for an ECG trace and diagram labels. No image assets; all geometry is generated in code at load. Fonts from Google Fonts: Instrument Serif (regular and italic), Geist 400/500, Geist Mono 400/500.

LOOK
- Light clinical studio. Body background: radial-gradient(ellipse 70% 80% at 58% 46%, #F8F9FB 0%, #EFF1F5 52%, #E3E7EC 100%), fixed. Ink #0F1623, secondary text #4A5363, muted #8A92A0, accent crimson #B8142F, cobalt #2A4BD7. No pills, no boxes, no borders.
- Nav (76px tall, side padding 6vw): left the wordmark "Corvale" in Instrument Serif 25px with a 15px downward-pointing crimson triangle mark (a thin ink outline of the same triangle offset 0.9px up-right at 55% opacity). Right, 36px gaps, Geist 13.5px #4A5363: "Monitor", "Chambers", "Clinicians", then "Start a scan →" in ink, weight 500, with a 1px ink underline that shrinks to 35% from the left on hover while the arrow slides 3px right (0.35s, cubic-bezier(.2,.8,.2,1)).
- Hero type is split around the heart: "Know your heart" top-left (left 6vw, top 12.5vh) and "by heart." bottom-right (right 6vw, bottom 17vh) in crimson italic. Both Instrument Serif clamp(64px, 6.9vw, 108px), letter-spacing -0.022em, line-height 0.95.
- Lede bottom-left (left 6vw, bottom 17.6vh, 300px wide): Geist 14.5px/1.58 #4A5363 "Corvale turns a week of wearable ECG into one living model of your heart: rhythm, chambers and flow, read by a cardiologist within a day." then the underlined link "Start a seven-day scan →" (14px).
- Second state (exploded): left column, left 6vw, vertically centred, 340px: Instrument Serif clamp(46px, 4.4vw, 66px) "Four chambers," and on a new line crimson italic "one rhythm.", then Geist 14.5px/1.6 "Open the model and every chamber lifts away on its own axis, so you can see where each beat starts, how it travels and what changed since last week."
- Foot: a hairline ECG trace runs from 6vw to (100vw - 6vw - 104px) with its baseline 50px above the bottom, and the live rate on the right: Geist Mono 26px tabular number (e.g. "62") plus "bpm" in Geist Mono 11px #8A92A0.
- A soft elliptical contact shadow (radial-gradient rgba(40,20,30,0.22) to 0) sits on the floor under the apex.

HEART GEOMETRY
Six parts, each a smooth union (polynomial smin, k = 0.06) of ellipsoids and tapered capsules. Axes: +x viewer's right, +y up, +z toward the viewer. Ellipsoids use the bound sdf k0*(k0-1)/k1, may be rotated about z by an angle a, and may taper (x and z divided by clamp(1 + tp*y/ry, 0.45, 1.6), so the bottom narrows to an apex).
0 Left ventricle: ellipsoid centre (0.22,-0.36,-0.08), radii (0.54,0.86,0.56), a 0.55, taper 0.34.
1 Right ventricle: (-0.12,-0.24,0.24), radii (0.52,0.68,0.40), a 0.50, taper 0.30.
2 Left atrium: (0.38,0.32,-0.40) radii (0.44,0.30,0.36); auricle (0.66,0.28,0.02) radii (0.22,0.12,0.14) a 0.5; two pulmonary veins from (0.70,0.38,-0.45) to (1.06,0.46,-0.50) and from (0.70,0.20,-0.45) to (1.06,0.12,-0.52), radius 0.075 to 0.068.
3 Right atrium: (-0.60,0.22,0.02) radii (0.36,0.44,0.40); auricle (-0.38,0.42,0.33) radii (0.24,0.13,0.15) a -0.4; superior vena cava (-0.66,0.50,-0.04) to (-0.64,1.30,-0.06) and inferior vena cava (-0.62,0,-0.12) to (-0.60,-0.64,-0.18), radius 0.14 to 0.135 (blue).
4 Aorta (red): ascending (-0.02,0,-0.05) to (-0.16,0.78,0) r 0.17; arch through (-0.04,1.08,-0.14), (0.28,1.08,-0.34), (0.42,0.74,-0.70); descending to (0.40,-0.40,-0.80) r 0.15 to 0.14; three branches rising to y about 1.5 (r 0.068, 0.058, 0.055).
5 Pulmonary artery (blue): trunk (-0.02,0.05,0.34) to (0.22,0.74,0.16) r 0.155; branches to (0.80,0.66,-0.20) and (-0.50,0.70,-0.32), r about 0.1.
Sampling: for each part, throw random points in its bounding box (count = 6400 x rough surface area), project each onto that part's surface with 12 gradient steps (tetrahedral gradient, eps 0.003, step clamped to ±0.4), keep it if |sdf| < 0.004, then Poisson-thin with a 0.0265 spacing on a hash grid. That gives about 14,900 points. A point is "inner" if it lies more than 0.012 inside any other part: inner points are hidden while the heart is closed and appear when it opens, so each chamber becomes a complete shell. Seeded generator mulberry32(41207).
Colours: muscle mostly #B8142F mixed toward #6E0D22, some toward #DC4560, a few #EE8C9B; atria slightly rosier; blue vessels #2A4BD7 / #1A2C8C / #6F86EE / #A3B3F4; red vessels #C81E3A to #6E0D22 with rose; inner faces #E8788A toward #DC4560. Ventricle points within 0.032 (in x,y, front only) of three coronary segments, (0.02,0.02)-(0.36,-0.55)-(0.62,-1.0) and (0.18,-0.26)-(0.62,-0.42), are coloured cobalt, so fine blue vessels run over the red muscle.

HOW IT RENDERS
One instanced draw of a unit equilateral triangle (vertices (0,1.1547), (-1,-0.5774), (1,-0.5774) with barycentrics) per point, billboarded in view space, rotated by a per-point tilt plus a slow sway. 26% of triangles are filled (size 0.0062-0.0092), the rest are outlines (size 0.0106-0.0146) drawn in the fragment shader from fwidth(barycentric) with line width 0.9*dpr + 0.3 px. Premultiplied alpha, blend ONE, ONE_MINUS_SRC_ALPHA, no depth test, transparent canvas over the CSS background. Camera: perspective 42 degrees, eye (0,0,5.4) looking at the origin; the heart is rotated by yaw/pitch, scaled and offset in the vertex shader. Shading: key light normalize(-0.45,0.6,0.66) scales colour 0.62 to 1.10, the rim darkens 45%, back faces fade toward the paper colour #F1F3F6 with alpha 0.07, front faces alpha 0.96, the far side of the heart is lightened by depth. Canvases use min(devicePixelRatio, 2).

THE BEAT
Rate starts at 62 bpm. Per frame the page keeps a beat phase (integral of bpm/60) and tau = seconds since the last lub. In the vertex shader, with a delay of (0.7 - y)*0.045 s so the beat travels from base to apex:
env(x) = (x/0.07)*exp(1 - x/0.07) for x >= 0; lubdub(t) = env(t) + 0.6*env(t - 0.30); pulse = lubdub(t) + lubdub(t + period).
Atria kick 0.16 s before the lub: atr = env(tau + 0.16) + env(tau + 0.16 - period).
Ventricles scale by 1 + 0.030*pulse, atria by 1 + 0.030*(0.85*atr + 0.25*pulse), vessels by 0.55*pulse. Triangles grow by 1 + 0.32*pulse and brighten 45% toward a lighter tint on each beat.

INTERACTION
- Cursor: an 8-sample trail (55 ms apart, radius 0.25 - 0.011*i in aspect-corrected NDC, power (1 - i/8)^1.4). Excitation e = max over samples of smoothstep(radius, 0, distance)*power, front faces only. burst = spring(t) + 0.55*spring(t - 0.30) (plus the previous beat), with spring(x) = sin(2*pi*x/0.46)*exp(-5.5x). Excited triangles move out along their normal by (0.05 + 0.36*max(burst,-0.3))*e^1.25, jitter a little, get pushed away from the cursor in screen space by (0.008 + 0.05*burst), grow by 1 + e*(0.5 + 1.45*burst) (filled ones x1.35), spin with the burst, turn solid #E61A38 (20% cobalt #294AD6; inverted on blue vessels) and about half the outlines fill in. So the patch under the cursor jumps outward on every lub and dub and springs back.
- Hovering the heart lifts the rate: bpm eases toward 62 + 12*hover (time constants 0.6 s for hover, 0.9 s for bpm), and eases back when you leave. The readout and the ECG follow.
- Scroll (260vh page, smoothed with 1 - exp(-6.5 dt)) opens the heart into an exploded diagram. Part offsets (heart units) at full open: LV (0.56,-0.30,-0.14), RV (-0.46,-0.38,0.44), LA (0.56,0.36,-0.30), RA (-0.56,0.26,0.12), aorta (-0.10,0.56,-0.20), PA (0.28,0.42,0.40); each part starts with a stagger (0, 0.04, 0.10, 0.12, 0.18, 0.20) and eases with easeOutBack (overshoot 1.25) over 0.66 of the scroll. The heart also moves right (offset x 0.30 to 1.00, y -0.24 to -0.12), scales 1.0 to 0.78, yaws +0.42 and pitches +0.08. Every part keeps beating and still bursts under the cursor while open.
- Nav links smooth-scroll to the closed or open state. Touch drags work through pointer events.

OVERLAY
- ECG: a 5-second window drawn every 0.75px. For each x, find the beat phase at that past time from the history, tau = fract(phase)*period (wrapped below -0.38*period), and draw y = base - 30*ecg(tau), where ecg is a sum of gaussians: P 0.12 at -0.17 (sigma 0.028), Q -0.10 at -0.026 (0.009), R 1.0 at 0 (0.012), S -0.26 at 0.026 (0.010), T 0.26 at 0.27 (0.052). Stroke 1.25px with a gradient from transparent ink to 85% ink; a crimson head dot (2.6px with a 7px 16% halo) rides the newest point.
- Labels appear over the last third of the scroll: a 2.4px ink dot on the part surface (anchor points projected onto each part's sdf at load), a 46px hairline leader that grows out horizontally, and Geist 500 12.5px text: "Aorta", "Right atrium", "Right ventricle" on the left; "Pulmonary artery", "Left atrium", "Left ventricle" on the right. Anchors are projected with the same transform as the shader every frame.
- Text: hero lines slide 46px apart (up / down) and fade over scroll 0.02-0.32; the second block fades in over 0.50-0.86 rising 26px.

MOTION
Idle: yaw -0.16 + 0.07*sin(0.45t), pitch 0.05 + 0.02*sin(0.37t + 1). With no mouse, a ghost cursor circles slowly over the heart at 60% power so the page is alive on load. Cursor follows with 1 - exp(-16 dt); power eases with 1 - exp(-5 dt).

RECORDING MODE
With ?capture=1, add "capture-mode is-capture" to body, show a scripted arrow cursor, and expose window.__ready() (true once fonts load) and window.__seek(t), a pure function of t for a 7.0 s clip. The bpm history is precomputed in fixed 1/240 s steps from t = -6 s (hover drives bpm), then shifted so a lub lands at t = 0.12 s. Cursor keys (time, x, y as viewport fractions): 0 (0.64,0.62), 0.95 (0.62,0.45), 1.9 (0.50,0.62), 2.8 (0.43,0.42), 3.5 (0.59,0.36), 4.3 (0.86,0.25), 5.8 (0.86,0.25), 6.55 (0.70,0.70), with smoothstep easing and a small bow. Power is 1 until 3.55 s, off by 4.15 s, back on from 6.0 s. Scroll = smoothstep(3.6, 5.7, t). So: bursts on the heart from frame 0, bpm climbing from 62 to about 73, the heart opens into labelled chambers, then the cursor bursts the open left ventricle.

QUALITY BAR
- 60 fps at DPR 2 on a laptop; triangles stay crisp, one-pixel outlines, no blur.
- The heart must read as anatomical at a glance: tapered ventricles with an apex, atria with auricles, aortic arch with three branches, blue venae cavae and pulmonary artery.
- The beat must read as a double thump (lub, then a smaller dub) and the ECG spikes must line up with it.
- The burst must spring out and settle back, never drift away.
- No glow, no neon, no beige; calm light paper, ink and crimson.
```

### Asset prompts

- No image files. The heart, its sample points, normals, colours and coronary lines are generated in code at load from a seeded random generator (seed 41207), using the part shapes described above. The ECG trace is drawn from a sum of gaussians.
