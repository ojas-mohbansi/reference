## 08 · Tenter
> A clothes rail of seven heavyweight hoodies on walnut hangers: drag or scroll and they slide along the rail with weight, swing and knock each other; click one and it comes off its hanger into a product view.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework, plain DOM + CSS transforms) for "Tenter", a hoodie shop shown as a real clothes rail. It loads seven hoodie cut-outs, one hanger cut-out and their pre-blurred shadow images from assets/, plus Google Fonts "Instrument Serif" (400, italic) and "Geist" (400/500/600).

LOOK
- Full-viewport matte plaster wall, cool mineral grey: vertical gradient #DCDFE2 → #D3D6DA (52%) → #C7CBD0. On top: a soft white light pool (an 1800 px circle with a radial gradient from rgba(255,255,255,.26) to 0, stops at 14/30/46/62/80%) centred on the pointer, a static SVG feTurbulence grain (baseFrequency .85, 2 octaves, alpha .16, multiply, opacity .5) that also dithers the gradients, and an edge vignette (radial 120%×95% at 50% 32%, transparent at 55% to rgba(40,46,54,.16)).
- A brushed-steel rail crosses the whole width at y = 20.5% of the viewport height: a 14 px tube with border-radius 7 and a vertical gradient #4A4F55, #8E949A 13%, #F3F5F6 31%, #C6CBD0 47%, #8C9298 70%, #5B6066 88%, #3A3E43; under it on the wall an 8 px rgba(18,22,28,.30) strip blurred 5 px, 16 px lower.
- Seven hoodies hang from walnut hangers with chrome hooks, front facing, in this order and with these prices: Moss $92, Lagoon $92, Harbor $96, Persimmon $89, Plum $92, Fig $92, Graphite $96. Unit size U = min(60% of viewport height, 40% of viewport width); hooks are spaced D = 0.80 U apart so sleeves overlap slightly; the first hook rests at 24% of the width. Each hoodie is sized by its opaque bounds so all read the same size: element side E = 0.838 U / ((bottom − top + right − left) / 2), and its hood top sits 0.085 U below the rail centre. Later hoodies stack in front of earlier ones.
- The hanger is 0.50 U wide. Only its hook shows while a hoodie is on it: a CSS mask (linear-gradient to transparent at 44%–47% of its height) hides the wooden body behind the garment, and the mask opens to 104% when the garment is taken off.
- Every hoodie casts a wall shadow (its shadow image, multiply, opacity .30) and carries a tight contact shadow inside its own element (same image, opacity .34, offset 1.6%/1.4%) that darkens the neighbour it overlaps. The hook casts its own small shadow.
- Header (padding 30 px 48 px): "Tenter" in Instrument Serif 31 px on the left; on the right Geist 13 px/500 links "Hoodies" (ink), "Crews", "Journal" (#7B8087) and "Bag 1", whose digit rolls vertically.
- Bottom left (48 px in, 40 px up): the name of the hoodie nearest the centre in Instrument Serif 62 px inside a 66 px tall mask, and under it "Heavyweight hoodie, 520 gsm loopback cotton" Geist 13 px #4A4F56. Bottom right: the price in Geist 20 px/500 tabular figures inside a 26 px mask, and under it a 34 px hairline plus "Drag the rail" in Geist 12 px #7B8087. Both stacks hold all seven names/prices and roll like an odometer: focus = (0.5 × width − firstHookX + scroll) / D, shown as floor(focus) + smoothstep(0.38, 0.62, fraction), so the roll snaps quickly between names.
- Detail view: the chosen hoodie stands at 33% of the width and 56.5% of the height, scaled so its body is 62% of the viewport height; everything behind is covered by a #D6D9DC veil at 90% opacity; the empty hanger stays visible on the rail behind it. The text column starts at 58.5% of the width, max 460 px wide, vertically centred: a "Back to the rail" link with a thin arrow (13 px #4A4F56), "Heavyweight hoodie" (13 px #7B8087), the name in Instrument Serif 124 px with letter-spacing −0.025em (shrunk to fit the column), the description (15 px / 1.6, #4A4F56, max 340 px), "Size" with S M L XL as plain text buttons (48×40, the active one in ink with a 22×1.5 px underline that springs between them), and a 56 px tall #15171A "Add to bag" bar with radius 3 and the price on its right.
- Descriptions: Moss "Garment-dyed moss green in 520 gsm loopback cotton, with dropped shoulders and a double-layer hood." Lagoon "A deep lagoon teal, cut boxy and short, with a thick ribbed hem that sits right at the hip." Harbor "Harbor navy, enzyme washed for a soft hand, with a tall hood and long ribbed cuffs." Persimmon "Dyed in small lots for a warm persimmon orange. Heavy, soft and made to be worn for years." Plum "A muted mineral plum with a pigment wash, a boxy fleece body and thick ribbed cuffs." Fig "Dusty berry fig, enzyme washed and finished with matte tonal drawcords." Graphite "Washed graphite grey with a faded, lived-in surface and a cropped, boxy fit."

ASSETS
- hoodie_<moss|lagoon|harbor|persimmon|plum|fig|graphite>.webp, 1500×1500 with alpha: ghost-mannequin hoodie cut-outs, bottom-aligned with a 40 px margin. Store each one's opaque bounds as fractions (top, bottom, left, right) in the data.
- hanger.webp, 1400×768 with alpha: walnut hanger with a chrome hook; the inner top of the hook's curl is at (711, 16), which rests on the rail.
- shadow_<name>.webp and shadow_hanger.webp, 400 px wide: blurred near-black silhouettes made from the cut-outs' alpha (see below).

HOW IT RENDERS
- Four stacked layers of absolutely positioned elements moved only with translate3d + rotate + scale: wall shadows, hangers, the rail, garments. Each garment's transform-origin is the rail point it hangs from, so one angle swings garment, hanger and shadows together.
- A fixed-step simulation (1/60 s) drives everything:
  - Scroll S chases a target St with a critically damped spring: ω = 34 while dragging, 10 for the wheel and keys, 5.6 for the coast after a fling. S runs from 0 to (6 D − 0.52 × width).
  - Each hook position p follows its rail slot (firstHookX + i·D − S) through its own spring: k = 95–225 per hanger, damping ratio 0.52–0.70 (seeded), so heavier hangers lag and the row breathes as it slides. Hooks never come closer than 0.42 D; when they meet they trade momentum and knock each other's swing.
  - Swing angle θ per hanger: θ'' = −ω0² sin θ − 2ζω0 θ' − β · a / L · cos θ, where a is the hook's acceleration. With a garment: ω0 = 3.7–4.5 rad/s (seeded), ζ = 0.085, L = 0.45 U, β = 0.24. Empty hanger: ω0 = 6.6, ζ = 0.14, L = 0.16 U, β = 0.5. θ is clamped to ±0.6 rad.
  - Neighbouring garments bump at the hem: with Lh = 0.62 U, if the hem points p + Lh sin θ come closer than 0.93 D, a force 90 × overlap + 7 × closing speed pushes the two angles apart.
  - The wall light follows the pointer through a spring (k 36, damping 10). Shadow offsets come from it: x = 9 + clamp((hookX − lightX) × 0.035, ±26), y = 15 + clamp((0.45 × height − lightY) × 0.018, −6…12); the hanger shadow uses about half of that.
- Canvas is not used; images are decoded up front and every element stays sharp at device-pixel-ratio 2.

INTERACTION
- Press and drag anywhere on the wall to slide the rail (rubber band of 0.32 past either end). Release with speed and it coasts: St += velocity over the last 100 ms × 0.30, clamped.
- Wheel or trackpad slides it too (dominant axis × 0.9); Left/Right arrows move by one hanger.
- Moving the pointer across a hanging hoodie without pressing brushes it: its swing speed gets + (pointer dx / Lh) × 0.42 per frame.
- A click (moved under 6 px, under 0.5 s) on a hoodie takes it off its hanger into the detail view; the empty hanger gets a kick and swings faster. Enter opens the centred one.
- In detail view: sizes select with the sliding underline, "Add to bag" presses (scale −3.5%), rolls its label to "Added" and rolls the bag count up by one; "Back to the rail", Escape, a click on the wall or on "Tenter" hang the hoodie back, and the hanger dips as it takes the weight.

MOTION
- Taking a hoodie off: it lifts 0.055 U with spring(ω 17, ζ 0.78), then travels to the detail pose with spring(ω 7.6, ζ 0.8) starting 0.14 s later, rising along an arc of 5% of the height, levelling its angle to a faint sway (0.014 sin(2.2 t) e^(−0.5 t)) and scaling up. Its wall shadow fades while a second, larger shadow above the veil grows with it, so it reads as coming forward off the wall.
- Detail rows rise out of their masks one by one: easeOutQuint over 0.75 s, starting 0.42 s after the click, 55 ms apart.
- Hanging back: the garment returns with 1 − spring(ω 9.4, ζ 0.9); the text fades in 0.2 s; after 0.66 s it is attached again and the hanger gets +0.22 rad/s.
- The scripted cursor and the page never pause; the rail always has a small seeded sway at load.

RECORDING MODE (?capture=1)
- Adds class is-capture to body and shows a scripted cursor: a 52 px ring with two small chevrons over the rail, shrinking 16% while pressed, turning into an arrow in the detail view. window.__ready() is true once fonts and all images have decoded; window.__seek(t) re-runs the same simulation from t = 0 in 1/60 steps (cached per frame) with scripted pointer input, so every frame is a pure function of t.
- Timeline (7.0 s): press at 0.22 s and drag from 70% to 14% of the width, release at 1.30 s while still moving, the rail coasts and the hoodies swing and knock; the cursor brushes across Harbor and clicks Persimmon at 3.02 s; size L at 4.55 s; Add to bag at 5.32 s (bag 1 → 2); Back to the rail at 6.12 s and Persimmon is hanging again by 6.8 s.

QUALITY BAR
- 60 fps at DPR 2 on a laptop; only transforms, opacity and one mask variable change per frame.
- The hoodies must look like real heavy cotton hanging under gravity: they lag the rail, swing with weight and settle over a few seconds, never rotating like flat stickers around their centre.
- Shadows on the wall agree with the light pool; no halos on the cut-outs; no banding in the wall gradients.
- No pills, badges, step numbers or coloured borders; the only copy is the shop chrome, the rolling name and price, and the detail column.
```

### Asset prompts

#### hoodie_<name>.webp (1500×1500, WebP with alpha)
Seven ghost-mannequin hoodies, cut out and bottom-aligned with a 40 px margin; they hang on the rail and one becomes the large detail image. Generate each on a flat background in a close tone, cut it out, tighten the alpha edge and trim. Any image model.

```text
Premium e-commerce studio product photograph of one heavyweight 520gsm cotton pullover hoodie, shot as a ghost-mannequin (invisible mannequin) front view: the hood stands open and rounded, the inside back neck and inner hood lining are visible, two flat cotton drawcords hang straight down with neat knotted ends, kangaroo pocket, dropped shoulders, relaxed boxy fit, thick 1x1 ribbed cuffs and a deep ribbed hem band, visible loopback French-terry fabric texture, soft garment-dye surface, gentle natural creases at elbows and waist. Garment centred, upright, perfectly symmetrical, filling about 86% of the frame height with an even margin of background on every side (sleeves and hem never touch the edges). Soft large diffused key light from the upper left, gentle fill, subtle soft shading in folds, no harsh highlights. Camera straight on at chest height, 85mm lens, everything tack sharp, high detail. The background is a perfectly flat seamless matte solid colour <BACKGROUND>. The garment colour is <GARMENT>, a touch deeper and richer than the background so it separates clearly. No props, no hanger, no floor, no cast shadow on the background, no text, no labels, no logos, no tags. It will be cut out and shown hanging on a clothes rail on a web page.

Variants (<GARMENT> on <BACKGROUND>):
- moss: moss olive green around #5E6B31 on #6B783B
- lagoon: deep lagoon teal around #275F5C on #3A807C
- harbor: deep harbor navy blue around #2C3B5C on #3A4E78
- persimmon: saturated persimmon orange around #D46F22 on #E28031
- plum: muted mineral plum around #6C456D on #7A517B
- fig: dusty berry fig around #7D3049 on #8D3B55
- graphite: washed graphite charcoal grey around #45484D on #6A6E74
```

#### hanger.webp (1400×768, WebP with alpha)
The hanger every hoodie hangs from; its hook curl rests on the rail and the wooden body shows once the hoodie is taken off. Any image model, then cut out.

```text
Premium studio product photograph of one empty clothes hanger, straight-on front view, perfectly symmetrical and centred: a slim contoured solid walnut wooden hanger with gently sloped shoulders and rounded ends, satin oil finish with fine visible wood grain, and a tall polished chrome swivel hook rising from the centre (the hook neck is about 40 percent of the hanger width tall, ending in a smooth round curl that opens to the right). No trouser bar. Soft large diffused key light from the upper left, subtle highlights along the top edge of the wood and a crisp specular line on the chrome. Camera straight on, 85mm, tack sharp. Hanger fills about 80% of the frame width. The background is a perfectly flat seamless matte solid mid grey #9A9EA3. No props, no rail, no clothes, no shadow, no text, no labels, no logos. It will be cut out and shown on a clothes rail on a web page.
```

#### shadow_<name>.webp, shadow_hanger.webp (400 px wide, WebP with alpha)
Made in code, no image model: the alpha channel of each cut-out resized to 400 px wide, Gaussian-blurred (8 px for hoodies, 2.5 px for the hanger) and saved as a #0E1218 silhouette with that alpha. Used for the wall shadows and the contact shadows.
