## 10 · Ochre Atelier
> A paint-shop box builder on a brushed-steel counter: open the studio box, scoop pigments onto a porcelain palette, pour an oil, pack a tool and print the commission slip.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that lets you build a studio box at "Ochre Atelier", an artist-pigment shop. Plain HTML, CSS and JavaScript, Google Fonts Bricolage Grotesque (600–800), Inter (400–700) and JetBrains Mono (500/700), and the photo assets in assets/ listed under ASSETS. Nothing scrolls.

LOOK
- A fixed 1440×900 stage, scaled by min(innerWidth/1440, innerHeight/900), top-aligned and centred, over a full-viewport brushed-steel canvas. A full-bleed coral bar (44px × scale, #F08672 → #EC7560) runs along the top.
- Nav (white Inter 600 13px): Home, Build Your Box (active, 1.5px underline), Pigments, Oils, Brushes, Guide; right, "How it works" with a circled "?" that opens a 300px card: "Build your studio box" / "Pick pigments from the pans, pour an oil over the palette, pack one tool, then finish the box for your slip."
- Brand at 40,64: "OCHRE / ATELIER", Bricolage 800, 31px, line-height .9, letter-spacing -0.025em, #0B5C60.
- Hero copy at 40,196 (330px wide): h1 "Good color / starts in a box." in Bricolage 700 54px, line-height .98, letter-spacing -0.035em, #0C4245. Below it, Inter 15px/1.55 #2E373D: "Hand-mulled mineral pigments, cold-pressed oils and studio tools, packed to order." A teal (#0B5C60) pill, 50px tall, centred at 736,802: "Open your studio box".
- The box: 680×416 at 396,340, over a blurred shadow (rgba(10,16,20,.40), blur 22px, offset 10,16) and a tight contact shadow (rgba(6,10,12,.55), blur 5px).
- Workbench, after opening:
  - Left: eight 140×102 pans in a 2×4 grid (x 40/194, y 150 + row×168), each labelled below in Inter 600 12px with the price in #4D565D: Titanium White €4.00, Yellow Ochre €4.50, Vermilion €6.50, Cobalt Blue €7.00, Viridian €5.50, Raw Umber €4.00, Rose Madder €6.00, Lamp Black €3.50.
  - Top centre: three 196px bottles at x 616/736/856, labelled in 10.5px caps (.13em): LINSEED, WALNUT OIL, DAMMAR.
  - Right column at x 1262: Kolinsky Brushes €12.00 (290×34, y 196), Palette Knife €9.00 (262×37, y 376), Glass Muller €16.00 (103×150, y 566).
  - A chosen item's label gains a 7px colour dot with a white ring.
- Dock: a 560×54 pill at 456,818 (rgba(251,251,249,.93)) with a 9px status dot and line (Inter 600 14px), the total (700 17px, tabular), a coral #E35F49 38px button and a round undo button.
- Slip: a 316px #FBFAF6 receipt with paper noise and a 9px zig-zag edge, in JetBrains Mono, printing down from under the bar at top left: "OCHRE ATELIER" (700 15px, .18em), "COMMISSION SLIP · Nº OA-0418", dashed rules around rows ("Studio Box €14.00", each pigment, the oil as "Incl." in grey, the tool), "TOTAL", a teal "Checkout" pill (turns #2F7A4E, "Commission confirmed") and an underlined "Modify palette".
- Light comes from the upper left everywhere. Every object has a tight dark contact shadow plus a softer cast shadow offset down-right.

ASSETS
- box_open.webp and box_lid.webp (1514×927): the open box, and its lid cut from a closed-box photo with the same footprint; lid over base = the closed box.
- pan_{titanium,ochre,vermilion,cobalt,viridian,umber,madder,black}.webp (420×305), bottle_{linseed,walnut,dammar}.webp (560 tall), tool_brushes/knife/muller.webp.
- daub_0/1/2.png (about 256px, greyscale + alpha) and oil_pool.jpg (510×520, oil on white).

HOW IT RENDERS
- Steel canvas at viewport × DPR (capped at 2), drawn at load and 140ms after a resize.
  - Light: a linear gradient from (0,0) to (W, .55H) with stops #737A81, #9AA1A7 .12, #D6DADE .26, #CBD0D4 .33, #8D949B .47, #A8AEB4 .62, #C8CDD2 .76, #8E959C .89 and #6F767D at 1. On top go a white radial highlight (alpha .20) at (.30W, .30H) with radius .42W, and a vignette to rgba(20,26,32,.30).
  - Brushing: one getImageData pass with a seeded LCG. Each row gets a random-walk tone (walk = walk·0.86 + (r−.5)·0.8; tone = (r−.5)·4 + walk·2.6). Then add horizontal streaks: white noise box-blurred with a prefix sum over a random radius of 40–260px × DPR, amplitude 15–29. Add fine noise ×2.6, slightly bluer in the blue channel.
- Daubs: one canvas per pigment, colourised once at load with a gradient-map LUT over the grey photo. Luma is remapped (L−62)/178. The stops are deep×.55 at 0, deep at .16, base at .38, light at .6, specular at .82 and white at 1. Each pigment has four colours. For example Vermilion is #861808 / #D5361B / #F06C46 / #FFE2D6.
  - Daubs are drawn at 68×59 and land in 8 slots on an ellipse (radii 104×84) around the palette centre at 613.4,518.3. The slot angles are 215, 325, 35, 145, 270, 90, 180 and 0°.
- Oil pool: 104×89 with mix-blend-mode: multiply, centred on the palette. Each oil gets its own CSS filter: linseed saturate(.8) brightness(1.06), dammar saturate(.3) brightness(1.12).
- Pour stream: one SVG quadratic curve from the bottle's spout to the palette, drawn as three strokes:
  - a dark edge (5px, rgba(110,62,6,.55))
  - an amber core (2.2–4px)
  - a 1.1px cream highlight.
  Four droplet ellipses travel down the curve.
- One render(state, t) writes transforms and opacity through a style cache; hover lift is a registered property --h.

INTERACTION
- "Open your studio box" (or Build Your Box) opens the box; a Titanium White base drops onto the palette 0.58s later.
- A pan click scoops a daub to the next free slot; a second click removes it. A bottle click pours that oil (ignored mid-pour). A tool click packs it into the right compartment and returns any previous tool.
- The dock button walks the steps: "Add pigments →", "Add oil →", "Add a tool →", "Finish box →". Finish prints the slip, and the button then reads "Slip printed".
- Undo closes the slip or reverts the last step. Checkout confirms. Modify palette closes the slip. Home resets the page.
- Status lines: "Titanium White base.", "<Pigment> added.", "Walnut oil on top.", "<Tool> packed.", "One very rich palette.", "Commission confirmed."
- The total rolls up over 0.35s.

MOTION
- The closed box breathes ±1.6px. On open:
  - The hero copy slides 26px left and fades out over 0.34s.
  - The box springs from scale 1.06, y −30 to its rest (ω 10, ζ .82).
  - The lid rises 54px (ease-out, 0.26s), then accelerates up 980px with scale +0.22 and 2.5° of rotation (ease-in, from 0.16s for 0.4s). It stays opaque while a blurred shade over the interior fades out over 0.34s.
- Pop-ins use the analytic damped spring 1 − e^(−ζωt)(cos ωd·t + ζω/ωd · sin ωd·t): pans from the left at 0.3s (ω 15, ζ .66, 35ms stagger), bottles from above at 0.5s (ω 14, ζ .62), tools from the right at 0.54s, the dock at 0.56s.
- Scoop: the pan dips 5%, and a soft pigment cloud plus 18 seeded specks burst up and fall back.
  - The daub flies 0.48s (ease-in-out cubic) along a quadratic arc (control point 170px above the higher end). It scales .52 → 1 with a +.32 mid-air swell and rotates −28° → 0.
  - It lands with a squash of .17·e^(−7.5t)·cos(2π·2.7t).
  - Its shadow tracks the ground, offset down-right with height.
- Pour, 1.52s: the bottle glides on a 30px arc to the palette, tilting to −112° at scale 1.08 (0–0.42s), pours with a 5° sway (to 1.12s), then returns with the tilt springing back (ω 11, ζ .58). The pool grows from scale .14 (ease-out, 0.8s) with a decaying wobble.
- Tool: a 0.6s quadratic arc (control 190px up) into the cream insert at 927.8,527, rotating to −62°. It settles with a decaying 2.5° wobble; its shadow softens with height; the counter copy ghosts to 28%.
- Slip: prints with a spring (ω 13, ζ .72) from −104%.

RECORDING MODE
- ?capture=1 adds body.is-capture, which shows a black arrow cursor and a white click ring and disables CSS transitions.
- window.__ready() turns true after fonts, images and daub colouring are done.
- window.__seek(t) renders the scripted state at t. Hovers ramp in over 0.18s.
- Script, 7.4s: click Open 0.42; titanium base drops 1.00; Vermilion 1.56, Cobalt Blue 2.12, Yellow Ochre 2.66; Walnut Oil 3.22 (pours to 4.74); Palette Knife 4.62; Finish box 5.60, slip prints 5.62; the cursor rests on Checkout from 6.52. Final total €45.00.

QUALITY BAR
- 60 fps at DPR 2, with transforms and opacity only in the loop.
- Every object must look photographed and lit from the upper left, with contact shadows on the steel.
- The lid never turns translucent. No stickers, badges, step numbers or progress bars.
- The steel must read as brushed metal at 1:1, not as noise.
```

### Asset prompts

#### box_open.webp (1514×927, WebP with alpha)
The open studio box with an empty porcelain palette and a cream insert. Daubs, oil and tools land on it.

```text
An open rigid paperboard presentation box for an artist-pigment shop, its lid removed. Deep teal (#0B5C60) matte printed board with crisp folded edges and very slightly rounded corners, footprint about 1.6:1, walls about 8 cm tall. Inside, a teal board divider splits it into two compartments at about 58% of the width. The left compartment holds a round white glazed porcelain artist's palette plate (flat centre, low rounded rim), empty and spotless. The right compartment is lined with a plain cream (#F3E9D6) card insert. The outer front wall is printed with the wordmark "OCHRE ATELIER" in bold cream (#F3E9D6) geometric sans-serif capitals, centred, plus a thin printed band of loose hand-painted brush strokes in ochre (#D99E2C) and coral (#E8644A) along its lower edge. No other text. Camera: centred, above and in front of the box, looking down at about 60 degrees, so the whole interior is visible and the front wall shows as a band below it. Soft interior shadows in the compartments. Box fills about 90% of the frame width. Photoreal studio product photograph, 100 mm lens, crisp focus at full size, true colours, fine real material detail. Lighting: one large soft overhead softbox from the upper left plus gentle fill, so highlights sit on upper-left edges and shading falls to the lower right. Isolated on a transparent background with no floor and no cast shadow (the page adds its own shadows).

Post: trimmed to the box (1514×927) and saved as WebP with alpha.
```

#### box_lid.webp (1514×927, WebP with alpha)
The lift-off lid, cut from a closed-box photo made with box_open as the reference. It is laid over the open box and flies off on open.

```text
The same deep teal (#0B5C60) printed paperboard box as the reference, from exactly the same camera, framing, scale and light, now closed with its lift-off lid on. The lid is the same matte teal board, a few millimetres larger than the base so its skirt overlaps the top of the base walls, with crisp folded edges. The lid top is printed with the wordmark "OCHRE ATELIER" in large bold cream (#F3E9D6) geometric sans-serif capitals on one line, centred, with a few loose hand-painted brush swashes in ochre (#D99E2C) and coral (#E8644A) printed across its lower third. No other text. Photoreal studio product photograph, 100 mm lens, crisp, one large soft overhead softbox from the upper left. Isolated on a transparent background with no floor and no cast shadow.

Generated with box_open.png as the reference image so both photos share one footprint. Post: the lid (everything above the bottom edge of its skirt, about 784 px down in the 1536×1024 frame, with an 8 px feathered edge) is cut out of this photo and saved as box_lid.webp, cropped exactly like box_open.webp, so the page can lift the lid off the open box.
```

#### pan_{titanium, ochre, vermilion, cobalt, viridian, umber, madder, black}.webp (420×305, WebP with alpha)
The eight pigment pans in the left grid. Make pan_vermilion first, then make each other pan with it as the reference image so all eight match.

```text
One small rectangular brushed stainless-steel pigment pan (rounded corners, rolled rim, about 4:3), filled to the brim with heaped loose dry pigment powder in {COLOUR}. The powder has a soft rounded mound, fine granular texture and one clean shallow scoop mark from a palette knife. Camera: centred, looking down at about 70 degrees, so the pan reads almost top-down with a sliver of its front wall visible. The pan fills about 80% of the frame width. No text, no labels, no logos. Photoreal studio product photograph, 100 mm lens, crisp focus at full size, true colours, fine real material detail. Lighting: one large soft overhead softbox from the upper left plus gentle fill, so highlights sit on upper-left edges and shading falls to the lower right. Isolated on a transparent background with no floor and no cast shadow (the page adds its own shadows).

With the reference image, add: Same pan, same camera, framing, scale and light as the reference image; only the pigment colour changes.

{COLOUR} per file:
- pan_titanium: titanium white (#F2F0EA), a bright clean white
- pan_ochre: yellow ochre (#C98E2A), a warm earthy golden yellow
- pan_vermilion: vermilion red (#D8381E)
- pan_cobalt: cobalt blue (#1E4FB8), a deep saturated blue
- pan_viridian: viridian green (#127A5E), a cool deep emerald green
- pan_umber: raw umber (#5E4630), a cool dark earth brown
- pan_madder: rose madder (#B42A5A), a deep crimson rose
- pan_black: lamp black (#1C1D20), a soft matte carbon black

Post: cut out, trimmed and saved as 420×305 WebP with alpha.
```

#### daub_0.png, daub_1.png, daub_2.png (about 250×256, greyscale + alpha PNG)
Three grey impasto daubs. The page tints them per pigment with a gradient map at load time.

```text
Three separate dollops of thick glossy oil paint in an uncoloured neutral mid-grey (#8E8E8E), each a palette-knife-laid impasto daub about the size of a coin, with a curled peak, soft ridged swirl and wet specular highlights. Seen from directly above. Spread in a row across the frame with wide empty gaps between them so they do not touch. Each daub is a different organic shape. No text. Photoreal studio product photograph, 100 mm lens, crisp focus at full size, true colours, fine real material detail. Lighting: one large soft overhead softbox from the upper left plus gentle fill, so highlights sit on upper-left edges and shading falls to the lower right. Isolated on a transparent background with no floor and no cast shadow (the page adds its own shadows).

Post: each daub is cut out and saved as a greyscale + alpha PNG (daub_0, daub_1, daub_2, about 256 px tall). The page tints them per pigment at load time with a gradient map, so one grey photo serves every colour.
```

#### oil_pool.jpg (510×520, JPEG)
The oil puddle on white. It is multiplied onto the porcelain and grows under the pour.

```text
A small irregular round puddle of clear golden walnut oil (#D9A030) resting on a flat white glazed porcelain surface, seen from directly above. Glossy, slightly darker amber meniscus edge, bright crisp highlights, a few tiny satellite droplets. The puddle sits in the centre and fills about 55% of the frame. The porcelain fills the whole frame edge to edge in plain pure white (#FFFFFF) with no texture, no vignette and no shadow. Photoreal macro product photograph, lit by a large soft overhead softbox from the upper left. No text.

Post: cropped around the puddle and saved as a 510×520 JPEG. The page lays it on the porcelain with mix-blend-mode: multiply, so the white drops out.
```

#### bottle_{linseed, walnut, dammar}.webp (560 px tall, WebP with alpha)
The three oil bottles at the top of the counter. The chosen one lifts, tilts and pours. Any image model.

```text
Three separate images, same camera, light and scale, so the bottles stand as a matched set.

A single small glass bottle of artist's painting medium standing upright, photographed straight on at eye level, centred, filling about 85% of the frame height. {BOTTLE}. A plain rectangular paper label wrapped around the front with the printed text given below in a clean typeface, nothing else printed. Real glass thickness, refraction of the liquid inside, a soft vertical highlight on the upper-left shoulder, crisp label edges. Photoreal studio product photograph, 100 mm lens, crisp focus at full size, true colours. Lighting: one large soft softbox from the upper left plus gentle fill. Isolated on a transparent background with no floor and no cast shadow (the page adds its own shadows).

{BOTTLE} per file:
- bottle_linseed: a 60 ml round Boston dropper bottle in clear glass filled with warm amber linseed oil (#C98B3A), a terracotta (#C9705E) rubber pipette bulb on a ribbed collar; off-white label reading "LINSEED" with "COLD PRESSED" beneath in a small serif
- bottle_walnut: a 60 ml round Boston dropper bottle in clear glass filled with pale golden walnut oil (#E2B860), a polished gold metal pipette bulb and knurled gold collar, the glass pipette visible inside; ochre (#D99E2C) label reading "WALNUT" in bold sans-serif with "GLAZE OIL" beneath and "ARTIST QUALITY · MEDIUM · 60ml / 2 fl oz" in small type
- bottle_dammar: a 120 ml round bottle in deep cobalt-blue glass (#1B2F8F) with a black ribbed screw cap; white label reading "DAMMAR" in a dark grey sans-serif with "SATIN VARNISH" beneath

Post: cut out, trimmed and saved as WebP with alpha, 560 px tall.
```

#### tool_brushes.webp (1000×118, WebP with alpha)
The Kolinsky brush pair in the tool column.

```text
Two artist's paintbrushes lying flat side by side and parallel, perfectly horizontal, bristle tips pointing right, the lower one shifted a little to the right: a round Kolinsky sable brush with a fine point and a flat filbert brush with a wider rounded head. Long lacquered deep teal (#0B5C60) wooden handles with tapered ends, polished gold crimped ferrules, natural reddish-brown sable hair. A small gap between the two brushes. Seen from directly above. The pair spans about 90% of the frame width, centred. No text, no labels, no logos. Photoreal studio product photograph, 100 mm lens, crisp focus at full size, true colours, fine real material detail. Lighting: one large soft overhead softbox from the upper left plus gentle fill, so highlights sit on upper-left edges and shading falls to the lower right. Isolated on a transparent background with no floor and no cast shadow (the page adds its own shadows).

Post: cut out, trimmed and saved as WebP with alpha, 1000×118.
```

#### tool_knife.webp (699×99, WebP with alpha)
The palette knife in the tool column. It is the tool packed in the demo. Any image model.

```text
One artist's painting knife (palette knife) lying flat and perfectly horizontal, blade pointing right: a turned and polished walnut wooden handle with visible grain, a short brass ferrule, a thin cranked steel shank and a pointed trowel-shaped flexible steel blade with a soft brushed finish. Seen from directly above. The knife spans about 90% of the frame width, centred. No text, no labels, no logos. Photoreal studio product photograph, 100 mm lens, crisp focus at full size, true colours, fine real material detail. Lighting: one large soft overhead softbox from the upper left plus gentle fill, so highlights sit on upper-left edges and shading falls to the lower right. Isolated on a transparent background with no floor and no cast shadow (the page adds its own shadows).

Post: cut out, trimmed and saved as WebP with alpha, 699×99.
```

#### tool_muller.webp (358×520, WebP with alpha)
The standing glass muller in the tool column.

```text
A heavy clear-glass pigment muller (the bell-shaped hand tool with a round knob on top and a wide flat ground-glass base, used to grind pigment into oil), standing upright. Thick optical glass with real refraction, faint green tint at the thick edges, frosted flat base. Camera: centred, looking down at about 60 degrees. Fills about 70% of the frame. No text, no labels, no logos. Photoreal studio product photograph, 100 mm lens, crisp focus at full size, true colours, fine real material detail. Lighting: one large soft overhead softbox from the upper left plus gentle fill, so highlights sit on upper-left edges and shading falls to the lower right. Isolated on a transparent background with no floor and no cast shadow (the page adds its own shadows).

Post: cut out, trimmed and saved as WebP with alpha, 358×520.
```
