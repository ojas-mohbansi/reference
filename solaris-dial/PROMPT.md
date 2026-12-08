## 01 · Solaris Eclipse Compass
> A silver moon-and-star pendant hangs from the top of a black screen and builds itself as a halftone dot grid that fills upward, blooms violet and sharpens into the real photograph; move the cursor and it swings on its chain, click and it plays again.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that reveals a silver moon-and-star pendant as a rising dot matrix, then a violet bloom, then the sharp photograph, drawn with plain WebGL2 (one full-screen fragment shader, no libraries) from one image, assets/solaris-pendant.jpg.

LOOK
- One full-viewport canvas (position fixed, inset 0, cursor pointer) on pure black #000000. Body overflow hidden, user-select none. There is no text, label or UI on screen at all; the document title is "SOLARIS — Dot Matrix Reveal".
- The pendant hangs from above and its chain leaves through the top edge. The ring centre (image x 1004) is the pivot; it sits at the horizontal centre of the screen, anchored 8 CSS px above the top edge. Scale = min(0.70 × viewport height / (2400 − 470), 0.86 × viewport width / 1472) CSS px per image px, so bail-to-ring-bottom fills 70% of the height and the ring never passes 86% of the width.
- Dots: a square grid, one round dot per cell, 4.0 CSS px pitch at hero scale. Cool white dots #EDF1FF that turn lilac #E0D1FF at the bloom peak.
- Bloom: a two-radius halo hugging the metal, a tight pale violet #EBD6FA and a wide violet #B380F5.
- Final state: the photograph itself, high-polish sterling silver with long white bevel highlights, a broad soft-box reflection on the crescent and gunmetal transitions, over a quiet floor: a low violet wash #421AB3 at 40% strength (a gaussian 0.21 of the screen height tall, rising from the bottom edge, and 0.46 of the width wide) plus a faint neutral lift rgb(0.030, 0.030, 0.040) in a 0.42-radius gaussian around (50%, 48%) of the screen, aspect-corrected.

ASSETS
- assets/solaris-pendant.jpg, 2048×2560 JPEG: the Solaris eclipse medallion (open ring, crescent, floating four-point star on a hair-thin bar, bail, two-strand cable chain) face-on on pure black. See the asset prompt below. The code uses four measured image coordinates: ring bottom y 2400, bail top y 470, ring diameter 1472, ring centre x 1004. Re-measure them if you regenerate the image.

HOW IT RENDERS
- WebGL2 context with alpha false, antialias false, preserveDrawingBuffer true, powerPreference "high-performance". One oversized triangle (-1,-1), (3,-1), (-1,3). Canvas backing size = CSS size × DPR, DPR capped at 2. If WebGL2 is missing, hide the canvas and show the JPEG as an <img> (height 93vh, centred, top -8px).
- Two textures are built at load:
  1. Photo (unit 0): draw the JPEG into a 2048×2560 2D canvas. Alpha comes from brightness because it was shot on black: m = max(r,g,b), k = clamp((m − 3)/30, 0, 1), alpha = 255·k²(3 − 2k); pixels with m ≤ 3 become pure black. RGBA8, full mipmap chain, LINEAR_MIPMAP_LINEAR, clamp to edge.
  2. Bloom (unit 1): the photo drawn at quarter size (512×640) into a black canvas padded by 128 px on every side (768×896), blurred with the 2D canvas filter at 5 px and at 20 px. Red = tight blur, green = min(255, wide × 1.6). Linear, no mipmaps.
