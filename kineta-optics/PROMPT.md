## 02 · Kineta Optic Lab
> A full-screen black-and-white fashion poster for KINETA whose photo and type behave like one sheet of liquid: sweep the pointer across it and the vermilion goggles and the letters stretch into ribbons, stop and everything springs back to the exact poster.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that shows a full-screen fashion poster for "KINETA" and turns it into a liquid surface: moving the pointer drags the photo and the type like a sheet of liquid, and when the pointer stops they spring back to the exact poster. Use plain WebGL2 (one full-screen fragment shader) plus a 2D canvas to paint the poster, Inter (500, 700, 900) and JetBrains Mono (500) from Google Fonts, and two images from assets/: portrait.jpg and portrait-bgmask.png.

LOOK
- One full-viewport canvas, no DOM text. Page and paper colour #D4D7DC, text colour #0B0C0E, cursor: grab (grabbing while pressed), user-select none. Title tag "KINETA — Liquid Distortion".
- The portrait fills the screen like CSS cover, then 1.06x larger, centred horizontally. Place it so the top of the hair (5.5% down the photo) sits 10% down the viewport: oy = 0.10*H - 0.055*imageHeight*scale, clamped between H - drawnHeight and 0.20*H. If oy > 0, fill the strip above by stretching the photo's first pixel row upward, so the backdrop has no visible join.
- "KINETA" in Inter 900, size round(min(0.118*W, 0.198*H)), colour #090A0C, drawn letter by letter with tracking -0.058 em, top-aligned at y = 0.042*H, right edge at 0.972*W. It is painted into the same image as the photo, so it bends with it.
- Six micro labels in JetBrains Mono 500, size max(10.5, round(0.0076*W)) px. First lines #111215, second lines rgba(17,18,21,0.72), line pitch 1.65x the size:
  top-left, top-aligned at (0.032*W, 0.046*H): "KINETA OPTIC LAB", then "ZÜRICH · 47.3769° N" below;
  bottom-left, bottom-aligned at 0.946*H: "SERIES 04 — VERMILION SHIELD", with "MONO-LENS POLYCARBONATE · 24G" one line above;
  bottom-right, right-aligned at 0.968*W: "LIQUID SURFACE · DRAG ANYWHERE", with "ARCHIVE / EDITION 2026" one line above.
- It reads as a printed poster: black-and-white studio photo, the vermilion goggles as the only colour, a faint static paper grain on the backdrop only. Nothing else on screen.

ASSETS
- assets/portrait.jpg, 1376x768 JPEG: the monochrome studio portrait with vermilion shield goggles on a flat light-grey backdrop (see the asset prompt).
- assets/portrait-bgmask.png, 688x384 8-bit greyscale PNG: a matte of the same photo, white = backdrop paper, black = the model. Used only to keep the grain off the model.

HOW IT RENDERS
1. Poster texture. When both images and the fonts are loaded (document.fonts.load('900 120px "Inter"') and ('500 12px "JetBrains Mono"')), paint a 2D canvas at W*DPR x H*DPR: fill #D4D7DC, draw the photo, KINETA and the labels. Upload it as an RGBA8 texture with mipmaps, LINEAR_MIPMAP_LINEAR, CLAMP_TO_EDGE, anisotropy up to 8. Paint the mask into a CSS-size canvas (white fill, then the mask with the identical layout and top-row stretch) and upload it as a LINEAR texture. Repaint both on resize. DPR = min(devicePixelRatio, 2). WebGL2 context: antialias false, alpha false, preserveDrawingBuffer true. Without WebGL2, draw the still poster on a 2D context.
2. Liquid grid on the CPU (Float32Arrays). One cell is about 6 CSS px: GW = clamp(round(W/6), 64, 320), GH = max(40, round(GW*H/W)), 240x150 at 1440x900. Fields: velocity vx, vy (cells/s) and displacement dx, dy (cells). Fixed step dt = 1/60. Each step:
   a. relax += ((engaged ? 0 : 1) - relax) * (1 - e^(-12*dt)).
   b. Viscosity: v += (average of the 4 neighbours - v) * 0.22 (Jacobi, into a scratch array).
   c. Incompressibility: divergence = -0.5 * (central differences); pressure reset to 0 every step, 12 red-black Gauss-Seidel iterations with Neumann edges; subtract 0.5 * pressure gradient. Walls: zero normal velocity, tangential velocity copied from the inner cell.
   d. Brush, applied after the projection so the gripped patch really travels with the pointer: a capsule from the previous to the current pointer position, Gaussian sigma = 0.052*H converted to cells, cut at 3 sigma. Pointer velocity is clamped to 2.6 viewport widths per second. Each cell: v += (pointerVelocity - v) * w, w = exp(-d^2 / 2 sigma^2) * (1 - e^(-60*dt)). The grip can never move faster than the pointer.
   e. Semi-Lagrangian advection, bilinear, of both fields: sample at x - v*dt; v_new = v(src) * vDamp; d_new = (d(src) + v*dt) * rec, with vDamp = e^(-dt*(1.6 + 7.4*relax)) and rec = e^(-dt*(0.55 + 7.95*relax)). Soft cap on displacement length: cap = 0.34*GW cells, knee = 0.6*cap; above the knee m -> knee + (cap - knee) * tanh((m - knee)/(cap - knee)).
   f. When the peak of |dx| + |dy| + 0.05*|v| falls below 0.002 and relax > 0.98, zero every field and stop simulating until the next stroke.
