## 04 · Sonic Atlas Archive
> A sunlit living-room wall with 46 printed LP spines on a shelf and one album sleeve hung above them, its vinyl slid half out and spinning under a chrome tonearm; hover lifts a spine, and a click sends the playing sleeve back into the shelf and turns the chosen one out to play.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that turns a photo of a sunlit living-room wall into a playable record wall: 46 printed LP spines on a shelf, one album sleeve hung on the wall with its record slid half out and spinning, a chrome tonearm on the groove. Click a spine and the record slides back into its sleeve, that sleeve flies back into its slot on the shelf, the chosen sleeve turns out of the shelf to face you, its disc slides out and the arm drops. Plain DOM + CSS 3D transforms + Canvas 2D, no libraries; Google Fonts Inter (400-900) and JetBrains Mono (400/500/600). Loads assets/room.jpg and assets/c1.jpg ... c6.jpg.

LOOK
- Fixed full-viewport background room.jpg (cover, centred); page #EAE6DF, text #141518, no scroll, no selection. At 1440x900 the sleeve hangs upper centre-left, the disc sticks out of its right side under the arm, the record name sits at the left, the now-playing card right of the disc, and the spines stand on the photo's empty floating shelf.
- Top bar: fixed, top 18px, grid 1fr auto 1fr, 12px, #15161A, right padding 28px. Left padding keeps the brand right of the window frame: with the photo cover-fitted (sc = max(W/2752, H/1536), ox = (W - 2752*sc)/2) it is round(max(0.10W, ox + 390*sc, 28)) px.
  Left: a 16px #141518 circle with a 5px #F0ECE4 dot, gap 8px, "Sonic Atlas" (Inter 600, -0.01em).
  Centre: pill toggle (rgba(255,255,255,0.78), blur 12px, 1px rgba(20,22,26,0.12) border, padding 3px, shadow 0 4px 12px rgba(30,26,20,0.08)) with "Wall" (active: #141518 fill, white) and "Queue" (rgba(20,22,26,0.62)), Inter 11px 600, padding 5px 13px. Visual only.
  Right: "19°C" and "16:40", JetBrains Mono 10.5px 500, 0.06em, rgba(20,22,26,0.76), gap 16px.
- Wall title (fixed, left 10%, top 40.5%, width 21%): kicker in JetBrains Mono 9.5px 600, 0.12em, uppercase, rgba(20,22,26,0.58); 7px below, the record name in Inter 900, clamp(26px, 2.75vw, 40px), -0.045em, line-height 0.91, uppercase, split at the first space ("KYOTO" / "RAIN"), inside an overflow-hidden mask.
- Now-playing card (fixed, right 20.5%, top 47.5%): rgba(255,255,255,0.92), blur 16px, 1px rgba(20,22,26,0.10) border, radius 12px, padding 9px 14px, gap 11px, shadows 0 14px 32px rgba(24,20,16,0.16) and 0 2px 6px rgba(24,20,16,0.08). A 26px #141518 round button with a white "❚❚" ("▶" when paused); title (Inter 11.5px 700) over the side line (JetBrains Mono 9px, rgba(20,22,26,0.56)); a 4-bar EQ (bars 2.5px wide, 2.5px apart, radius 2px, #141518, 14px box).
- Records: title / kicker / side / label colour / code / label-art crop [cx, cy, zoom] as fractions of the cover:
  Kyoto Rain / 01 · KYOTO, JAPAN / Side A · 04:18 / #C9452A / SA-01 / [0.42, 0.44, 0.66]
  Glacier Echo / 02 · REYKJAVÍK, IS / Side A · 05:02 / #1F5E9E / SA-02 / [0.50, 0.40, 0.80]
  Sun Courtyard / 03 · AMALFI, ITALY / Side B · 03:54 / #C26236 / SA-03 / [0.62, 0.42, 0.72]
  Night Prism / 04 · BERLIN, GERMANY / Side A · 04:46 / #6E2380 / SA-04 / [0.56, 0.42, 0.66]
  Emerald Study / 05 · PORTLAND, USA / Side B · 04:11 / #2B6B4A / SA-05 / [0.50, 0.50, 0.62]
  Red Canyon / 06 · SEDONA, ARIZONA / Side A · 05:27 / #A9472A / SA-06 / [0.50, 0.56, 0.72]
- Shelf: a flex row (fixed, left 20.6%, width 53.8%, bottom 28.2%, height 13.4%, bottom-aligned, centred, no gap, below the sleeves in z) over a 12px shadow strip (left 20.4%, width 54.2%, bottom 27.6%, rgba(20,16,12,0.34) to 0, blur 3px). Spine i: flex-grow = weight, height (93 + (i*11 mod 8))%. The 46 spines as NAME colour record/variant/weight (record = 0-based index above):
  NOCTURNE #1E2533 3/0/1, KYOTO #B6402C 0/2/0.9, SOLAR #E2B547 5/1/1, FERN #3F6B4E 4/0/1.1, FJORD #5E7FA6 1/3/1, AMALFI #E07A4F 2/1/0.95, STILL #EDE7DA 4/2/0.85, VELVET #7A2840 3/4/1.25, TIDE #2D8189 1/0/0.9, OBSIDIAN #18191D 0/2/1, SALT #DCD8CE 2/1/0.9, KYOTO RAIN #CF4A2A 0/4/1.2, CANOPY #6F8F5E 4/3/1, CLAY #B9674A 2/0/0.85, GLACIER #9DBFD9 1/2/1, OCHRE #C98F35 5/4/1, PRISM #8B5BA8 3/1/0.95, NORTH #34506F 1/0/1.1, MOSS #59704A 4/2/0.9, CANYON #A8452B 5/3/1.05, HARBOR #2C3340 1/1/1, Glacier Echo #2E6DAF 1/4/1.2, STONE #CDBDA6 2/2/0.9, EMERALD #1F6A50 4/0/1, CRIMSON #9E2B2E 0/1/0.95, BLUE HOUR #4C5C9A 1/3/1.1, DUNE #D8A16A 5/2/0.9, MONO #242529 3/0/0.85, AFTERGLOW #E59A8E 3/1/1, LINEN #E9E1CF 4/4/0.95, DRIFT #6F9DB0 1/2/1, SUN #E8C23E 2/0/0.9, CEDAR #5B4532 4/3/1.1, VAPOR #C7A6CF 3/2/0.9, AMBER #D08A2E 5/1/1, ARCHIVE #3A3B3F 0/4/1.3, SEA #2F6F8F 1/0/0.9, TERRA #B3542F 2/2/1, PAPER #F0EBE0 4/1/0.9, DEEP #1C2C45 1/3/1.05, PLUM #5E3152 3/0/0.95, GOLD #C9A13E 5/4/1, PINE #2F5A47 4/2/0.9, RUBY #A3283A 0/1/1, SLATE #5F6B7A 1/0/1.1, CHALK #DAD3C4 2/3/0.9.
- Printed cardboard spine (same markup on the shelf and on the sleeve's side face): the spine colour under a horizontal shade (white 0.20 at the left edge to black 0.30 at the right), a vertical one (white 0.04-0.14 at the top, black 0.16 at the bottom) and a 64px grey noise tile in soft-light; top corners 1.2px; inset 1px dark right edge and light left edge; a 3px top-face highlight and a contact shadow over the bottom 9%. Ink rgba(22,22,26,0.84) if luma > 0.62, else rgba(255,255,255,0.90). Name rotated -90deg, centred at 52% height; catalogue "SA 101", "SA 108" ... (101 + 7i) in JetBrains Mono 4.3px at 88.5%, opacity 0.72. Variants: v0 Inter 800 6.2px uppercase 0.09em + a 4px ring mark at 7%; v1 Georgia italic 7.6px; v2 JetBrains Mono 600 5.5px uppercase 0.15em + ring mark; v3 Inter 700 6px uppercase at 57% under a 17% band (#1C1D22 on light spines, #E9E2D2 on very dark ones, else white 0.86); v4 Inter 900 6.8px uppercase between hairline rules at 9%, 9% + 2px and 20% from the bottom.
- Hover tooltip 8px above the spine: #141518, white Inter 600 10.5px, padding 5px 10px, radius 5px, shadow 0 8px 20px rgba(0,0,0,0.28), the name in Title Case ("Glacier Echo").

ASSETS
- room.jpg (2752x1536): the room photo; its empty floating shelf holds the spines.
- c1.jpg ... c6.jpg (1280x1280): the six covers, in list order; also cropped into the disc labels.

HOW IT RENDERS
Geometry (on resize): DPR = min(devicePixelRatio, 2). Sleeve size S = min(0.33H, 300), centred at (0.427W, 0.345H), top-left (L, T). Disc radius Rd = 0.475S; disc centre (L + S/2 + x*0.67S, T + S/2), x = 0 inside, 1 out.
1. Sleeve: two DOM copies (one leaves while the other arrives). An SxS box with perspective 1500px holding a preserve-3d body (origin left middle): the front face (canvas with the baked cover, radius 2px) and a spine face on its left edge (rotateY(-90deg) about its right edge, width = thickness, 5px at rest). Front shadows: 1px 1px 0 rgba(206,196,180,0.95) and 2px 2px 0 rgba(160,150,134,0.92) as paper edges, then soft rgba(40,30,20) drops at 6px 12px 14px 0.24, 14px 28px 40px 0.20, 28px 48px 84px 0.12.
2. Cover texture, baked once at S*DPR: the cover; overlay fine noise (0.14) and blotchy 1/16-scale noise (0.12); a soft-light diagonal light (white 0.55 top-left to black 0.45 bottom-right); ring wear where the disc rubbed the print: short arcs in rgba(246,240,229) at radii 0.470, 0.458 and 0.163 of the size, brighter on one random side (pow(max(0, 0.30 + 0.70*cos(a - phase)), 1.3)) and broken up by noise, plus 420 scuff specks, composited 'screen'; frayed light edges whose depth follows noise and grows at the corners; a faint corner crease; multiply grime 5% in from each edge (rgba(120,108,92,0.30)); a 1px rgba(244,238,226,0.38) edge line. Use a seeded mulberry32 RNG; 1-D noise = value noise of 7, 23, 83 cells weighted 0.5/0.3/0.2.
3. Deck canvas (2D, behind the sleeves, left L - 0.08S, top T - 0.34S, 2.0S x 1.66S). Order: the disc's wall shadow (blurred circle, rgba(38,28,18,0.42), blur 0.07Rd, offset 0.030S, 0.050S), the rotating disc, the groove sheen, the sleeve-mouth shadow, the tonearm.
4. Disc texture, per record: radial #121214 to #0C0C0E; one stroked circle per groove from 0.36 to 0.966Rd, step max(0.5, R/300) device px, each randomly white (alpha 0.02-0.07) or black (double); five dark track gaps at 0.47, 0.575, 0.68, 0.79, 0.895Rd; 46 brighter groove runs, 7 scratches and 30 dust specks so the spin reads; lead-in band at 0.979Rd, dead-wax ring at 0.346Rd. Label (r = 0.333Rd): label colour; a round crop of the cover at 0.72r with a white ring; ring text "SONIC ATLAS  ·  KYOTO RAIN  ·  SIDE A  ·  33⅓ RPM  ·  SA-01  ·  " in JetBrains Mono 600 at 0.118r, set letter by letter on radius 0.855r, centred at the top, spread to 97% of the circle; grain, edge darkening, a #E2DCD1 spindle hole (0.075r).
5. Groove sheen (fixed light, the record turns under it): a second baked ring texture with white grooves (alpha 0.45-1), brighter lead-in and dead wax, gaps cut out. Each frame mask it 'destination-in' with a conic gradient at angle psi with two opposite lobes (alpha 1 at 0, 0.8 at +-0.02, 0.42 at +-0.045, 0.14 at +-0.08, 0.04 at +-0.12, 0 beyond +-0.19 turn, repeated at half a turn) and draw it 'screen' at 0.92 + 0.08*sin(1.3t). psi = -1.95 + 0.26*sin(0.85t) + 0.10*sin(0.37t + 1.3) + 0.55*(1 - x). Add a diffuse conic of rgba(225,230,238) peaking at 0.20 on the same lobes, clipped to the vinyl ring (0.34-0.985Rd). Then shade the disc where it leaves the sleeve: from x = L + S, black 0.62 to 0 over 0.075S.
6. Tonearm (Canvas 2D, lengths in Rd): pivot at the slid-out disc centre + (0.95, -0.95); tube 1.01 long, then a 0.19 headshell bent +0.40 rad. Solve the play angle so the stylus lands at radius 0.80 (scan 1.40-2.40 rad) and the rest angle so it sits off the disc at 1.17. Parts: plinth r 0.17 (#46474C to #1C1D20), steel counterweight from -0.15 to -0.38 (width 0.135), chrome tube (width 0.05), gimbal r 0.095 with a conic chrome gradient and screw cap, headshell with finger lift, black cartridge and two screws. CHROME stops #5E5F63, #A9AAAD .18, #F7F7F5 .36, #FFFFFF .46, #C9CACC .58, #7D7E82 .82, #4A4B4F; STEEL #1E1F22, #55565B .22, #C9CACE .40, #8E8F94 .50, #3A3B3F .75, #18191B. Shadows are blurred black silhouettes: base offset (0.020, 0.032), blur 0.018, alpha 0.40; arm offset (0.034 + 0.05*lift, 0.050 + 0.07*lift), blur 0.020 + 0.02*lift, alpha 0.36 - 0.10*lift. A lifted arm scales 1 + 0.035*lift about the pivot. Cache the arm canvas by (angle, lift).
7. Sleeve flight (the key effect). On the shelf a sleeve is the same box turned 90deg so only its spine face shows. For progress u, e = 0.5 - 0.5*cos(pi*u). With the shelf spine rect (x, y, w, h): s0 = h/S, d0 = w/s0. The body's left-middle anchor follows a cubic Bezier A0 = (x + w, y + h/2), A1 = A0 - (0, 1.25h), A2 = A3 + (0.04S, 0.50S), A3 = (L, T + S/2). scale = lerp(s0, 1, smoothstep(0.06, 1, e)); rotateY = 90*(1 - smoothstep(0.14, 0.94, e)) deg; spine-face width = lerp(d0, 5, smoothstep(0.06, 0.86, e)); transform translate3d(tx, ty, 0) scale(s) rotateY(theta). Move perspective-origin with it (tx + 0.5*S*s*cos(theta), S/2 + ty) so an edge-on sleeve collapses onto the spine line instead of shearing over its neighbours. The spine face holds the printed spine at shelf size scaled (d/w, S/h), so at u = 0 it matches the shelf spine exactly.

INTERACTION
- Hover a spine: it rises 24px above its neighbours with a growing shadow (a = lift/24: 3a 13a 14a rgba(28,20,12,0.34a), 7a 5a 12a rgba(28,20,12,0.16a)); its tooltip fades in and rises 5px.
- The spine of the record on the wall stays raised 7px.
- Click a spine: swap to its record (ignored mid-swap). The new sleeve leaves from the spine's current, possibly hovered, position.
- Play button toggles play; paused, the disc spins down and the EQ bars rest at 3px.

MOTION
- Spin 200deg/s (33⅓ rpm); live, speed eases to its target at rate 3/s; during a swap it follows the timeline.
- Spine springs (semi-implicit Euler, dt capped at 0.05 s): hover k 260 c 32; selected k 180 c 27; tooltip k 900 c 60.
- Swap timeline, tau seconds after the click, 1.58 s in all:
  0.00-0.30 arm lifts (smoothstep(0, 0.07)*(1 - smoothstep(0.22, 0.30))) and swings to rest (easeInOutCubic, 0.04-0.28).
  0.06-0.40 disc slides into the sleeve (easeInOutCubic); spin falls to 0 (1 - smoothstep(0.06, 0.34)); disc hidden 0.30-1.08.
  0.30-0.74 old sleeve flies back into its slot (u 1 to 0), then hides; its spine drops.
  0.30-0.46 title slides up 105% (easeInOutCubic); at 0.52 kicker, title and side line switch and the new title rises from +105% (easeOutCubic, 0.24 s).
  0.48-1.08 new sleeve turns out of the shelf (u 0 to 1); its spine rises to 7px.
  1.08-1.42 new disc slides out (easeOutCubic); spin returns with smoothstep(1.08, 1.58).
  1.26-1.50 arm swings back (easeInOutCubic), lifted 1.24-1.56, and settles on the groove.
- EQ bar i: 4 + 9*(0.5 + 0.5*sin(8.2t + 1.7i)) px.

RECORDING MODE
?capture=1 shows a fake cursor (40px SVG arrow "M5 3.5L26 16.5L16.5 18.8L12.2 27.5L5 3.5Z", fill #0B0C0E, white 2.6 stroke, drop shadow). window.__ready() is true once textures are built and images decoded; window.__seek(t) stops the live loop and renders time t. Script (4 s): hovers on spine 18 (MOSS) 0.64-1.02 s, 20 (HARBOR) 1.02-1.24 s, 21 (Glacier Echo) 1.24-1.98 s, eased with 1 - (1 + kx)e^(-kx) (k 16 up, 14 down); click at 1.50 s swaps Kyoto Rain (spine 11) for Glacier Echo (spine 21). Cursor: (0.565W, 0.445H) to spine 18 at 42% height (smoothstep 0.12-0.72), to spine 21 (0.72-1.44), press to scale 0.88 around 1.44-1.66, then from 2.02 a 0.92 s easeInOutCubic glide with a 30px arc onto the disc (centre + (0.10Rd, 0.62Rd)). Integrate the disc angle in fixed 1/240 s steps so every frame is reproducible.

QUALITY BAR
- 60 fps at DPR 2 at 1440x900; textures baked at load and on resize, never per frame.
- The sleeve leaves and enters the shelf as a real thin box: edge-on it is exactly the shelf spine, with no shear across neighbours and no pop at either end.
- The record reads as vinyl: fine grooves, visible track gaps, a light bow-tie that stays still while disc and label turn.
- Covers look like worn cardboard (ring wear, frayed corners), not flat pictures.
- The arm is chrome and steel with soft wall shadows, and the stylus lands on the record.
- No glows, no coloured borders, no extra UI on the wall.
```

### Asset prompts

#### room.jpg (2752×1536, JPEG)
The full-screen background photo; the spines stand on its empty floating shelf and the brand is offset to clear its window frame. Written as a sharpening pass over an earlier version of the same photo; without a reference image, drop the "attached" and "Every object must stay" sentences.

```text
Recreate the attached interior photograph as a sharper, higher-resolution version of the SAME photo: the same room, same camera position, same lens and perspective, same composition and crop.
Bright minimal Scandinavian living room: a large black-framed floor-to-ceiling window on the left with soft green trees outside, a bare warm off-white plaster wall (#D3CDBF, #E1DFD8) lit by soft daylight, a long empty white floating shelf mounted across the middle of the wall, a cream boucle armchair with a white cushion bottom left, a pale oak sideboard with a silver turntable on top and vinyl records in its open cubbies on the right, pale oak floor.
Every object must stay exactly where it is in the reference, at the same size; the floating shelf must stay empty and at exactly the same height and length. Do not add or remove anything. Only increase resolution and crisp photographic detail (clean edges, fine plaster texture, no blur, no JPEG artefacts).
No text, no labels, no logos, no people.
It is the full-screen background of a web page, shown at 1440x900 and 2880x1800.
```

#### c1.jpg – c6.jpg (1280×1280, JPEG)
Square cover art, one per record; drawn onto the hanging sleeve (with baked wear) and cropped into the disc label. One prompt with the variant line swapped in; written as a sharpening pass over earlier covers, so without a reference drop the "attached" and "Keep the exact same" sentences.

```text
Recreate the attached album cover art as a sharper, higher-resolution version of the SAME image. <VARIANT>
Keep the exact same composition, subject, pose, crop, framing, proportions, colours and style as the attached reference; do not add, remove or move anything. Only increase resolution and crisp detail (clean edges, fine texture, no blur, no JPEG artefacts).
Square full-bleed artwork filling the whole canvas edge to edge. No text, no labels, no logos, no border, no frame, no vinyl record, no sleeve mockup, no shadow.
It will be shown as the printed cover of a 12-inch record sleeve hanging on a wall, about 600 px on screen.

Variants:
c1 Kyoto Rain: a stylised Japanese woodblock-print great wave in slate blue-grey (#634F68, #66344C) with black (#080912) linework curling over a small mountain, flat vermilion orange sky (#DC522E), a crimson sun disc top right.
c2 Glacier Echo: a close, centred, front-facing black-and-white portrait of a woman's face toned in icy cyan-blue (#04173E, #306B8B, #B0D7E1, #E9F6F8), high-contrast studio light, calm stare, photographic grain.
c3 Sun Courtyard: flat minimalist architecture illustration, a terracotta (#BC693E, #793B2E) wall with an arched doorway, deep cobalt shadow planes (#315289, #182444), a yellow sun half-set behind the wall top right.
c4 Night Prism: moody low-key studio portrait of a young man with swept dark hair looking down to the right, magenta and violet rim light (#541952) on a near-black background (#110817, #07040C), cinematic film grain.
c5 Emerald Study: flat mid-century geometric botanical pattern, a central stem with pointed leaves, quarter circles and arches in forest green (#0A3225, #3B6349), sage (#819A79) and cream (#EBE0C1).
c6 Red Canyon: desert canyon landscape, eroded red-rock cliffs (#6E2718, #D4A370) in the lower half, a black mesa silhouette on the horizon, flat warm sand-yellow sky (#EFD098) filling the upper half.
```