- Per pixel: take the CSS position (y down), subtract the origin, rotate by the swing angle, divide by the current scale and add the pivot (1004, 0) to get the image point p. devPerImg = scale × DPR.
- Photo colour: 4-tap supersample at ±(0.125, 0.375) and ±(0.375, −0.125) / devPerImg with lod max(0, log2(1/devPerImg) − 1), composited over the floor colour with (1 − alpha).
- Fill height v(y): from the ring bottom (2400) to the bail top (470) v runs 0 → 0.8; up the chain from 470 to the image top it runs 0.8 → 1.0.
- Dots: cell size in image px = 4.0 / heroScale, fixed at layout time, so the dots shrink with the pendant during the pull-back. Sample the photo at each cell centre with lod log2(cell) (the mip level is the cell average). coverage = alpha, lum = Rec.709 luma, present = smoothstep(0.05, 0.28, coverage), lumN = lum / max(coverage, 0.02). A ragged skyline per column: wave = (valueNoise(col × 0.17 + 3) − 0.5) × 0.05 + (hash(col) − 0.5) × 0.012. x = front − (v + wave); lit = smoothstep(0, 0.03, x); crest = exp(−((x − 0.012)/0.022)²).
  Radius as a share of the cell: unlit ghost 0.30·present; lit mix(0.15, 0.45, sqrt(clamp(1.1·lum))) ·present; plus 0.05·crest and 0.06·bloom·lit. Brightness: ghost 0.13; lit 0.16 + 0.92·mix(lum, min(lumN, 1), 0.35) (this lifts thin chain wire toward its real brightness); the whole term × (1 + 0.5·bloom), plus 0.45·crest. Antialiased disc: clamp(r·px − |local|·px + 0.5, 0, 1), px = device px per cell. Unlit metal shows as a faint dim grid, the lit part as bright dots sized by brightness, with a brighter crest along the rising edge.
- Glow: sample the bloom texture at (p/4 + 128)/size. glow = (glowBase + 0.95·bloom)·tight·#EBD6FA·0.60 + (0.5·glowBase + 1.05·bloom)·wide·#B380F5·0.95, masked by smoothstep(0, 0.10, front − v) at the pixel and by (1 − resolved). Dot colour = floor + knee(dots + glow), where knee is linear up to 0.8 and then 0.8 + 0.2·(1 − exp(−(x − 0.8)/0.2)).
- Sharpening, top first: u = 1 − v, q = (resolve − u)/0.30 + (hash(cell) − 0.5)·0.9. q ≤ 0 keeps the dots. 0 < q < 1 is a mosaic: level = floor(4q) gives block sizes of 2 cells, 1, 1/2, 1/4; sample the photo at the block centre with lod log2(block), brighten by (1 + 0.45(1 − q)), cross-fade in from the dots with smoothstep(0, 0.16, q) and add the glow. q ≥ 1 is the photo plus whatever glow remains, so the halo dies off smoothly, not cell by cell. From t = 3.01 s the shader returns the photo only.
- Hashes are integer hashes in the shader (uvec2 LCG 1664525 / 1013904223 with 16-bit xor-shifts), so each cell's randomness is fixed and every frame is repeatable.

INTERACTION
- Pointer move: mouseX = clamp((clientX / width − 0.5)·2, −1, 1). The pendant swings from its pivot like a weight on a chain: target angle 0.02·mouseX rad; rotV += ((target − rot)·38 − rotV·7.5)·dt; rot += rotV·dt. It also slides sideways: swayX eases toward 6·mouseX px at rate min(1, 4·dt). Leaving the page sets mouseX to 0 and it settles back.
- Click: restart the reveal from t = 0.
- Resize: recompute scale and cell size, redraw.
- No scroll or keyboard input.

