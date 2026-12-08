## 02 · Horologia Codex
> A warm paper museum viewer where a brass-and-ivory clockwork horse, photographed all the way round, turns from side view to front view under your hand, settles on a crisp photograph and sits on a real floor shadow, with a dense catalogue record beside it.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for Horologia Codex, a Vienna archive of mechanical objects, showing the automaton "Equus Solaris" in a 360-degree specimen viewer. It uses plain WebGL2 (with a 2D-canvas fallback), Google Fonts (Instrument Serif regular and italic; Inter 400/500/600; IBM Plex Mono 400/500), inline SVG icons, and these files from assets/: turn/t000.webp to turn/t119.webp (the turntable), turn/flow.webp (motion between frames), owl.jpg, thumb_owl.png, thumb_equus.png, detail_barrel.jpg and automaton_closeup.jpg.

LOOK
- Full-viewport app, no scroll, user-select none. Palette: paper #efe9dd (page), lifted paper #f4efe5, card #f7f3ea, card-hi #fbf8f2, rule #ddd4c3, soft rule rgba(120,104,78,0.16), strong rule #cbbfa9, ink #1e1c19, ink-2 #4f493f, ink-3 #857b6b, ink-4 #a89d8b, accent #b8582a (deep #9c4720, wash rgba(184,88,42,0.075)). Ease cubic-bezier(0.22,1,0.36,1). Hairlines are 1px, corners 2-3px, no heavy shadows.
- Grid of three columns, full height: 212px left rail | minmax(560px,1fr) stage | 372px record panel.
- Shared label style: IBM Plex Mono 500 9.5px, letter-spacing 0.14em, uppercase, #857b6b.
- LEFT RAIL (padding 30px 18px 20px 22px, 1px right rule). "Horologia" / "Codex" on two lines in Instrument Serif 29px, line-height 0.98, -0.012em; under it the label "Vienna · Vol. II". Nav (30px below, 1px gaps) of seven rows, each a 16px line icon (stroke 1.15, #857b6b) plus a 13px Inter name (weight 450, #4f493f) over a mono 9.5px count (#a89d8b): Home / Overview, Featured / 12 objects, Timepieces / 38 objects, Automatons / 14 objects, Orreries / 9 objects, Music boxes / 21 objects, Blueprints / 46 sheets. Rows pad 7px 8px 7px 10px with a 12px icon gap. Automatons is active: accent wash background, a 1.5px accent bar on the left edge (it scales in from 40% height), accent icon and count, ink name at weight 500. Pinned to the bottom, a featured essay card (#f7f3ea, 1px rule, 1.5px accent left border, padding 13px 13px 14px 15px): label "Featured essay", automaton_closeup.jpg cropped 4:3 (zooms to 1.035 on hover), "Gears beneath carved ivory." in Instrument Serif 20px, "Inside Lindner’s 1784 escapement, plate by plate." in Inter 11px #857b6b, and "Read essay →" in mono 9.5px uppercase with a 1px #cbbfa9 underline.
- STAGE. One canvas fills it. Top-left (24px, 26px): two specimen tabs 150×118px, 10px apart, translucent card (rgba(248,244,236,0.72)), 1px rule, radius 2. Each has a mono 9px index top-left ("01", "02"), a cut-out thumbnail fitted in 92×54px with a soft drop shadow, the name in Instrument Serif 16px and a Latin line in italic 11.5px: "01 Clockwork Owl / Noctua mechanica" and "02 Equus Solaris / Machina equina". The active tab is card-hi with an accent border and index. Top-right (30px, 30px): a small rotate icon and mono 10px #857b6b "Drag to turn · Scroll to zoom ·" then an underlined "Reset". Left edge, vertically centred: a column of four 34px square tools 7px apart (card-hi, 1px rule): auto-rotate (solid accent, white icon, soft accent shadow; its icon spins while on), zoom in, fit to stage, mechanism notes. Bottom-left (26px, 30px): a scale bar with end ticks and the mono label "10 cm". Bottom centre (24px up): an orbit control 30px tall (left-turn button, mono 10.5px readout "360° · +90°", right-turn button, soft-rule dividers) and under it the caption "Wind the mainspring, and forty-two gears wake in silence." in Instrument Serif italic 22px #34302a.
- RECORD PANEL (padding 20px 22px 22px 18px, 14px gaps). Top bar: a 32px search field (#f4efe5, 1px rule, radius 3, search icon, placeholder "Search makers, eras, mechanisms" in 11.5px #a89d8b), a bell button and a 28px round "HC" avatar (#23201c, paper text, Instrument Serif 13px). Below, the record sheet fills the height (#f7f3ea, 1px rule, padding 20px 20px 16px): label "Automaton · Object HC-1784.02" with bookmark and expand icons on the right; the title "Equus Solaris" in Instrument Serif 52px, line-height 0.92, -0.022em; "Machina equina horologia" in italic 18px #857b6b; three mono tags (9.5px, 4px 8px padding, 1px rule): Automaton, Brass & ivory, Key-wound; the description in Inter 12.25px/1.58 #3b362f: "Commissioned for an imperial Viennese Kunstkammer, Equus Solaris pairs a gilded brass chassis with hand-carved relief ivory plates. A concealed key-wound fusee drives forty-two gearwheels that lift the stride and turn the neck."
- Era line 26px below: a 1px #cbbfa9 rule spanning 1700 to 1850, 7px ticks at 1700, 1730, 1770, 1830 and 1850, a 3px accent band at 18% opacity from 1730 to 1770, and a 2×15px accent marker at 1784 with "1784" above it in mono 9px accent; under it mono 8.5px uppercase #a89d8b labels Baroque, Rococo, Neoclassical spread across.
- "Key specs" block (15px margin, 12px padding, 1px top rule): five 27px rows with a soft-rule underline, each a 14px icon, an 11.75px #857b6b key and a right-aligned 11.75px weight-500 ink value with tabular numbers: Height 48 cm, Weight 14.2 kg, Mechanism 42 brass gears, Run time 6 min per winding, Maker Atelier Lindner, Vienna. "Provenance" block: a building icon with "Habsburg Mechanical Cabinet, 1784–1891. Transferred to the Horologia Codex Archive, Vienna." and a map-pin icon with "On view in Gallery IV, case 12". At the bottom of the sheet, a close-up card (card-hi, 1px rule): a 66px square of detail_barrel.jpg, "Close-up detail" in Instrument Serif 19px, "Fusee train and blued pivots behind the ivory girth plate." in 10.75px #857b6b, and a chevron that nudges 2px right on hover.
- The owl record: "Automaton · Object HC-1776.01", "Clockwork Owl", "Noctua mechanica aurelia", tags Automaton, Gilded bronze, Fusee chain, "A companion cabinet piece to Equus Solaris. Twin verge escapements turn the head and lift the layered brass plumage on the hour, while a chest window shows the copper wheelwork at rest.", Height 31 cm, Weight 6.8 kg, Mechanism 28 brass gears, Run time 4 min per winding, Maker K. Halden, Augsburg, provenance "Augsburg Guild Treasury, 1776–1864. Paired with the Lindner collection in Vienna.", "On view in Gallery IV, case 9", caption "A single brass cam turns the gaze before the hour strikes.", year 1776.
- The specimen is a real photograph, not an illustration: gilded brass with patina and engraving, warm carved ivory, a copper and brass gear train in an open barrel, a brass-wire mane and tail, soft large museum light from the upper left and the real soft contact shadow on a paper floor. Its backdrop is the page paper itself, so the horse stands on the page with no visible frame.

ASSETS
- turn/t000-t119.webp: 120 square 1536×1536 photographs (WebP q84, about 100 KB each), 3 degrees apart. Frame 0 is the right profile (head to the right), frame 30 faces the camera, frame 60 is the left profile. Every even frame is a re-photographed keyframe, every odd frame a flow morph between its neighbours. The hooves sit at 92.7% of the frame height and the turning axis at 50.6% of its width.
- turn/flow.webp: 1536×1280 lossless atlas of 12×10 tiles, each 128×128. Tile i holds the optical flow from frame i to frame i+1 (frame 119 to frame 0 in the last tile): R = dx, G = dy in pixels of the 1536 px frame, 128 = no motion.
- owl.jpg: 1536×1536, the owl at the horse's scale on the same paper backdrop and floor.
- thumb_equus.png 125×108 and thumb_owl.png 55×108: transparent cut-outs for the tabs.
- detail_barrel.jpg 800×800: close-up of the barrel gear train. automaton_closeup.jpg 1200×1200: the essay image.

HOW IT RENDERS
- The stage canvas is sized to the stage at min(devicePixelRatio, 2). The specimen square F = min(0.80 × stage height, 0.90 × stage width); its top is 0.858H − 0.927F (so the hooves rest at 85.8% of the stage height) and its left is W/2 − 0.506F. Zoom scales this square about a pivot at the stage centre x and 62% down the square, so the hooves stay above the caption.
- WebGL2 draws one quad over that square. For a fractional position p, i = floor(p) and t = p − i. The fragment shader reads the flow d for tile i at the pixel (in frame uv, d = (texel × 255 − 128) / 1536; the lookup is clamped half a texel inside the tile), samples frame i at uv − t·d and frame i+1 at uv + (1 − t)·d, and mixes them by t. The head and legs therefore travel between photographs instead of doubling. The owl texture is mixed in by a separate amount for the specimen switch. Frame textures are mipmapped (LINEAR_MIPMAP_LINEAR), clamp to edge, uploaded on first use and kept in a 12-entry least-recently-used cache; the flow atlas is uploaded raw (no colour conversion, LINEAR). The canvas is transparent outside the quad.
- Without WebGL2, the 2D canvas draws frame i and dissolves frame i+1 over it only across the middle 30% of each step (alpha = smoothstep((t − 0.35) / 0.3)), with high-quality image smoothing.
- Frames load six at a time in the order every 8th, then every 4th, every 2nd, then the rest, retrying a failed file up to three times. Until a frame arrives, the nearest loaded frame stands in, so the viewer is usable at once.
- The readout yaw is round(90 − 3p) wrapped into (−180, 180], printed as "360° · +42°" with a true minus sign; for the owl it reads "360° · still". The scale bar is 10 × 0.85 × (square size) / 48 px wide: the 48 cm horse spans 85% of the square.

INTERACTION
- Drag on the stage (pointer capture, touch-action none, grab and grabbing cursors): 15.5 px of travel per frame, dragging left brings the head round toward you. On release the turn coasts and slows to rest. Dragging is off for the owl.
- Wheel: zoom −deltaY × 0.0011 (× 24 in line mode), clamped 1 to 1.45. The zoom tool adds 0.15; fit returns to 1.
- Auto-rotate toggles a constant 4.5 frames per second (13.5° per second). Reset eases to frame 0 and zoom 1. The orbit buttons turn 10 frames (30°) left or right; the arrow keys turn 4 frames (12°); Escape closes the modal.
- Mechanism notes eases to the profile and shows three pins (a 9px accent dot with a paper ring and a mono 10px label on a translucent paper chip) at frame fractions (0.50, 0.44) "Fusee & 42-gear train", (0.72, 0.27) "Carved ivory crest" and (0.685, 0.615) "Cam-driven foreleg". They fade out within 2.5 frames of the profile.
- The tabs switch specimens: the record, caption and era marker swap and the horse dissolves into the owl still. Nav rows set the active row. The bookmark toggles an accent filled state.
- The essay card, the close-up card and the expand icon open a modal over rgba(28,24,19,0.58) with a 10px backdrop blur: a min(560px, 88vw) card-hi panel, a square image, a 26px serif title and a 12px note, and a mono Close button. Essay: "Gears beneath carved ivory" / "How Lindner’s workshop hid a fusee and forty-two wheels inside a carved ivory body, plate by plate." Detail: detail_barrel.jpg, "Escapement & ivory girth" / "Hand-filed brass arbors and blued steel pivots behind a carved ivory plate. Atelier Lindner, Vienna, 1784." A click outside closes it.

MOTION
- While dragging, the position follows the hand with 1 − e^(−14·dt). Release velocity is the running average omega = 0.5·omega + 0.5·clamp(frames/s, −90, 90). The coast moves by omega·dt and decays omega by e^(−3.8·dt) until |omega| < 0.05.
- At rest the position eases to the nearest even frame (1 − e^(−5·dt)), so the specimen always rests on a re-photographed keyframe. Eased turns (reset, steps, keys, notes) take the shortest way round to an even frame with 1 − e^(−6.5·dt).
- Zoom follows its target with 1 − e^(−9·dt); the specimen dissolve with 1 − e^(−7·dt). The canvas redraws only when something changed.

RECORDING MODE
- With ?capture=1 the body gets class is-capture, which shows a 40px white arrow cursor (black 2.4px stroke, soft drop shadow, scale 0.9 while pressed) and hides the system cursor. window.__ready() is true once the fonts, all 120 frames, the flow atlas, the owl and every page image have loaded. window.__seek(t) is a pure function of t over 7.4 s.
- 0-0.8 s: the profile rests while the cursor eases in from (0.97, 0.68) to (0.70, 0.46) of the square and presses at 0.78 s.
- 0.8-2.7 s: a drag from frame 0 to 24 on a cubic Hermite curve with start slope 0 and end slope V = 8 × 2.6 / (1 − e^(−2.6 × 1.7)) ≈ 21.05 frames/s. The cursor moves with the turn at 15.5 px per frame, along a slight upward arc.
- 2.7-4.4 s: release; the turn coasts as 24 + 8 × (1 − e^(−2.6τ)) / (1 − e^(−2.6 × 1.7)) and lands exactly on frame 32 (−6°, just past dead front). The cursor glides on and slows (k = 7), then from 4.4 s drifts over 0.85 s to the near forefoot (0.37, 0.78).
- 5.2-6.45 s: two wheel notches, zoom = 1 + 0.08·smoothstep((t − 5.2)/0.55) + 0.08·smoothstep((t − 5.85)/0.6), giving 1.16. Hold to 7.4 s.
- Good thumbnail: t = 2.30 s (frame 16, a three-quarter view).

QUALITY BAR
- 60 fps while dragging at DPR 2. No decode hitches; no blank frames while loading.
- The horse is razor sharp at 2x (carving, rivets and gear teeth readable) and stands on its real contact shadow. No visible frame edge, halo or colour step around the photograph.
- Mid-turn there are no double images of the head or legs. The rest pose is always a crisp keyframe.
- Hairlines, small type and tabular numbers read cleanly. Nothing overflows at 1440×900. No extra badges, pills or neon.
```

### Asset prompts

#### turn/t000.webp … turn/t119.webp (1536×1536, WebP)
The 120-frame turntable the viewer turns. First a soft image-to-video turntable of the automaton was retimed with optical flow to even 3-degree steps. Every 4th frame was then re-photographed at 2048×2048 with an image model: frame 0 from the soft video frame (keyframe 0 restore below), each next keyframe from the previous sharp keyframe warped to the new angle (chained repair below), and the loop seam frame from its soft frame with a nearby sharp keyframe attached (independent restore below). The frames halfway between were made the same way: the two neighbouring keyframes warped to the middle angle, morphed together and repaired with the chained prompt. That gives a sharp keyframe on every even frame, and each odd frame is a flow morph between its two neighbours. Every frame was then flat-fielded onto the page paper (#efe9dd) with a faint light pool, keeping the real floor shadow. Inside an 11% edge band, the floor falloff and the shadow tail ease onto the exact paper.

Source turntable (an image-to-video model, 720p):

```text
A slow 360-degree turntable rotation of an antique late-18th-century horse automaton built from gilded brass and hand-carved ivory panels, with an exposed brass and copper gear train in its barrel, a key-wind stem on its back, a brass-wire mane and tail, riveted straps and articulated brass legs. It stands on a seamless warm cream studio sweep under soft, large museum studio light, a soft contact shadow under the hooves. Locked-off camera at the horse's mid height with a long lens, the horse fills most of the frame height, starts in right profile and turns so its head comes toward the camera. Photoreal, no text, no people.
```

Keyframe 0 restore (any image model that accepts a reference image; attach the soft frame):

```text
Restore this exact photograph at high resolution. The attached image is a soft, low-resolution video frame of a museum specimen: an antique late-18th-century horse automaton built from gilded brass and hand-carved ivory panels, with exposed brass and copper gear trains in its barrel, standing on a seamless warm cream studio sweep.

Keep EVERYTHING identical to the attached frame: the exact camera angle and height, framing and crop, the pose, the silhouette, every leg position, the tail, head and ear angle, the position of every panel, rivet, gear, joint and carving, the proportions, the same warm cream background (#EEE6D5) and the same soft contact shadow on the floor under the hooves. Do not move, add or remove anything.

Only raise the fidelity, as if re-shot on a 100-megapixel medium-format camera with a sharp macro lens at f/11: crisp floral relief carving in the warm ivory, fine engraving, polish and gentle patina on the gilded brass, sharp rivet heads and gear teeth, clean hard edges on the legs and ears, fine individual strands in the brass-wire tail and mane. Same soft, large museum studio lighting as the frame, natural colours, photoreal, no blur, no noise, no compression artefacts, no haze.

No text, no labels, no logos, no watermark, no border. The image is shown large at 2x on a cream museum viewer page.
```

Independent keyframe restore (attach the soft frame first, a sharp keyframe second):

```text
Restore the FIRST attached image at high resolution. It is a soft, low-resolution video frame of a museum specimen: an antique late-18th-century horse automaton built from gilded brass and hand-carved ivory panels, with exposed brass and copper gear trains in its barrel, standing on a seamless warm cream studio sweep.

The SECOND attached image is a sharp high-resolution photograph of the very same automaton from a nearby angle. Use it only as the material and detail reference: the same ivory carving style, the same brass colour and patina, the same rivets, straps, joints, gears, brass-wire mane and tail.

Keep EVERYTHING from the FIRST image: its exact camera angle and height, framing and crop, the horse's pose and turn angle, its silhouette, every leg position, the tail, head and ear angle, where each panel, strap, joint and gear sits, the proportions, the same warm cream background (#EEE6D5) and the same soft contact shadow on the floor. Do not move, add or remove anything; do not copy the pose of the second image.

Only raise the fidelity, as if re-shot on a 100-megapixel medium-format camera with a sharp lens at f/11: crisp floral relief carving in warm ivory, fine engraving, polish and gentle patina on the gilded brass, sharp rivet heads and gear teeth, clean hard edges on legs and ears, fine individual strands in the brass-wire tail and mane. Same soft, large museum studio lighting as the first image, natural colours, photoreal, no blur, no noise, no compression artefacts.

No text, no labels, no logos, no watermark, no border.
```

Chained keyframe repair (attach the previous sharp keyframe warped to the new angle, or two neighbouring keyframes morphed to the middle angle):

```text
Re-photograph the attached image at high resolution as a flawless studio photograph. It shows a museum specimen: an antique late-18th-century horse automaton built from gilded brass and hand-carved ivory panels, with an exposed brass and copper gear train in its barrel, standing on a seamless warm cream studio sweep.

The attached image is already nearly right but contains small digital warping artefacts: smeared or doubled edges, bent gear teeth, wobbly rivets, ghosted strands in the tail. Repair every artefact so each gear is a clean circle with even teeth, each rivet is round, each edge is straight and crisp.

Keep EVERYTHING else exactly as in the attached image: the camera angle and height, framing and crop, the horse's pose and turn angle, its silhouette, every leg position, the tail, head and ear angle, the size and position of every panel, strap, joint, rivet and gear (keep the same gears in the same places), the carving patterns, the colours, the cream background (#EEE6D5) and the soft contact shadow on the floor. Do not move, add or remove anything.

Raise the fidelity as if shot on a 100-megapixel medium-format camera at f/11: crisp floral relief carving in warm ivory, fine engraving and gentle patina on the gilded brass, sharp rivet heads and gear teeth, clean hard edges on legs and ears, fine individual strands in the brass-wire tail and mane. Same soft, large museum studio lighting, natural colours, photoreal, no blur, no noise.

No text, no labels, no logos, no watermark, no border.
```

#### turn/flow.webp (1536×1280, lossless WebP, code)
Made in code, not by an image model. Dense optical flow from each frame to the next (OpenCV DIS at 768 px, Gaussian-smoothed with sigma 4) is averaged down to 128×128 and packed as 12×10 tiles: R = dx, G = dy in pixels of the 1536 px frame, 128 = no motion. The page warps both neighbouring frames along it toward any in-between angle.

#### owl.jpg (1536×1536, JPEG) and thumb_owl.png (55×108, PNG)
The second specimen. Generated at 2048×2048 with the horse's profile keyframe attached as the style reference. It was then flat-fielded by its own backdrop, placed at the horse's scale (31 cm against 48 cm) on the same paper floor for owl.jpg, and cut out for the tab thumbnail.

```text
Studio museum photograph of an antique late-18th-century clockwork owl automaton, a companion piece to the attached brass-and-ivory horse: a perched owl about 31 cm tall built from gilded brass and hand-carved ivory, layered brass feather plates with fine engraving, an ivory face disc carved with radiating relief, two round glass eyes set in brass rims, a small exposed brass and copper gear train visible through an open panel in its chest, brass talons gripping a short turned brass perch on a round stepped ivory-and-brass plinth. Three-quarter front view, the owl turned slightly to the right, whole object in frame, centred, filling about 70% of the frame height, camera at the owl's mid height with a long lens.

Same seamless warm cream studio sweep as the attached image (#EEE6D5), soft large museum studio light from the upper left, a soft natural contact shadow under the plinth, photoreal, 100-megapixel clarity, natural colours matching the attached horse's brass and ivory exactly.

No text, no labels, no logos, no watermark, no border. Shown as a small specimen thumbnail and as a large still on a cream museum viewer page.
```

#### thumb_equus.png (125×108, PNG) and detail_barrel.jpg (800×800, JPEG)
No separate prompt. Both are cut from the 2048×2048 keyframe 0. thumb_equus.png is its background removed with a local matting model and scaled to fit 184×108. detail_barrel.jpg is a 1:1 crop of the barrel and gear train.

#### automaton_closeup.jpg (1200×1200, JPEG)
The featured-essay image (cropped 4:3 in the card, full in the modal). Any image model.

```text
Macro still-life photograph, square 1:1. An 18th-century clockwork movement half slid out of a hand-carved ivory sleeve, lying diagonally across an aged parchment surface. Left half of the frame: a gilded brass movement with fine-toothed brass gear wheels, blued-steel screws with slotted heads, two domed copper arbor caps and a brass pillar, the teeth sharp and slightly worn. Right half: a warm ivory sleeve covered in deep acanthus scroll relief with a stippled ground, fine age cracks and soft patina. Camera low at about 25 degrees, 100 mm macro lens, shallow depth of field, focus on the central gear train, the parchment falling softly out of focus at the top and bottom. Lighting: one warm key from the upper left, a soft fill, gentle contact shadow under the movement. Palette: brass #b08a3e to #6f5520, ivory #ece0c6, parchment #d9c4a0 with faint foxing spots, copper #9a5a3a. No text, no labels, no logos, no hands. Shown cropped 4:3 inside a small essay card and full size in a modal.
```
