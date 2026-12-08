## 05 · Roost
> A dusk alarm-app home screen where 3,000 starlings swirl across the sky, fold themselves into the current time, and scatter around your cursor like a hawk.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that is the home screen of an alarm and sleep app called "Roost". It uses one full-screen 2D canvas, plain JavaScript and two Google Fonts: Figtree 400/500/600 and Newsreader 500. It loads no images. The dusk lake scene and the birds are drawn in code.

LOOK
- The canvas fills the screen with a painted lake at dusk. At load the scenery is painted twice into offscreen canvases: a dusk version and a night version, with the same shapes and a different palette. Each frame draws the dusk layer, then the night layer at alpha n (the night amount, 0 to 1).
- The sky runs from the top down to the lake line at 80% of height. Dusk stops: #2C3768, #4F5389 at 30%, #8F7AA6 at 55%, #CE9DAA at 70%, #EDB89E at 78%, #F6CBA2 at the horizon. Night stops: #0C1230, #1B2654, #2E3C74, #46538A, #5D6699, #6E73A4. At dusk the set sun lights the horizon at 30% width: a radial gradient of radius 0.7H from rgba(255,222,180,0.55) to clear.
- Three mountain ranges are made with 1D midpoint displacement (257 points). Their bases sit at 73.5%, 76.5% and 79% of height, with heights of 11%, 7.5% and 5%. Each is a mix of a haze colour (#E9B2A6 dusk, #56609A night) and a dark colour (#211C36, #0B0E22) at depth 0.22, 0.42 and 0.64, and lightens 45% towards haze at its foot. Each range also gets a mist band 5% of height tall at alpha 0.22.
- A conifer tree line (150 small triangular tips in clusters) sits on the far bank at the lake line.
- The lake takes 13% of height. It is the scene above, mirrored in rows 1.5 px tall: row y samples source y = horizon - y(1.6 + 1.2k), where k is depth into the lake, and is shifted sideways by sine ripples that grow towards the viewer. It is tinted with #3A3460 / #141A3A from alpha 0.28 to 0.72 and has 90 faint ripple hairlines. Below it is a dark near bank (#100E1E / #05060F).
- There are six stratus cloud bands: two high wisps at 13% and 19% of height and four low bands between 58.5% and 70%. Each band is 46 horizontally stretched radial blobs, with a darker body (#7C6C98 / #26305E) above a lit underside (#FFC9B0 / #5E6AA0). A sine envelope breaks each band into drifts. The clouds sit on a canvas 1.25 x the screen width that drifts left at 7 px/s.
- A 256 px seeded noise tile sits over the painted layers at alpha 0.04 to stop banding.
- Stars: 170 seeded points in the top 55% of the screen. Nine are visible from the start at 35% strength, and the rest appear once n passes 0.3. An evening star sits at (78% width, 16% height).
- 46 short sun glints flicker on the lake below the sunset and fade with (1 - n). 26 village lights on the far shore, between 58% and 88% of width, switch on one by one as night falls. Each light has a warm 1.5 px dot, a 7 px glow and a vertical reflection streak in the water.
- 150 reeds fill the two bottom corners, within 30% of width from each edge. They are 5% to 21% of height tall and 0.8 to 2.1 px wide, 22% of them have cattail heads, and they sway with sin(1.1t + phase).
- Header, 34 px from the top with 48 px side padding: "Roost" on the left in Newsreader 500, 26 px, letter-spacing -0.015em. The date "Monday, 7 December" on the right in Figtree 13 px.
- One glass panel holds the alarm controls. It is centred 52 px above the bottom edge, 452 px wide, with 22 px radius, background rgba(20,22,48,0.5), backdrop-filter blur(22px) saturate(1.25), a 1 px inset hairline rgba(255,255,255,0.11) and a soft drop shadow.
  - Top row: "Next alarm" (12.5 px) over "06:30" (Figtree 400, 46 px, tabular numbers). On the right: the weekday letters M T W T F S S (11 px, weekend letters at 34% opacity) above "Rings in 13 h 06 min", which is computed from the clock.
  - A 1 px hairline divides the rows.
  - Bottom row: "Wind down" (15 px, 500) with the line "Dim the screen and play rain from 22:15". When the switch is on, the line becomes "Screen dims at 22:15, then 40 minutes of rain". On the right is a 46 x 28 switch: track rgba(255,255,255,0.16), on fill #A9B9FF, white 22 px knob.
- Text colours: #F4F3FA, with secondary text at rgba(236,235,248,0.62). Nothing else is on screen.

HOW IT RENDERS
- Canvas at min(devicePixelRatio, 2). The simulation runs in CSS pixels with a fixed 1/60 s step and a seeded mulberry32 generator (seed 8605).
- 3,000 birds, stored in Float32Arrays: position, velocity, a home offset, a lag, a flap phase and rate (11 to 17 rad/s), and a size (1.8 / 2.5 / 3.2 px for the far, mid and near buckets: 28%, 42% and 30% of the birds). 10% are loose edge birds.
- Home offset: u = random^1.05 at a random angle; x = u cos a, y = 0.46 u sin a + 0.42x^2 - 0.18 + 0.16 sin(4.2x). That gives a folded crescent. lag = 0.25(x + 1) + 0.12 random, so the back of the flock follows later and density waves travel through it.
- Swirl target at t' = t - lag:
  - centre cx = 0.5W + 0.27W sin(0.43t' + 0.4) + 0.06W sin(1.1t' + 2), cy = 0.40H + 0.11H sin(0.71t' + 1.2);
  - radii rx = 0.27W(1 + 0.26 sin 0.53t'), ry = 0.27H(1 + 0.42 sin(0.61t' + 1));
  - bend: x += 0.03W sin(3oy + 0.9t'), y += 0.075H sin(2.6ox + 1.25t');
  - rotate by 0.42 sin(0.33t' + 0.5) + 0.12 sin(0.9t').
  Steer with a damped spring: a = 0.0029(target - p) - 0.072v. Cap speed at 10 px per step.
- Separation on a 9 px grid: neighbours within 6.5 px push apart with force 0.09(1 - d/r). The radius shrinks to 3 px while the numerals hold.
- Numerals: draw "HH:MM" in Figtree 500 at min(0.21W, 0.4H) px, centred at (W/2, 0.4H), on an offscreen canvas. Sample a jittered grid with spacing sqrt(filledArea / 3120) inside the glyphs, and trim or pad to exactly 3,000 points. To assign birds to points, sort both by x, cut into columns of 48, and pair them by y inside each column.
- Formation spring: a = 0.016(goal - p) - 0.21v. The goal wobbles 0.9 px, or 7 px for loose birds, which feathers the edges. The weight w eases in over 0.9 s and out over 0.4 s, and acceleration = (1 - w) swirl + w formation.
- Release: each bird gets an outward kick of 2.2 to 4.4 px per step from the numeral centre, a 2.4 tangential spin and a lift of -1.2.
- Each bird is a shallow V seen from below, drawn in one path per depth bucket. Its heading is the velocity plus (1.6w, -0.25w), so held numerals face into the wind. Flap f = |sin(phase + t x rate x (1 - 0.45w))|. Half wingspan = size(0.22 + 0.78f)/2. Strokes are 1.05 / 1.35 / 1.7 px in rgba(20,20,40,0.5), rgba(14,14,30,0.78) and rgba(9,9,22,0.95). The flapping makes the flock shimmer.

INTERACTION
- The pointer is a hawk. Within 195 px it pushes birds away with force 4.4(1 - d/195)^2, plus 35% sideways, so they peel off in a curl. This works on the swirl and on held numerals, which refill once it passes. The effect eases in and out as the pointer enters or leaves. Touch works through pointer events.
- Wind down is a button with role="switch" and aria-checked. Click, Space or Enter toggles it, and turning it on pushes n 0.42 further towards night.
- A visually hidden aria-live line announces the time.

MOTION
- The knob is a spring, p(s) = 1 - e^(-13s)(cos 19s + (13/19) sin 19s), and travels 18 px. It stretches up to 12% wide in the first 0.28 s. The on fill fades with p.
- When the switch changes, the old subtitle fades out and moves up 6 px over 0.18 s. The new one rises 6 px into place from 0.14 s to 0.40 s.
- Live loop: a fixed-step accumulator. Every 12 s the flock folds into the current time at 1.6 s and holds until 7.8 s. Night drifts on a 180 s cosine between 0.08 and 0.46 and eases towards its goal at 0.012 per step.

RECORDING MODE
With ?capture=1, add is-capture to body, hide the system cursor and show a drawn arrow cursor with id="capCursor". window.__ready() returns true once Figtree has loaded. window.__seek(t) steps the simulation to round(60t), and re-simulates from 0 when t goes backwards.

Timeline (7 s):
- 0.55 to 1.45 s: the flock folds into "17:24".
- 1.95 to 2.95 s: the cursor cuts diagonally through the numerals and parts a channel.
- 3.85 s: the numerals burst back into the swirl.
- 4.38 s: the cursor clicks Wind down. The sky darkens over 2.4 s and the village lights come on.
- 5.2 s: the flock refolds into "17:25", and the panel changes to "Rings in 13 h 05 min".
Night in capture = 0.06 + 0.3 smoothstep(t/7) + 0.42 smoothstep((t - 4.38)/2.4).

QUALITY BAR
- 60 fps at DPR 2 with all 3,000 birds: one stroke() per depth bucket, and the scenery is pre-painted.
- The held numerals read clearly with feathered edges. The swirl has a dense core, thin edges and travelling waves.
- The first frame paints at once, before the fonts arrive. No banding, and the panel stays legible from dusk to night.
- The same t always gives the same frame.
```

### Asset prompts

This page loads no image files. The sky, clouds, mountains, lake, reeds, grain, stars, village lights, birds and numerals are all drawn in code at runtime (the numerals are sampled from Figtree text drawn to an offscreen canvas).