3. Each drawn frame, upload the displacement as an RG32F texture (NEAREST) in UV units (dx/GW, dy/GH).
4. Fragment shader on a full-screen triangle strip: uv from gl_FragCoord with y flipped. Read the flow map with a 16-tap cubic B-spline (texelFetch, weights ((1-t)^3, 3t^3 - 6t^2 + 4, -3t^3 + 3t^2 + 3t + 1, t^3) / 6) so the warp is C2-smooth and bent letters keep clean edges with no grid kinks. src = clamp(uv - flow, half a pixel, 1 - half a pixel); colour = texture(poster, src, bias -0.4). Paper grain: g = (grain(gl_FragCoord.xy / (256*DPR)) - 0.50196) * 7.0833; colour *= 1 + g * 0.013 * mask(src). The grain is fixed to the screen and only shows where paper currently is.
5. Grain tile, 256x256 R8, REPEAT, built once with a seeded mulberry32 (seed 0x4B1E7A): white noise blurred by a 3x3 [0.25, 0.5, 0.25] kernel, times 2.4, plus 0.42 times a 16x16 smoothstep value-noise lattice; normalised to mean 128 and standard deviation 36.

INTERACTION
- No click needed. Listen to pointermove on window (mouse, pen, touch). The surface is engaged while the pointer has moved within the last 90 ms. Each frame, the segment from the last frame's pointer position to the current one is split evenly across that frame's sim steps and brushed.
- Stop moving, leave the window (pointerleave, document mouseleave) or blur the tab: the grip releases and the poster springs back.
- Resize: rebuild the grid and repaint the poster.

MOTION
- The sim runs in fixed 1/60 s steps from requestAnimationFrame: accumulate real time (frame dt capped at 0.1 s, accumulator capped at 4 steps) and run whole steps. Draw only while the fluid is not idle.
- While dragging the liquid is loose (velocity damping 1.6/s, recovery 0.55/s), so a fast stroke pulls the goggles out into a long orange ribbon and smears letters into curves. On release relax eases to 1 at 12/s, damping rises to 9.0/s and recovery to 8.5/s, so the sheet glides back within about half a second with no overshoot and lands on the exact poster.
- No autoplay: the poster sits still until touched.

RECORDING MODE
With ?capture=1, ignore real pointer input and show a fake cursor: a 42x42 SVG arrow (path M5 3.5 L26 16.5 L16.5 18.8 L12.2 27.5 Z, fill #0B0C0E, white 2.6 stroke, drop-shadow 0 4px 10px rgba(0,0,0,0.34), shifted -4 px). Script in viewport fractions, cubic Beziers, ease = smoothstep:
  0.00-0.20 s rest at (0.505, 0.300) on the lens;
  0.20-1.05 s drag along (0.505,0.300) (0.640,0.312) (0.780,0.318) (0.865,0.235), under KINETA and up;
  1.05-1.35 s released, glide to (0.875, 0.140);
  1.35-2.05 s drag along (0.875,0.140) (0.770,0.095) (0.590,0.080) (0.530,0.320), back through the letters and down;
  2.05-3.25 s released, glide to (0.490, 0.465) and rest.
window.__ready() is true once assets and fonts are in. window.__seek(t) steps the sim forward in 1/60 s steps to round(t*60) (clear and restart from 0 if t goes backwards), brushing between consecutive scripted positions while the script is dragging, then places the fake cursor and draws. Record 4.0 s at 1440x900, 60 fps, one __seek per frame.

QUALITY BAR
- 60 fps at DPR 2 on a laptop: the CPU grid stays at most 320 cells wide and the shader is one pass.
- At rest the screen is exactly the painted poster: no drift and no leftover warp after release.
- Dragged pixels move as one continuous sheet: no tears, holes, folds, stair steps or grid kinks in bent type; highlights never balloon into white blobs.
- KINETA and the labels bend with the photo because they live in the same texture; nothing floats above it.
- The grain stays fixed on screen and never covers the model.
- No glow, no colour grading, no UI chrome beyond the six labels.
```

### Asset prompts

#### portrait.jpg (1376×768, JPEG)
The poster photo; drawn cover-fit at 1.06x behind KINETA and pulled through the liquid warp. Suits any image model.

```text
Black-and-white studio fashion portrait, landscape 16:9. A young woman with sleek, slicked-back short hair tucked behind her ear, in three-quarter profile turned to the left, chin slightly raised, calm distant expression. She stands just right of centre, cropped at the upper chest, and the top of her hair sits about 5% below the top edge. She wears a single-lens wraparound shield visor in saturated vermilion orange (#F83601), glossy moulded frame with a translucent orange lens that shows her eye and one bright white specular highlight; the visor is the only colour in the image, everything else is true greyscale. Black technical jacket with a tall stand-up funnel collar, matte nylon with fine ripstop texture and seams. Plain studio paper sweep in flat cool light grey (about #D4D7DC), evenly lit, no gradient, no vignette, no shadow on the wall, empty on both sides and above the head. Soft large key light from front-left, gentle falloff on the far side of the face, crisp skin and hair detail, high-end editorial print look with fine film grain. No text, no logo, no jewellery.
```

#### portrait-bgmask.png (688×384, PNG)
Matte of the portrait (white = backdrop paper, black = the model); the shader uses it so the paper grain only appears on the backdrop.

Not made with an image model. It was cut out locally with rembg (a background-removal model) from portrait.jpg, inverted so the backdrop is white and the subject black, and saved at half size as an 8-bit greyscale PNG. Run the same on your own portrait to regenerate it.
