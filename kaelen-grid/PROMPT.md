## 09 · Kaelen Studio
> A dark designer-portfolio hero whose square wireframe grid sinks into a breathing gravity well that trails your cursor on a spring and drags a wake behind it; hovering a project row swaps the featured preview card.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for a dark product-designer portfolio hero whose full-screen background is a square wireframe grid that sinks into a soft gravity well under the cursor: the well trails the pointer on an underdamped spring, breathes with a slow outward ripple and tows the lines behind fast moves. Plain Canvas 2D, no libraries. Google Fonts: Inter (400/500/600/700/900), Cormorant Garamond (500, italic 400) and JetBrains Mono (400/500). Loads four preview images: assets/thumb_north.jpg, assets/thumb_kineta.jpg, assets/thumb_verdant.jpg, assets/thumb_sonic.jpg.

LOOK
- Page background #101113, text #F4F5F7, Inter, antialiased, no scroll, no text selection. A fixed full-viewport canvas (z-index 1) sits behind everything.
- Content shell (z-index 5): max-width 1320px, centred, padding 28px 60px 44px, flex column, pointer-events none on the shell and auto on the bar and both columns, so the grid gets the pointer everywhere else.
- Top bar: space-between, padding-bottom 20px, 1px rgba(255,255,255,0.08) bottom border. Left, baseline-aligned with a 16px gap: "Kaelen" (13.5px, 600, #FFFFFF, letter-spacing -0.01em) and "Product designer & engineer · Tokyo" (12px, rgba(255,255,255,0.44)). Right nav: "Work", "About", "Notes", "Contact", 12px, rgba(255,255,255,0.52), gap 24px, white on hover (0.2s).
- Main: a 2-column grid, 1.02fr / 0.98fr, gap 56px, vertically centred, 12px top padding.
- Left column: headline "I design interfaces." / "Then I build them." (second line in rgba(255,255,255,0.72)), Inter 600, clamp(44px, 4.6vw, 66px), line-height 1.04, letter-spacing -0.04em, white. 38px below it, a project index with a 1px rgba(255,255,255,0.14) top rule. Rows: grid columns 40px / 148px / 1fr / 52px, gap 10px, padding 15px 4px, baseline-aligned, 1px rgba(255,255,255,0.10) bottom border (0.26 on hover):
  01  North House   Spatial architectural walkthrough   2026
  02  Kineta        WebGL fluid distortion editorial    2026
  03  Verdant       Dual-plane botanical spring hero    2025
  04  Sonic Atlas   Interactive vinyl listening archive 2025
  Number and year in JetBrains Mono 12px (rgba(255,255,255,0.44) and 0.42, year right-aligned); name Inter 15px 500 at 0.62; description 13px at 0.44, one line with ellipsis. Active row: number 0.88, name #FFFFFF 600, description 0.62, year 0.72. Row 01 starts active.
- Right column: the preview card, aspect-ratio 16/10, radius 6px, overflow hidden, 1px rgba(255,255,255,0.11) border, #16181D fill, shadow 0 28px 60px rgba(0,0,0,0.50). The image fills it (object-fit cover). A scrim on top: linear top to bottom, rgba(6,10,18,0.14) at 0, 0.04 at 55%, 0.54 at 100%. A label 12% from the top and 7% from the left: a big word in Inter 900, clamp(38px, 4.4vw, 64px), letter-spacing -0.035em, line-height 0.86, white, text-shadow 0 6px 24px rgba(0,0,0,0.36); under it an italic word in Cormorant Garamond italic 400, clamp(28px, 3.2vw, 48px), rgba(255,255,255,0.94), margin-top -8px, indented 44% from the left, text-shadow 0 4px 18px rgba(0,0,0,0.40). A footer 16px in from each side and 13px from the bottom: JetBrains Mono 9.5px, letter-spacing 0.14em, uppercase, rgba(255,255,255,0.78), the tag on the left and "EXPLORE ↗" on the right.
  Card content per row: NORTH / house / "01 · SPATIAL WALKTHROUGH"; KINETA / optics / "02 · FLUID DISTORTION"; VERDANT / meadow / "03 · BOTANICAL PHYSICS"; SONIC / atlas / "04 · RECORD ARCHIVE".
- Grid look: white hairlines at about 0.18 alpha on near-black, brightening to about 0.40 at the bottom of the well, over a faint cool glow. No other colour.

ASSETS
- thumb_north.jpg (1280x720), thumb_kineta.jpg, thumb_verdant.jpg, thumb_sonic.jpg (960x536 each): landscape preview stills for the four rows, in row order (see the asset note below). Preload all four at start.

HOW IT RENDERS
- Canvas 2D with { alpha: false }. Backing store = viewport x DPR, DPR = min(devicePixelRatio, 2), ctx.setTransform(DPR, 0, 0, DPR, 0, 0) so all drawing is in CSS px.
- Constants: SPACING 52 (cell size, px); STEP = SPACING/6 (polyline sample step); LINE_W 1.4; A_FAR 0.175 (line alpha far away); A_NEAR 0.22 (extra alpha at the centre); SIGMA 228 (well radius); SIGMA_D 255 (wake radius); PINCH 0.56; cut-off distance 3.7*SIGMA_D (displacement there is under 0.2px, so no seam); DRAG_T 0.13; DRAG_MAX 72; SPRING_K 62; SPRING_D 9.6 (underdamped, zeta about 0.61).
- Warp of a grid point p, with well position s, wake vector w and time t: d = p - s, r2 = |d|^2; beyond the cut-off return p unchanged. g = exp(-r2/(2*228^2)); gd = exp(-r2/(2*255^2)); breath = 1 + 0.13*sin(0.03*sqrt(r2) - 4.8t) (a ripple travelling outward); p' = p - d*(0.56*g*breath) + w*gd. Because the pinch stays below 1 and the wake is clamped, lines bend toward the centre but never cross or fold.
- Wake: w = well velocity * 0.13, clamped to length 72px.
- Per frame: fill #101113. Draw a radial glow at the well, radius 1.55*SIGMA, rgba(222,232,255) at alpha 0.10 (0), 0.058 (0.28), 0.018 (0.62), 0 (1). Then build every horizontal and vertical line as one path, each line a polyline sampled every STEP px and passed through warp(), and stroke it once: width 1.4, round joins, strokeStyle = a radial gradient centred on the well with radius 3*SIGMA and 11 stops, stop f at alpha 0.175 + 0.22*exp(-(f*3*SIGMA)^2/(2*228^2)), white, so lines brighten smoothly toward the well.
- The grid is centred on the viewport and extended two cells past every edge so pulled-in lines never leave gaps: originX = round(W/2 - ceil(W/2/52 + 2)*52), the same for Y, plus 0.5px at DPR < 2 (0 at DPR 2) so undistorted lines sit on whole device pixels.

INTERACTION
- pointermove anywhere sets the well's target. The well follows with the spring v += ((target - pos)*62 - v*9.6)*dt; pos += v*dt, integrated in fixed 1/240 s steps through an accumulator (frame dt capped at 0.05 s) so the lag feels the same at any refresh rate. Before any pointer input the well rests at (0.34W, 0.78H).
- pointerenter on a project row makes it active and swaps the card image, big word, italic word and tag at once (no fade).
- Hovering the card scales the image to 1.025 over 0.55s cubic-bezier(0.22, 1, 0.36, 1).
- Resize recomputes the canvas size and DPR.

MOTION
- All motion lives in the grid: the pinch follows the spring-lagged well, overshoots a little when the pointer stops and settles; the wake streams lines behind quick moves and relaxes as the well slows; the breathing ripple (amplitude 0.13, 4.8 rad/s, 0.03 rad/px) keeps running, so with a still pointer the well sits and slowly pulses.
- The text and the card never move.

RECORDING MODE
?capture=1 shows a fake cursor (40px SVG arrow, path "M5 3.5L26 16.5L16.5 18.8L12.2 27.5L5 3.5Z", fill #0B0C0E, white 2.6 stroke, drop shadow 0 4px 10px rgba(0,0,0,0.55)). window.__ready() returns true once the four images have loaded; window.__seek(t) stops the live loop, places the cursor, forces row 01 active and draws the frame for time t. The cursor follows a time-aware Catmull-Rom (Hermite) spline through keys [t, x, y] laid out at 1440x900 and scaled by W/1440, H/900: [-1.4, 1530, 850] [-0.7, 1420, 818] [0, 1290, 780] [0.75, 1022, 810] [1.45, 732, 796] [2.1, 445, 765] [2.6, 250, 738] [2.95, 108, 688] [3.3, 78, 560] [3.62, 140, 446] [3.9, 262, 436] [4.15, 340, 433] [4.5, 380, 433] [5.0, 388, 433]. It sweeps right to left along the bottom under the card and the list, rounds the list's left end and comes to rest in the gap between headline and list, never crossing rows 02-04. The well is pre-integrated from t = -1.4 s (starting with the cursor's own velocity) at 4 substeps per 60 fps frame and stored per frame, and __seek interpolates between stored frames, so every frame is a pure function of t. The clip is 4.0 s.

QUALITY BAR
- 60 fps at DPR 2 at 1440x900: one path and one stroke per frame, no per-line gradients or shadows.
- Lines stay crisp hairlines away from the well and never cross, fold or tear; no visible ring where the warp is cut off.
- The well visibly lags, overshoots slightly and settles; the wake drags lines behind fast moves, not ahead of them.
- The type stays readable over the grid; nothing but the grid moves.
- No neon, no coloured lines, no particles.
```

### Asset prompts

#### thumb_north.jpg, thumb_kineta.jpg, thumb_verdant.jpg, thumb_sonic.jpg (1280×720 and 960×536, JPEG)
Preview stills of four other projects in the pack, shown in the card when their row is hovered. They are downscaled copies of each project's own hero picture (North House: the first frame of its walkthrough; Kineta: its studio portrait; Verdant: a green-hill-and-sky scene; Sonic Atlas: its empty room photo), so the simplest route is to export a still from each of those pages. To make fresh ones with any image model:

```text
A landscape 16:9 photograph used as a small project preview card on a dark portfolio page (about 560 px wide on screen). Leave calm space in the upper-left third, where a large white word is overlaid. Natural, photographic, quiet light, no text, no logos, no borders, no people unless the variant asks for one.

Variants:
north: a small black-clad timber cabin with a full-width glass front on a rocky shoreline at blue-hour dusk, warm interior light showing a lounge chair, lamp and wood stove inside, still dark water and low hills behind on the left, wet slate rocks in the foreground.
kineta: a clean studio portrait on a pale grey seamless background, a woman with slicked-back hair in a black high-collar jacket, in three-quarter view looking left, wearing glossy bright orange wraparound visor sunglasses, the image black-and-white except the orange visor.
verdant: a single soft white cumulus cloud in a clear saturated blue sky above smooth rolling green grass hills, low horizon in the lower third, bright midday light.
sonic: a bright minimal living room with a black-framed floor-to-ceiling window on the left, a bare warm off-white plaster wall with a long empty white floating shelf, a cream boucle armchair bottom left, a pale oak sideboard with a turntable and records on the right.
```