MOTION (every phase is a pure function of t; the reveal lasts 4.4 s)
- Fill front: fx = clamp(t/1.45); front = 0.17 + 0.97·(1 − (1 − fx)^1.25). The lower fifth of the medallion is already lit on frame 0; the medallion is full by about 0.8 s and the chain by about 1.15 s.
- Bloom: smoothstep(1.0, 1.65, t)·(1 − smoothstep(2.5, 3.0, t)). Base glow: 0.24·(1 − smoothstep(2.1, 2.9, t)).
- Sharpening sweep: resolve = −0.06 + 1.60·easeInOutQuad((t − 1.92)/1.08), running top-down from 1.92 s to 3.00 s.
- Floor: smoothstep(2.75, 3.75, t).
- Scale: before 2.9 s, 0.985 + 0.015·smoothstep(0, 2.9, t) (a slow push-in); after, 1 − 0.065·easeInOutCubic((t − 3.05)/1.35) (a slow pull-back to 93.5%, the pendant still at least 65% of the height).
- Autoplay: a requestAnimationFrame loop advances its own clock by dt (capped at 0.05 s), draws min(clock, 4.4) and restarts every 6.6 s, so the finished photo holds for 2.2 s before the next reveal. The swing keeps responding the whole time.

RECORDING MODE
- window.__ready() returns true once both textures are built. window.__seek(t) stops the loop from drawing, zeroes the swing and sway, and draws t clamped to [0, 4.4]. No URL flag is needed. Record a 1440×900 viewport at DPR 2: 264 frames (4.4 s at 60 fps), calling __seek(frame / 60) before each screenshot.

QUALITY BAR
- 60 fps at DPR 2: one full-screen pass per frame, no per-frame CPU image work.
- Dots are round, antialiased and on an even 4 px grid, with no moiré or shimmer while the pendant swings.
- The fill edge is ragged and bright like a rising liquid, not a straight wipe; the chain wire still reads as dots.
- The violet halo hugs the metal and fades out completely; the mosaic steps down 2 → 1 → 1/2 → 1/4 cell before the photo.
- The last frame is the untouched photograph on black with only a quiet violet floor. No text, borders or colour cast on the metal.
```

### Asset prompts

#### solaris-pendant.jpg (2048×2560, JPEG)
The only image: the medallion face-on on pure black. The page samples it for the dots, blurs it for the violet bloom and shows it as the final frame.

```text
Photoreal luxury jewellery product photograph (high-end studio render, macro lens, razor sharp) of a single pendant necklace, the "Solaris eclipse medallion", shown perfectly face-on (front view, no tilt, no perspective), on a pure solid black background #000000. No text, no labels, no logos, no watermark, no floor, no reflection surface, no drop shadow, no props, no hands.

DESIGN (follow exactly): an open circular outer ring (a slim round band, about 6% of the medallion diameter thick, with a softly rounded bevelled profile). Inside the ring, fused to the ring's inner edge on the left and bottom, a thick solid crescent moon: the crescent is the full inner disc minus a circular bite whose centre is offset up and to the right, so the crescent's two horns point to the upper right and the bulk of the crescent sits on the left and lower-left. The bitten-out area is OPEN (pure black background visible through it). In the middle of that open area floats one small sharp four-point star (a sparkle star with slim concave sides, about 12% of the medallion diameter), joined to the inner edge of the ring by one hair-thin bar. At 12 o'clock on top of the ring sits a polished oval bail loop with a small jump ring. From the bail a fine silver cable chain (small oval links, every individual link clearly visible and readable, interlocking at right angles) rises in two strands that form a narrow V, each strand angled about 18 degrees from vertical, and both strands leave the frame through the TOP edge.

COMPOSITION: portrait. The ring is centred horizontally and spans about 76% of the image width. The centre of the ring sits at about 61% of the image height. The chain fills the space above the bail up to the top edge. Pure black everywhere else, with clear black margin left, right and below the ring.

LIGHTING: studio product lighting on black: one large soft box above-left and a strip light on the right, giving long crisp white specular highlights along the bevels, a bright gleaming crescent face, and real mirror reflections; darker gunmetal tones in the curved bevel transitions so the form reads three-dimensional. Neutral white metal, no colour cast, no glow, no bloom, no lens flare, no sparkles.
MATERIAL: high-polish sterling silver with mirror reflections; the crescent face is slightly domed and catches a broad white soft-box reflection across most of its surface, with a darker gunmetal reflection band near its inner curve; the chain is bright polished silver.
```
