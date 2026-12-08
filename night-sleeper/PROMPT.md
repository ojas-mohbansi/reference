## 03 · Vesper Line
> A night-train booking page: a cutaway sleeper carriage rolls along a moonlit valley, hover a lit cabin to brighten it, click to fly inside, then switch the cabin light from warm lamp to night blue while the lake streams past the window.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that sells cabins on an invented night train called "Vesper Line". It uses one full-viewport Canvas 2D for the scene plus plain HTML for the type and controls, Google Fonts (Cormorant Garamond 300/400 and Hanken Grotesk 400/500, no italics anywhere), and loads from assets/: carriage.webp, landscape.jpg, hills.webp, cabin-warm.webp, cabin-night.webp and a 190-frame video clip as window/w000.webp to w189.webp.

LOOK
Dark night page, background #080C18, ink #E9EDF5, muted #8C97AE, hairlines rgba(233,237,245,.14), lamp amber #F0B566, night blue #8FA8E6. The scene is authored at 1440 x 900 and cover-fitted (scale = max(W/1440, H/900), centred).
- Top nav (left/right 72px, top 34px, 13px Hanken): wordmark "Vesper Line" (Cormorant 400, 25px, one style), links "Routes", "Cabins", "Timetable", "Gift cards", then "Manage booking" and an outlined button "Book a cabin" (36px tall, 1px rgba(233,237,245,.32), radius 3px).
- Hero at left 72px, top 118px: h1 "Sleep through / the mountains." in Cormorant 300, 88px, line-height .94, both lines in the same upright style and colour. Paragraph 15px/1.55, max-width 390px, 70% ink: "Ostra to Valmont, overnight. Seven private cabins to a carriage, linen turned down, the lake outside your window at ten past two." Then a 14px muted line: "Leaves Ostra at 21:40, arrives in Valmont at 07:15, every night." (the two times in ink, weight 500).
- Footer (bottom 30px, 12px, 50% ink): "Carriage 3 of 6, seven cabins, four free tonight" on the left and "Choose a lit cabin" on the right.
- Behind everything: the moonlit valley (landscape.jpg, mirrored so the moon sits upper right) drawn 1800 x 750 at x = -270, y = 96; a top veil gradient (rgba(8,12,24,.9) to 0 over 470px) and a left veil (.55 to 0 over 760px) keep the headline readable. A forest ridge strip (hills.webp, 1300px wide tiles, every other tile mirrored) sits on the track line. Below the carriage: a rail head (8px, gradient #C4CCDA to #7E8798 to #3A404C to #1A1E27) at y = 790, sleepers 34 x 11px #2A2F3A every 64px with a 1.5px cool top highlight, and a ballast bed (a 600 x 220 tile drawn once at load: 5200 seeded stones, each a dark offset shadow plus a 0.7–2.8px blue-grey ellipse, wrapped at the seam).
- The carriage: carriage.webp (3840 x 1536 cut-out) drawn at scale .3125 (1200px wide), wheel bottoms on y = 790. Neighbouring carriages are drawn 34px to each side with a dark coupler bar between, and a side vignette (rgba(8,12,24,.78) over the outer 10%) dims them. A soft elliptical contact shadow (radial, .6 alpha, squashed to 4.5% height) sits on the ballast.
- Hover label (under the carriage, top at rail + 22px, centred on the cabin): a 1px x 10px tick, cabin name in Cormorant 30px, detail line 13px with the price in amber weight 500, e.g. "Cabin 4" / "Lower berth, lake side, €164". The footer fades to 15% while a label shows. Taken cabins say "Taken tonight". Text shadow 0 1px 14px rgba(4,6,14,.9).
- Cabin view UI: a bottom shade (330px, transparent to rgba(6,9,18,.82)); a plain text "All cabins" back button (no icon) at left 72px, top 92px; bottom-left h2 "Cabin 4" in Cormorant 300, 76px, one style, then a 14px line "Carriage 3, lower berth, lake side, reading lamp, fresh linen" followed, 18px apart and muted, by "21:40 to 07:15". Bottom-right: label "Cabin light" (12px) over a 196 x 44 segmented control (radius 6px, rgba(12,16,28,.55), blur(10px), 1px border) with a sliding 94 x 36 thumb and two options "Warm" (amber dot) and "Night" (blue dot); next to it an outlined button "Reserve cabin" with the price "€164" after it at 72% opacity (44px, 1px ink border, radius 6px) that fills with ink on hover.
- A 5% SVG fractal-noise grain overlays the page.

ASSETS
- carriage.webp 3840 x 1536 with alpha: side cutaway of a bottle-green sleeper carriage, seven lit cabins, three with sleeping or reading silhouettes.
- landscape.jpg 3000 x 1250: moonlit lake and mountains (flipped horizontally).
- hills.webp 2400 x 486 with alpha: dark forested ridge with a few lit cottages.
- cabin-warm.webp and cabin-night.webp 3072 x 1920 with alpha: the same cabin interior, lamp on and lamp off, pixel-registered; the window glass is transparent (keyed from a flat green).
- window/w000–w189.webp 1024 x 576: the view from a moving train, 24 fps.

HOW IT RENDERS
Canvas backing store at min(devicePixelRatio, 2), image smoothing "high". Carriage-space constants (image px): cabins start at x 266, step 480, width 453, from y 433 to 1004; wheel centres (398,1225), (918,1225), (2926,1225), (3440,1225), radius 116. The carriage is drawn in two parts: the bogies (image y 1100 and down) stay fixed, the body (y 0–1130) bobs by sin(2π*1.3t)*0.5px plus a rail-joint jolt every 1.25 s (exp(-9p)*sin(34p)*1.2px). Over each wheel, six dark lightening holes (r 9.5, at radius 74, with a pale rim arc) rotate at angle = (t*300/.3125)/116, clipped to the lower crescent of the wheel (below centre + 44) so the axle box stays still. The ground streams at 300px/s (ballast and sleepers), the ridge at 64px/s and the valley backdrop drifts 9px/s.
Hover brightening uses a copy of the carriage pre-rendered once with filter brightness(1.6) saturate(1.15): the hovered cabin's rect is drawn from it at the hover amount, and every other cabin gets a rgba(6,9,20, .46*hover) wash.
The zoom: e = easeInOutCubic(progress). Camera scale s = Z^e with Z = 1440 / (cabin width on screen) * 1.15 ≈ 11.7; the cabin centre moves from its world position to (720, 450). The backdrop zooms with s^.35, the ridge with s^.7 (depth parallax). The interior photo fades in with smoothstep(.1, .42, e), cover-filled into a rect that starts as the cabin box (inset 4.5% / 5% inside the walnut frame) and opens to the full viewport with easeInOut(smoothstep(.35, 1, e)); the carriage world stops drawing above e = .97.
Inside the cabin the photo is drawn with 4% overscan, swaying x = sin(2π*.37t)*3px, y = sin(2π*.9t)*1.6px + jolt*2.6px and rotation sin(2π*.45t)*0.0018 rad. The window clip shows the video, drawn 14% wider than the window and shifted against the sway (x*1.6, y*2.2) so the landscape has depth behind the glass; adjacent video frames are cross-blended for 60 fps. Over the glass: a warm reflection gradient (rgba(255,196,120,.16*warm)) from the top-left corner and a thin cool diagonal streak, plus a screen-blended rgba(120,150,220,.10*night) lift in night mode. The night photo is cross-faded over the warm one at the night amount, and a radial lamp bloom (rgba(255,190,110,.20) to 0, radius 260 scaled) fades with the lamp.

INTERACTION
Mouse: hovering a cabin brightens it (exponential approach, rate 12/s) and shows its label; taken cabins (2, 3, 6) label "Taken tonight" and cannot be opened. Clicking a free cabin (Cabin 1 €148, Cabin 4 €164, Cabin 5 €164, Cabin 7 €172 "End cabin, extra legroom") zooms in over 1.2 s; "All cabins" or Escape zooms back out. The Warm/Night control slides its thumb (amber to blue) and cross-fades the light with rate 5/s. Reserve fills on hover. Links are inert.

MOTION
Intro: the carriage glides in from 230px left with ease-out cubic over 1.35 s while ground and wheels keep streaming. UI in the cabin view staggers in (back link, then title +0.1, then controls +0.25, each 0.55 s ease-out with an 18px rise) after the zoom ends; the hero and footer fade out in the first third of the zoom. Live mode loops the window clip, cross-fading its last 0.7 s into frame 0.

RECORDING MODE
With ?capture=1 the body gets class is-capture, a scripted arrow cursor #capCursor appears, window.__ready() turns true once fonts, images and all 190 frames are loaded, and window.__seek(t) renders the state as a pure function of t (0–7 s): glide 0–1.35 s; cursor reaches cabin 4 at 1.0 s and its hover springs in (critically damped, ω 13); click at 1.75 s; zoom 1.75–2.95 s; UI in from 2.7 s; the window clip time is t − 1; click "Night" at 4.75 s (0.7 s ease); cursor rests on "Reserve cabin" from 6.05 s. Clicks shrink the cursor by 16%.

QUALITY BAR
- 60 fps at DPR 2 on a laptop; first paint as soon as the carriage and backdrop load, the rest streams in.
- Carriage, cabin and landscape must read as real photographs: walnut, linen, brushed steel, moonlight; one cool moon light from above plus warm cabin glow.
- The warm and night cabin images must stay pixel-registered so only the light changes.
- No italic words, arrows or arrow icons, dot separators, eyebrow labels, pills or neon; generous margins, nothing overlapping the hero text.
```

### Asset prompts

#### carriage.webp (3840×1536, WebP with alpha)
The cutaway sleeper carriage drawn across the middle of the page; its background was removed after generation.

```text
Photoreal architectural cutaway illustration of one modern night-train sleeper carriage seen exactly side-on (orthographic side elevation, camera level with the carriage middle, no perspective tilt). The near side wall is cut away so we look straight into a single row of seven identical private sleeper cabins separated by thin walnut partitions. Each cabin: a made-up berth running along the back wall, crisp white linen with a folded wool blanket, a small brass reading lamp, a small rounded window in the back wall showing a deep blue moonlit night, warm 2700K light glowing inside. Cabins 2, 3 and 6 have a person asleep or reading on the berth (soft, dark, unlit silhouettes, no faces visible). The other cabins are empty. The carriage body: deep bottle-green #17322B painted steel with a thin brushed-brass line, curved aluminium roof, black underframe with two grey bogies each with two large steel wheels, rubber gangway bellows at both ends. Materials: satin paint, brushed metal, walnut, wool, linen. Lighting: night, the only light is the warm glow from the cabins plus a cool rim light from above. The carriage fills the width edge to edge with a small margin, centred vertically, nothing else in the frame, no rails, no ground. Plain flat light grey #D9DCE1 background. No text, no labels, no logos, no numbers.
```

#### cabin-warm.webp (3072×1920, WebP with alpha)
The cabin interior with the lamp on; the green window was keyed to transparency and the image mirrored horizontally so the lamp sits on the right.

```text
Photoreal interior photograph inside a premium private night-train sleeper cabin, camera standing at the open side of the cabin looking straight at the back wall, eye level slightly above the berth, 28mm, centred symmetric composition. A single wide berth runs along the back wall across the lower third, made with crisp white cotton sheets, two plump white pillows, a folded charcoal wool blanket with a thin brushed-brass stripe at the foot end. Above the berth a large rounded-rectangle train window, landscape orientation, centred, about 45% of the frame width and 35% of the frame height. The window glass area is filled with a perfectly flat solid pure green #00FF00 with no reflections, no gradients, no scenery (it will be replaced later). Walls in smoked walnut veneer with fine grain and soft fabric-upholstered panels in deep slate blue #26324A, a brass wall-mounted reading lamp with a small fabric shade on the left of the window, switched on, casting a warm 2700K pool of light on the pillow and wall, a narrow walnut fold-down shelf on the right with a glass carafe and a folded linen napkin. Ceiling with a thin warm LED cove line. Mood: calm, late at night, warm amber lamp light #F2B661 against deep shadows, soft contact shadows, real materials, crisp detail, magazine interior photography. No people. No text, no labels, no logos.
```

#### cabin-night.webp (3072×1920, WebP with alpha)
The same cabin with the lamp off, generated with the warm image as reference so it stays registered; keyed and mirrored the same way.

```text
The exact same sleeper cabin, same camera, same framing, same objects in the same positions, pixel-registered with the reference. Only the lighting changes: the brass reading lamp and the ceiling LED cove are switched off; the cabin is lit only by cool blue moonlight #6F86B8 coming through the window from outside, soft and dim, with a very faint deep blue night-light line #3D5A9E in the ceiling cove. Linen reads pale blue-grey, walnut goes dark, brass keeps faint cool highlights, deep navy shadows. The window glass stays a perfectly flat solid pure green #00FF00 with no reflections. No people. No text, no labels, no logos.
```

#### landscape.jpg (3000×1250, JPEG)
The moonlit valley behind the carriage, flipped horizontally on export so the moon sits on the right; an unflipped 16:9 crop of it is also the start frame of the window clip.

```text
Ultra wide photoreal night landscape panorama seen from a moving train, moonlit alpine valley: a calm dark lake across the lower third with a long silver moon reflection, layered snow-dusted mountain ridges in deep blue behind the lake, a bright full moon high on the left third with a faint halo, a clear deep navy sky #0B1430 with fine stars, a small village on the far lakeshore with a few dozen tiny warm window lights and their reflections in the water. Cool blue moonlight palette (#0B1430, #1C2B4F, #8EA3C8), only the village lights are warm amber. The horizon is level and sits at 58% from the top. The left and right edges should continue naturally (mountains and lake run off both edges at the same height). Long exposure photograph look, crisp, no foreground objects, no trees, no train, no people. No text, no labels, no logos.
```

#### hills.webp (2400×486, WebP with alpha)
The forest ridge that streams behind the wheels; the white sky was keyed out by brightness.

```text
Wide photoreal night strip of a dark forested hillside seen side-on from a passing train: a gently rolling ridge of dense black-green conifer forest, silhouetted, with a few small timber cottages whose windows glow warm amber #F2B661, faint moonlight catching the treetops from the upper left, deep blue-black tones #0A0F1C to #1A2438. The ridge fills only the lower 60% of the image; the area above the ridge is plain flat white #FFFFFF so it can be cut out. The ridge line meets the left and right edges at the same height. No text, no labels, no logos.
```

#### window/w000.webp to w189.webp (1024×576, WebP frame sequence)
The view through the cabin window: an 8 s, 24 fps video clip exported as 190 frames. Use an image-to-video model; start frame: a 16:9 crop of the landscape image above (moon in the upper left third).

```text
The view from the window of a night train moving steadily to the right at constant speed. The camera trucks smoothly sideways to the right, perfectly level, no shake, no zoom, no cut. Strong natural parallax: the moon and the far snowy mountains drift very slowly, the village lights on the far shore slide by at medium speed and their reflections shimmer on the calm lake, and in the near foreground dark silhouetted pine trees and a low dark shoreline embankment pass quickly from right to left every second or two. Moonlit, cool deep blue palette, only the village lights are warm amber. Photoreal long-exposure night cinematography, crisp, calm. No window frame, no glass reflections, no people, no text.
```
