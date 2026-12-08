## 10 · North House Retreat
> A full-screen twilight hero of a black cedar cabin with a bold NORTH tucked behind its real roofline; click the window or a tab and the camera flies through the open glass door into the cedar lounge, then on to the oak kitchen, with a radial zoom blur at speed.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for "North House", a black cedar cabin on the Lofoten coast, drawn with plain Canvas 2D from 120 pre-rendered frames of one camera-glide video (assets/frames/f000.webp to f119.webp). The frames are re-timed by measured camera zoom, blended with zoom compensation and given a radial zoom blur, so one click flies the camera from the twilight exterior through the open glass door into the lounge and on to the kitchen as one continuous dolly, forwards or in reverse.

LOOK
- Background #08121E. The 16:9 frame fills the window like CSS cover (centred, never stretched). Fonts from Google Fonts: Inter 900, Cormorant Garamond 400/500 and italic 400, JetBrains Mono 400–600. White text, antialiased, no scroll, no selection.
- Top bar: fixed, top 22px, left and right 30px, three parts. Left: tabs "Outside", "The House", "The Kitchen", gap 7px, each a pill in JetBrains Mono 10px 500, letter-spacing 0.14em, uppercase, padding 8px 15px, background rgba(8,14,24,0.56) with backdrop blur(14px), 1px border rgba(255,255,255,0.24), text rgba(255,255,255,0.88); the active tab is white with text #09111C, weight 600. Centre: "North House", Cormorant Garamond 17px, letter-spacing 0.18em, uppercase, rgba(255,255,255,0.94). Right: "Lofoten, NO" and "Book Stay →", JetBrains Mono 10px 500, 0.14em, uppercase, gap 20px, rgba(255,255,255,0.82).
- Exterior title, positioned in image space so it keeps its relation to the cabin at any viewport (k = screen px per px of a 2560×1440 image space; ix, iy map image to screen):
  - "NORTH": Inter 900, size min(372k, (W − 48)/3.3), letter-spacing −0.045em, line-height 0.78, rgba(255,255,255,0.97), text-shadow 0 12px 44px rgba(5,16,36,0.30), left max(24, ix(244)), top max(64, iy(118)). It sits in the sky with its lower part hidden behind the cabin roof (see the occluder).
  - "house": Cormorant Garamond italic 400, size min(236k, 0.66 × NORTH size), line-height 0.80, text-shadow 0 8px 30px rgba(0,0,0,0.35), left ix(1748) (clamped to stay on screen), top iy(372): on the dark cedar right of the lit glass, in front of the cabin.
  - Specs, three lines: "68.2086° N · LOFOTEN", "CHARRED CEDAR · 142 M²", "CLICK WINDOW TO ENTER". JetBrains Mono 10.5px, line-height 1.7, 0.14em, uppercase, rgba(255,255,255,0.80), soft shadow; left = NORTH left + 0.035 × size, top = max(iy(468), NORTH top + 0.86 × size).
