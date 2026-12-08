## 08 · Kanso Lighting
> A two-row lamp builder: swipe, drag or click glass shades above stoneware bases on spring carousels, and the lamp lights up warm whenever a shade seats square on a base.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework, plain DOM with CSS transforms, Inter 400/500/600 from Google Fonts) that is a lamp configurator for "Kanso Lighting": a top row of mouth-blown glass lamp shades and a bottom row of glazed stoneware lamp bases, each row its own infinite spring carousel. Any shade sits on any base, and the lamp switches on when both rows come to rest. It loads 12 WebP images from assets/: 4 shades, 4 lit versions of the same shades, 4 bases.

LOOK
- One full-viewport light card. Layout unit u = min(100vh / 900, 100vw / 620), so 1u = 1px on a 1440x900 screen. Every vertical position is calc(50% + (Y - 450) * u).
- Background: radial-gradient(ellipse 118% 112% at 50% 44%, #F9FAFB 0%, #F6F7F8 18%, #F2F3F5 38%, #EDEFF2 62%, #E8EAEE 100%), body #F1F2F4. Ink #16171A.
- Title "Arriving Friday", uppercased in CSS, centred at Y 60: Inter 600, 17u, letter-spacing 0.22em (plus the same text-indent so it centres optically).
- Chevrons: hairline SVG chevrons (1.6px stroke, round caps, 20 x 40u) in transparent 72 x 120u buttons at left 5% and 95%, Y 470. Hover opacity 0.55; pressed: scale 0.86 and a 3u nudge outward.
- Label at Y 866: two 196 x 24u slots with a 1px x 14u hairline (#C8CBD1, 22u margins) between them. Each line is a 9u colour dot (faint inset shading) plus the name in Inter 500, 14.5u. The shade slot is right-aligned, the base slot left-aligned.
- Shades, in track order (name, dot colour, size in u): Sky Dome #99C9EA 428.3 x 208.8; Fern Pleat #179447 320.8 x 270.8; Tangerine Tier #F08021 470 x 184.2; Orchid Bell #CE3F85 289.2 x 265.8.
- Bases, in track order: Ochre Gourd #D49A22 240 x 342.1; Cobalt Totem #1C4DB5 178.3 x 352.9; Green Orb #1F6E36 120 x 352.9; Lavender Flute #9893D0 110 x 364.2.
- The common connection point: every shade's bottom rim sits on Y 424, and every base's foot stands on Y 818.
- Brass: a CSS rod 6.5u wide (radius 1u, linear-gradient 90deg #6E4C18 0%, #B88B40 12%, #F8E7B8 26%, #FFF6DC 31%, #E2B865 40%, #A97A30 56%, #5A3D10 72%, #7C5A22 86%, #C49A55 100%). It rises from the base's brass thread (6.2u below the top of the base image) to Y 394. It is capped by a 15 x 24u socket with the same gradient and a thin dark ring at 72% of its height. The socket hides inside the shade and shows only while a shade travels.
- Contact shadow under each base:
  - a wide cast ellipse, max(belly x 1.32, foot x 2.1) wide and 40u tall, centred 19u below the foot and shifted 9u right (the key light is upper left), radial rgba(18,20,26) at 0.20 / 0.13 / 0.055 / 0;
  - a tight occlusion ellipse, foot x 1.24 wide and 9u tall, rgba(14,16,22) at 0.62 / 0.34 / 0.08 / 0.
  Foot / belly widths in u: ochre 79.2 / 237.1, cobalt 95 / 175.4, green 56.2 / 116.7, lavender 54.2 / 106.2.
- The lit lamp (every layer below at opacity = lit):
  - a warm halo, 1020 x 700u, centred at Y 318, radial rgba(255,212,148) from 0.48 down to 0 over nine soft stops;
  - a floor pool, 640 x 120u at Y 818, rgba(255,196,120) from 0.34 to 0;
  - a faint dusk vignette, rgba(18,21,28) from 0 in the centre to 0.075 at the edges;
  - on each base, a warm spill masked by its own image (mask-image: url(base), mix-blend-mode: screen, radial-gradient(ellipse 92% 40% at 50% 0%, rgba(255,200,125,.76), rgba(255,186,104,.40) 34%, rgba(255,176,96,.12) 66%, transparent)), at 0.85 x lit;
  - the centred shade cross-fades to its lit image.

ASSETS
- shade_sky / shade_fern / shade_tangerine / shade_orchid .webp (1028x501, 770x650, 1128x442, 694x638): glass shade cut-outs.
- shade_*_lit.webp: the same sizes with an identical alpha, the bulb switched on.
- base_ochre / base_cobalt / base_green / base_lavender .webp (576x821, 428x847, 288x847, 264x874): stoneware base cut-outs with a brass collar and thread.
- All are 2.4 px per u, cropped symmetrically about the vertical axis, with the lowest opaque pixel on the bottom edge (shade rim / base foot). See the asset prompts.

HOW IT RENDERS
- Two full-viewport layers, bases under shades, each masked by linear-gradient(90deg, transparent 0-2.5%, black 13-87%, transparent 97.5-100%) so items feather in and out at the card edges.
- Items sit at left 50% with a negative half-width margin. Each frame, for item i and track position pos, d = the shortest cyclic offset of i from pos (4 items, range -2..2), and the item moves by translate3d(d x step), with step = 0.5 x innerWidth + 150u.
- Item opacity = 1 - smoothstep(0.82, 0.99, |d|); hidden beyond |d| 1.6.
- Shades lift by 9u x smoothstep(0.012, 0.2, |d|) while travelling. They also rotate by clamp(velocity x 0.4, -1.4, 1.4) degrees x that lift, around the bottom centre (velocity in items per second).
- The lit image's opacity is lit x (1 - smoothstep(0.01, 0.12, |d|)), and the base spill uses the same falloff.
- The label lines roll with their track: translateY(d x 24u) for shades, (-d x 24u) for bases, opacity 1 - smoothstep(0, 0.62, |d|). A visually hidden role=status line reads "<shade> shade on <base> base".

INTERACTION
- Hit bands: the shade band covers Y 146-430 and the base band Y 430-840, both from x 10% to 90%. touch-action pan-y; cursor grab, grabbing while dragging.
- Pointer drag is 1:1: pos = startPos - dx / step.
- On release, take the velocity from the last 90 ms of samples (0 if the pointer rested more than 60 ms), clamp it to +-8 items/s, and set target = round(pos + v x 0.18), at most 2 items from where the drag started. The spring takes over at that velocity.
- A click (moved under 6px) advances only that row: a shade click slides shades left (+1), a base click slides bases right (-1).
- The chevrons and ArrowRight / ArrowLeft move shades by +-1 at once and bases by -+1 90 ms later, so the two rows cross in opposite directions.

MOTION
- One spring for everything: w0 = 7 rad/s, damping ratio 0.84 (under 1% overshoot, settles in about 0.7 s). It is advanced in closed form every frame (damped oscillator from offset and velocity), so it is exact and stable at any dt.
- Lit target = 1 - smoothstep(0.012, 0.06, e), where e is the larger distance of either track from a whole item. lit chases that target exponentially: 5.5/s rising (a warm-up), 16/s falling (it cuts out as the shade lifts).
- In live mode, lit starts at 0 and warms up once the images are ready.

RECORDING MODE
- With ?capture=1 the body gets is-capture: the real cursor is hidden and a 46px scripted cursor is shown (arrow, pointing hand, closed hand; press = scale 0.88 / 0.93).
- window.__ready() is true once fonts (5 s cap) and every image have decoded. window.__seek(t) renders frame t as a pure function of t.
- Spring step s(tau) = 1 - e^(-z w0 tau) (cos wd tau + (z w0 / wd) sin wd tau).
  - Shade track = s(t - 0.62) + s(t - 2.06).
  - Base track = -s(t - 0.71) - s(t - 2.15) - s(t - 3.56).
- Drag from 4.96 to 5.66: shade track = 2 + n x h(p), with n = 0.38 x innerWidth / step and h(p) = -0.35p^3 + 1.05p^2 + 0.3p. On release it springs freely to 3, starting at velocity n x 1.35 / 0.70.
- lit is pre-simulated in 1/60 s steps from t = 0, starting lit. The tilt uses a finite-difference velocity.
- Cursor: (66%, 78%) to the right chevron by 0.54 s; clicks at 0.56-0.67 and 2.00-2.11; glides to the base (48.5%, 70%) and clicks at 3.50-3.61; moves to the shade (58%, 40%); closed hand at 4.84; drags to (20%, 41.5%); lets go and coasts.
- The pairings run Sky Dome + Ochre Gourd, Fern Pleat + Lavender Flute, Tangerine Tier + Green Orb, Tangerine Tier + Cobalt Totem, then Orchid Bell + Cobalt Totem, lit to 7.4 s.

QUALITY BAR
- 60 fps at DPR 2. Images are never shown above 1:1 device pixels; edges clean on light and dark.
- Every combination looks like one photographed lamp: the same light from the upper left, the same camera height, the rod running into the rim's centre, a soft contact shadow, and no halos.
- The glow belongs to the glass (the lit image), with a gentle warm halo, pool and spill; no flat orange blobs.
- Springs only, no linear slides. Drag is 1:1 and a flick carries on with its own velocity.
- Only the title, the arrows and the label on the card: no pills, badges or extra copy.
```

### Asset prompts

#### shade_sky.webp, shade_fern.webp, shade_tangerine.webp, shade_orchid.webp (1028×501, 770×650, 1128×442, 694×638, WebP with alpha)
The four glass shades on the top track. Each one was generated at 2048×2048, cut out with a local background remover, cropped around its vertical axis with the rim on the bottom edge, and resized to 2.4 px per layout unit.

```text
Photorealistic studio product photograph for a premium lighting store's lamp configurator. Subject: ONE mouth-blown glass table-lamp shade on its own: only the glass shade and its small brass top fitting. No lamp base, no stem, no rod, no bulb, no cord, no stand. [SHAPE] Camera: front view, eye level with the shade's bottom rim (about 3 degrees above it, so the rim reads as a very shallow curve and the inside is not visible), 100 mm lens, near-orthographic, perfectly upright and mirror-symmetric about the vertical centre line, centred in the frame, the whole shade visible with wide empty margin (the shade spans about 62% of the image width). Lighting: one large soft-box key light from the upper left at 45 degrees and a soft white fill from the right, so the left side carries a clean soft specular highlight and the right side falls off gently; light glows softly inside the thick glass wall. Background: plain seamless flat light grey #EEF0F3, perfectly even, no floor, no horizon, no cast shadow, no reflection. Ultra sharp focus edge to edge, crisp silhouette, true-to-life glass and polished brass, high dynamic range, no vignette, no grain. No text, no labels, no logos, no watermark, no props. The image will be cut out and shown on a light grey #F2F3F5 web page, seated on a ceramic lamp base.

[SHAPE] variants:
- shade_sky: Shape: a wide smooth mushroom dome, a shallow half-sphere about 40 cm across and 21 cm tall with a softly rolled rim; cased opal glass in pale sky blue #8EC4E8, milky and luminous, with a glossy outer skin that shows a soft window reflection on the upper left; a small polished brass button finial on top.
- shade_fern: Shape: a tall cone (empire) shade about 30 cm across the bottom rim, 13 cm across the top and 26 cm tall, with about 36 deep crisp vertical pleats moulded into the glass all the way round; satin-frosted emerald green glass #1E9A57, translucent so light glows through the thinner pleat edges; a slim polished brass ring around the top opening.
- shade_tangerine: Shape: a wide low tiered saucer made of three stacked overlapping glass tiers like a pagoda, the bottom tier about 44 cm across, total height about 16 cm, each tier with a glossy rounded rim and a visible step between tiers; satin-frosted tangerine glass #F07F28 with warm luminous depth; a small polished brass cap on top.
- shade_orchid: Shape: a tall rounded bell about 27 cm across and 27 cm tall, with about 24 soft rounded vertical ribs optic-moulded into the glass, flaring gently into the rim; translucent orchid-magenta glass #C83D93 with a satin finish, the ribs catching bright highlights and deeper colour in the troughs; a polished brass crown ring around the top.
```

#### shade_sky_lit.webp, shade_fern_lit.webp, shade_tangerine_lit.webp, shade_orchid_lit.webp (same sizes, WebP with alpha)
The switched-on version of each shade. Each was made as an image edit with the matching unlit render attached as the reference image, which keeps the two registered to within 1–2 px. The unlit cut-out's alpha matte is reused and the image gets the same crop. The page cross-fades to it while the lamp is lit.

```text
Edit the attached reference photograph into its switched-on version. Keep EVERYTHING identical and pixel-aligned: the same glass shade with exactly the same shape, size, outline, position in the frame, camera, framing, brass fitting, and the same plain seamless light grey #EEF0F3 background. The only change: the lamp is now switched on. A warm 2700 K bulb hidden inside the shade makes the glass glow from within: the glow is brightest in the lower middle of the shade just above the bottom rim and fades upward, warm amber-white light diffuses through the thick glass wall, the glass colour becomes richer, more luminous and slightly warmer where it is thin (pleats, ribs, rims glow brighter), and the bottom rim edge glows softly. Keep the soft studio key highlight on the upper left and the polished brass fitting as it is, catching a little warm light. Do not add any glow, halo, flare or light spill on the background around the shade; the background stays flat #EEF0F3. Photorealistic, ultra sharp, no text, no labels, no logos.
```

#### base_ochre.webp, base_cobalt.webp, base_green.webp, base_lavender.webp (576×821, 428×847, 288×847, 264×874, WebP with alpha)
The four stoneware bases on the bottom track. Each one was generated at 1536×2048, cut out, cropped around its vertical axis with the foot on the bottom edge, and resized to 2.4 px per layout unit. The page draws the brass rod and socket above the thread.

```text
Photorealistic studio product photograph for a premium lighting store's lamp configurator. Subject: ONE hand-thrown stoneware table-lamp base on its own: only the ceramic body and its brass top fitting. No shade, no bulb, no rod or stem above the fitting, no harp, no cord. [SHAPE] At the very top: a polished brass collar fitting about 3 cm wide and 1.5 cm tall, with a short brass threaded nipple (about 1 cm) rising from its centre, and nothing above it. A thin unglazed sand-coloured clay foot ring at the very bottom. Camera: front view, about 3 degrees above the top of the base, 100 mm lens, near-orthographic, perfectly upright and mirror-symmetric about the vertical centre line, centred in the frame, the whole base visible with wide empty margin (the base spans about 78% of the image height). Lighting: one large soft-box key light from the upper left at 45 degrees and a soft white fill from the right, so the glaze shows a clean soft vertical specular highlight on the left and gentle falloff to the right. Background: plain seamless flat light grey #EEF0F3, perfectly even, no floor, no horizon, no cast shadow, no reflection under the base. Ultra sharp focus edge to edge, crisp silhouette, true-to-life glaze, clay and polished brass, no vignette, no grain. No text, no labels, no logos, no watermark, no props. The image will be cut out and shown on a light grey #F2F3F5 web page under a glass lamp shade.

[SHAPE] variants:
- base_ochre: Shape: a round-bellied gourd bottle form about 32 cm tall and 22 cm wide, a full round belly that narrows into a short neck; glossy mustard-ochre glaze #DFAE36 with subtle tonal variation and glaze pooling at the curves.
- base_cobalt: Shape: a geometric stacked form about 33 cm tall: a wide low cylinder foot 16 cm wide, a narrower cylinder, an inverted cone shoulder, then a short cylinder neck, all with crisp edges; satin cobalt blue glaze #1E5BCB with subtle depth.
- base_green: Shape: three stacked glossy spheres of nearly equal size (about 11 cm each) joined by short necks, about 33 cm tall overall, on a small round foot; deep bottle-green glaze #1F7D47 with high gloss and darker pooling where the spheres meet.
- base_lavender: Shape: a slim column about 34 cm tall and 12 cm wide with about 18 deep rounded vertical flutes all the way round and a softly rounded shoulder at the top; glossy periwinkle-lavender glaze #9A8DDF, the glaze breaking lighter on the flute ridges.
```