- Room card, bottom-left (left 32px, bottom 30px), width min(345px, 86vw), background rgba(11,13,17,0.72) with backdrop blur(22px), 1px border rgba(255,255,255,0.20), radius 14px, padding 20px 22px, shadow 0 24px 52px rgba(0,0,0,0.45). Title Cormorant Garamond 32px 500, line-height 1.04; description Inter 13px, line-height 1.5, rgba(255,255,255,0.82), 8px below; two buttons 15px below, gap 8px, JetBrains Mono 9.5px 500, 0.1em, uppercase, padding 8px 14px, pill, background rgba(255,255,255,0.14), border rgba(255,255,255,0.24); the first is primary (white, text #0B111C, 600).
  - Lounge: "The lounge" / "Floor-to-ceiling fjord glass, freestanding wood hearth, and warm Norwegian cedar overlooking the sea." / "See the kitchen →" / "← Back outside".
  - Kitchen: "The kitchen" / "Fluted pale oak island, brushed-brass dome pendant, and panoramic twilight views across the fjord." / "← Back to lounge" / "Back outside".
- Layers (z-index): frame canvas 1 (cursor pointer), NORTH and specs 8, occluder canvas 9, "house" 10, room card 20, top bar 25.
- The premium feel comes from the footage itself (cool blue-hour exterior, warm amber cedar interior) and from the camera: one heavy, eased dolly with real motion blur, and type that sits behind the real roofline.

ASSETS (see the asset prompts below)
- frames/f000.webp to f119.webp, 1920×1080 WebP, about 9 MB in total: one continuous steadicam take; frame 0 = twilight exterior, 54 = lounge, 119 = kitchen. Load all 120 with decoding = 'async' and call decode() on load. They are drawn into a 2560×1440 image space; all geometry below is in that space.
- Camera tables, measured offline from the frames (measure them again for your own clip):
  - PAIR_LS, PAIR_TX, PAIR_TY (119 values each): log scale and translation of the similarity transform that maps frame i onto frame i+1. Per pair: AKAZE features, Hamming matches with a ratio test, a RANSAC partial-affine fit (OpenCV estimateAffinePartial2D); keep the scale s and translation t (scaled to the 2560 space), ignore the tiny rotation. In this clip ln s runs 0.005–0.047 and t from (−7, −4) to (−63, −32).
  - TRAVEL = running sum of PAIR_LS (TRAVEL[0] = 0). Room stops at frames 0, 54, 119 = travel 0, 1.2543, 2.0847 (×3.5 zoom to the lounge, ×8.0 overall).
  - FLOW_CX, FLOW_CY (31 values, every 4th frame): the focus of expansion, i.e. each pair's fixed point t/(1 − s), normalised to the frame and smoothed (x 0.48–0.51, y 0.47–0.51).
  - CABIN, the cabin silhouette in frames 0–10 as [frame, roof y at the cabin centre, left wall x, right wall x]: [0, 310.5, 828.5, 2282], [2, 298.9, 815.5, 2310], [4, 286.4, 800.5, 2342], [6, 266.4, 776.5, 2392], [8, 243.4, 748.5, 2450], [10, 223.4, 724.5, 2502].

HOW IT RENDERS
- Canvas 2D (alpha false), device-pixel-ratio capped at 2, redrawn only when something changed. Cover fit: if the window is wider than 16:9 the draw width is W, else the draw height is H; centred; k = draw width / 2560.
- The camera position m is travel (log zoom), not a frame index. framePair(m) binary-searches TRAVEL for frames p, p+1 and the fraction u. With s = e^PAIR_LS[p], M(x) = s·x + t maps frame p onto p+1, and M^u(x) = s^u·x + t·(s^u − 1)/(s − 1). Draw frame p scaled by s^u and offset by t·(s^u − 1)/(s − 1), then frame p+1 scaled by s^(u−1) and offset by t·(s^(u−1) − 1)/(s − 1) at alpha u. The two frames line up at every u, so the blend reads as a dolly, and on-screen zoom speed follows the ease exactly even where the source changes speed or drops a frame.
- Zoom blur: span = 0.05·tanh((|vel|/56)/0.05), vel = travel per second (a 1/56 s shutter, soft-capped at 5%); mix = smoothstep(0.004, 0.022, span). At half resolution, draw the frame pair (over #08121E) into buffer A and copy it into buffer B, then add n − 1 copies of A scaled by 1 + span·k/(n − 1) about the focus point at alpha 1/(k + 1) (a running average), n = clamp(ceil(span·R/1.6), 3, 34), R = distance from the focus to the farthest corner. Mask B with destination-in by a radial gradient from the focus (radius 0.05R to 0.7R; alpha 0, 0.42 at 0.3, 0.9 at 0.65, 1 at 1) so the vanishing point stays sharp, then draw B over the sharp frame at alpha mix.
- Lens falloff while moving: speedN = smoothstep(0.008, 0.045, span); a radial gradient from the focus, 0.18 to 0.62 of the canvas diagonal, from rgba(4,8,14,0) to rgba(4,8,14,0.30·speedN).
- Occluder: a second full-screen canvas above NORTH. While the title is visible and the frame index is ≤ 10, interpolate CABIN and build the silhouette: left wall top → along the roof (slope −0.0019 about the centre) → a chimney notch from 78.95% to 81.46% of the width, rising 75.5·(width/1453.5) px → right wall top → down to the image bottom → back. Clip to it and draw the finished frame canvas into it, so the real cabin pixels cover the bottom of NORTH. Clear it otherwise.

INTERACTION
- Tabs go to rooms 0, 1, 2. A click anywhere on the image goes to the next room, (room + 1) mod 3, so from the kitchen it pulls back outside. Card buttons go to their targets (lounge: kitchen / outside; kitchen: lounge / outside).
- A room change tweens m from where it is to the room's travel over 1000·clamp(0.5 + (frame distance / 54)·0.78, 0.55, 1.7) ms (1.28 s outside to lounge, 1.44 s lounge to kitchen, 1.7 s at most), with velocity from a central difference for the blur. Going back plays the same move in reverse.
- The active tab is the target room. Title opacity a: if the target is Outside, smoothstep(8, 0.4, frame) (full at frame ≤ 0.4, gone by frame 8), otherwise 0; NORTH and the specs translateY(−28px·(1 − a)), "house" −18px·(1 − a). Room card: hidden while the target is Outside; otherwise it shows the target room's copy with opacity smoothstep(6, 0.6, frames still to travel) and translateY(14px·(1 − opacity)), clickable above 0.5.

MOTION
- Camera ease: cubic-bezier(0.45, 0, 0.18, 1), a quick push-off and a long settle, solved by 28 bisection steps so it is deterministic.
- Tabs and card buttons: 0.18 s ease colour transitions. Nothing moves at rest.

RECORDING MODE
?capture=1 shows a fake cursor (40 px SVG arrow, fill #0B0C0E, 2.6 px white stroke, drop shadow) and turns CSS transitions off. window.__ready() is true when all 120 frames and the three fonts are loaded (6 s font fallback). window.__seek(t) renders a pure function of t (velocity from a ±1/240 s difference), 4.3 s:
- 0–0.50 s: exterior, title on; the cursor rises from (0.48W, 0.84H) to the lit door at (0.50W, 0.50H) (smoothstep 0.06–0.48).
- 0.50 s: click; "The House" active; the title fades over 0.50–0.70 s; the camera moves to the lounge over 1.25 s.
- 1.52–1.80 s: the lounge card fades in; 1.75–2.38 s the cursor moves to "See the kitchen →" at (0.11W, 0.91H); the card fades out over 2.38–2.52 s.
- 2.45 s: click; "The Kitchen" active; the camera moves to the kitchen over 1.28 s.
- 3.48–3.78 s: the kitchen card fades in; the cursor drifts to (0.27W, 0.84H) by 3.60 s.
Record at 1440×900.

QUALITY BAR
- 60 fps at DPR 2 during the moves: blur at half resolution with at most 34 copies; 1920×1080 frames (2560 WebP frames drop frames while decoding).
- The move reads as one continuous dolly: no ghosting or double edges in the blend, no speed pulses, the vanishing point fixed near the centre.
- NORTH is cut exactly by the real roofline and chimney with no halo; "house" stays on the dark cedar, never over the glass.
- Blur and falloff are zero at rest; frames are never stretched or letterboxed.
- Avoid a plain crossfade or CSS scale between frames, a fake 3D scene, extra labels or badges.
```

### Asset prompts

#### frames/f000.webp, start frame (1920×1080, WebP)
The first frame of the glide and the exterior hero the title sits on. Generate this still first with any image model at 16:9, then animate it.

```text
Photorealistic architectural photograph, 16:9, blue hour on a rocky coast in northern Norway. A small single-storey rectangular cabin clad in vertical charred black timber boards, flat roof with a thin black fascia, a short black stovepipe chimney near the right end of the roof, raised on low concrete piers on a bare rounded granite outcrop. Camera at standing eye height, straight-on to the front facade, wide lens, verticals perfectly straight. The cabin spans from about 32% to 89% of the frame width with its roofline about 22% from the top, leaving the sky above it empty. In the left part of the facade, one large black-framed glass opening (about 35% to 67% of the frame width, 31% to 65% of its height): a fixed pane, a tall glass door in the middle swung open outward toward the camera, and a second pane. The open door is exactly at the frame centre. Through the glass, a warm 2700 K interior of pale Nordic cedar boards on the walls and ceiling with hidden cove light: on the left a black freestanding wood stove with a tall black flue pipe and a glowing fire; on the right a cream bouclé sofa with cushions, a pale oak coffee table and a floor lamp with a white conical shade; straight ahead, through a doorway in the back wall, the kitchen: a wooden island with three round oak stools under a brass dome pendant, in front of a wide black-framed window looking out over the water. Left of the cabin: calm steel-blue fjord water with low dark islands and soft mountain silhouettes on a horizon at about half height. Right edge: a bare birch and a dark pine. Foreground: lichen-spotted grey granite with moss, tufts of dry grass and a small rain puddle reflecting the warm window light. Overcast deep blue dusk sky with soft cloud texture, lighter near the horizon. Cool blue exterior against a warm amber interior, quiet and still, rich detail. No people, no text, no logos, no watermark.
```

#### frames/f000.webp – f119.webp (120 frames, 1920×1080, WebP)
One image-to-video camera glide from the start frame (16:9, 720p, about 5 s). The clip's frames were upscaled to 1920×1080 with Lanczos plus a mild unsharp mask, saved as 120 WebP frames, then measured for the camera tables in the build prompt.

```text
Image-to-video. Start frame: the cabin photograph above. 16:9, 720p, about 5 seconds, one continuous shot, no cuts.

The camera glides straight forward on a steadicam at constant eye height toward the open glass door, with no pan, tilt, roll or handheld shake; the vanishing point stays at the frame centre the whole time. It crosses the granite rock, passes through the open glass doorway (the door frame and the open door panel slide past the edges of the frame) and enters the warm cedar lounge: floor-to-ceiling fjord glass on the left with the black wood stove, its live fire and a log basket in front of it; the cream bouclé sofa, pale oak coffee table and white cone floor lamp on the right; pale cedar boards on the walls and ceiling with warm cove light and small ceiling downlights. Without stopping, the camera continues straight through the wide cased opening in the back wall into the kitchen and slows to a gentle stop close to the kitchen island: a fluted pale oak island with a dark grey veined stone top and three round oak stools, a brushed-brass dome pendant hanging above it, a wide black-framed panoramic window behind it showing the blue-hour fjord and islands, a corner window on the right, tall pale oak cabinets with dark built-in ovens on the left, warm under-cabinet light, a few potted herbs and a small vase of white tulips on the counter.

Smooth, steady forward speed with a soft start and a slow settle at the end. The fire flickers gently; everything else is still. Lights stay on, the outside stays blue hour, the room geometry and furniture stay consistent and never morph. No people, no text, no logos, no watermark.
```
