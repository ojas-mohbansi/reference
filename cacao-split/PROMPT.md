## 04 · Tessel
> A cobalt-wrapped chocolate bar unwinds its paper in one spiral ribbon, the foil crinkles open, and the bar snaps into twelve squares that fan across the page, one tasting note each; move the cursor near a square and it tilts into the light.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that unwraps a 3D chocolate bar: its printed paper sleeve peels off as one spiral ribbon, the silver foil underneath crinkles open like two doors, and the bar snaps along its grid into twelve squares that fly out and land in two rows across the page, each labelled with a tasting note. It uses three.js 0.170.0 from unpkg as an ES module (importmap for "three" and "three/addons/"), RoomEnvironment from the addons, and Google Fonts (Instrument Serif regular + italic, Geist 400/500). It loads no image files: every texture is drawn on a canvas at load time.

LOOK
- Page background: radial-gradient(120% 95% at 28% 16%, #F7F8FA 0%, #EDF0F3 52%, #E2E6EA 100%). Cool porcelain grey, no beige. Ink #111518. One accent: cobalt #2A3C8C.
- Nav (92px tall, 64px side padding): left a 20x26 outline icon of a 3x4 grid of rounded squares (stroke 1.3) plus "Tessel" in Instrument Serif 30px; right four links in Geist 14px #48505A, 34px apart: "Bars", "Origins", "Journal", "Bag (0)".
- Intro block at left 64px, top 128px: h1 "One bar, twelve notes." in Instrument Serif 400, clamp(54px, 6.5vw, 104px), line-height 0.94, letter-spacing -0.018em; "twelve notes." is italic and cobalt #2A3C8C. Under it (20px gap) a one-line note in Geist 16px #5A626B: "Unwrap it, break it along the grid, and taste each square on its own." A second line sits on top of it, hidden, for the hover note (see INTERACTION).
- Footer (left/right 64px, bottom 40px), Geist 13.5px #616973: left "Ucayali, Peru · 72% cacao · 80 g"; right a text button "Wrap again" (1px underline at 25% ink) and a button "Add to bag €9" (Geist 500 14px, white on #111518, radius 10px, padding 14px 22px, shadow 0 10px 24px rgba(17,21,24,0.16), hover cobalt and 1px lift; the price at 60% opacity).
- Twelve labels (Geist 13px, #39414A) centred 18px under each landed square: Sour cherry, Toasted almond, Wild honey, Black tea, Orange peel, Molasses, Fig jam, Cedar, Espresso, Brown butter, Sea salt, Long finish. Each has a 1px ink underline that grows with hover (scaleX 0 to 1).
- The WebGL canvas is fixed full-screen above the text with pointer-events: none and a transparent clear colour, so the 3D objects and their shadows sit on the page.

HOW IT RENDERS
- Units are CSS pixels: a PerspectiveCamera with fov 24 sits at z = (innerHeight/2)/tan(12deg) looking down at the page plane z = 0, so anything at z = 0 lands exactly on its CSS position. Renderer: antialias, pixel ratio min(devicePixelRatio, 2), sRGB output, NeutralToneMapping, exposure 1.0, VSM shadow maps.
- Lighting: environment from PMREM of a RoomEnvironment with three extra emissive panels added (a 7x4 soft box top-left in front at intensity 8, a 1.6x9 strip front-right at 4, a 9x1.4 low strip at 2.2, and a dim 3.2x3.2 patch straight ahead at 1.25 so flat foil stays silver, not white), environmentIntensity 0.62. A white DirectionalLight 2.3 from (-0.40, 0.52, 1) x 2600 casts the shadows (2048 map, radius 10, 18 blur samples, bias -0.0004, ortho frustum +-0.8 vw by +-0.85 vh). HemisphereLight #F3F6FA / #8D959E at 0.45. A warm PointLight #FFF6EA (decay 2) follows the cursor at height 1.5 x S with intensity light x S^2 x 26. A full-page ShadowMaterial plane (#18222E, opacity 0.30) catches the shadows.
- Square size S = clamp(min(0.084 vw, 0.134 vh), 64, 160) (about 120px at 1440x900). The bar is 3 x 4 squares: W = 3S, H = 4S.
- Chocolate square geometry (unit size, bottom at z = 0, scaled by S): seven rounded-rect rings (inset, height) = (0,0), (0,0.055), (0.009,0.088), (0.026,0.107), (0.112,0.171), (0.128,0.185), (0.145,0.193), corner radius 0.045 + 0.22 x inset, 6 points per corner, stitched into a wall, a rounded chamfer and a flat plateau; plateau and bottom caps get their own vertices so the plateau stays flat. Material: MeshPhysicalMaterial #3F1F14, roughness 0.32, clearcoat 0.45, clearcoat roughness 0.32, with a normal map (scale 0.85) built from a 512px canvas height map: a 9px rounded-square groove inset 15% and an italic Instrument Serif "t" in the middle, blurred 2.4px, turned into normals by central differences (strength 3.2). The chamfer UVs point at a flat corner of that map.
- Foil tray (child of the bar group): a crinkled back sheet (W+4 by H+4), four crinkled side/end walls, and two front flaps, each half the bar wide, hinged on the bar's long edges. Material: MeshStandardMaterial #E9ECF0, metalness 1, roughness 0.24, envMapIntensity 1.9, flatShading, double-sided. Grids are about 6-10px and interior vertices are nudged by up to 35% of a cell (seeded) so the flat facets look crumpled, not tiled. Height = crinkle(x, y) x amplitude, where crinkle = 0.6 x ridge(noise(x/44, y/56)) + 0.34 x ridge(noise on a lattice rotated by 37 degrees, /17 and /21), scaled to [-1, 1], + 0.12 x noise(x/7, y/7); ridge(n) = 1 - |n|; noise is smoothstepped 2D value noise from a sine hash. While closed the flaps also dip 2.4px along the square grid lines (width 7% of a square), so the bar's grid shows through the foil.
- Paper sleeve: a rounded rectangle around the foil (half-width W/2 + 4.5, half-thickness Tp/2 + 3.6, corner radius 5, where Tp = 0.193 S), 0.78 H long, so foil shows at both ends. It is one helical ribbon: perimeter P, pitch = length / 3, strip parameter u from 0 to 4P, centre line rising pitch per turn; each of the 7 rows across the strip is clamped to the sleeve's length, which gives the tapered pull tab at each end. About 4px per segment along u. The front mesh uses the wrapper texture (MeshStandardMaterial, roughness 0.58, UV x = u / P with RepeatWrapping so the print lines up turn after turn); a second mesh on the same geometry with BackSide shows the white inside #F1F2F3.
- Wrapper texture (2048 px wide, height in proportion, laid out in sleeve space with x = perimeter): cobalt gradient #24398A to #1A2C6C, faint white sine-wave engraving (5% alpha), paper grain; on the front panel a 3x4 grid mark, "Single origin · Ucayali, Peru" (Geist 500, tracked), "Tessel" in Instrument Serif at 27% of the panel width, "72% dark chocolate" in italic, "80 g · twelve squares"; on the back "Unwrap along the spiral.", "Break along the grid.", "Taste each square on its own.", "Cacao 72% · cane sugar · cocoa butter"; and a dashed white line (26% alpha) along every strip boundary, the perforated spiral cut.
- Peeling: peel front f(t) = 0.42P + 4P x g(t / 1.6), g(x) = x^1.5 up to 1, then 1 + 1.5(x-1) + 2.2(x-1)^2. For each ribbon vertex with d = f - u > 0, blend (m = smoothstep(0, 0.28P, d)) from its sleeve position to an expanding ellipse around the bar's long axis: angle = pi/2 - 2pi (u - frontCentre)/P, radii a + 0.05d and b + 0.13d, plus 0.05d toward the camera and a drop of 0.10d + 0.00005d^2 along the bar. Recompute vertex normals each frame. The ribbon is hidden after 3.0s.
- Contact shadows: under each square a soft blurred rounded-square sprite (MeshBasicMaterial, depthWrite off), opacity 0.42 that fades as the square lifts.

INTERACTION
- The cursor drives the point light, so glints slide across the satin squares.
- Hover weight per square w = smoothstep(1.15 S, 0.38 S, distance from the cursor to its landing spot), smoothed with rate 11/s. A hovered square tilts its face toward the cursor by 0.36 x w rad (about the axis perpendicular to the cursor direction), lifts 16 x w px, its label darkens and its underline grows.
- The note line under the headline swaps to the most-hovered square's note, crossfading with that weight, for example "Sour cherry. Bright and first, at the tip of the tongue." / "Cedar. A clean, woody note from the drying racks." / "Long finish. Cocoa that stays for a full minute."
- "Wrap again" restarts the unwrap from t = 0. The page rebuilds its scene on resize (debounced 120ms).

MOTION (t in seconds from load)
- Bar pose: starts lifted to z 150 at +0.07 vw, 0.11 vh below centre, tilted (rx 0.50, ry -0.42, rz -0.34, drifting slowly), and settles with an ease-in-out cubic from 1.25s to 2.35s to rest flat at z 2 (rz -0.04).
- Ribbon: peels from the bottom end round and round the bar to the top by 1.6s, then the loose coil keeps expanding and drops out of frame.
- Foil: both flaps swing open to 1.02 pi on a spring (1.15 Hz, damping 0.78) from 1.55s; crinkle amplitude grows from 1.9 to 4.4px and the flaps bow by up to 18px while they turn.
- Snap: the bar bows 3.2px between 2.30s and 2.50s, then cracks: pieces spread by 2.6px with a small 40 rad/s ring-down.
- Fan out: each square launches at 2.56s + 0.04 x rank (rank order 5, 6, 1, 10, 3, 8, 0, 11, 4, 7, 2, 9) on a spring (1.05 Hz, damping 0.74): it slerps to its landing angle (-7 to +7 degrees), arcs up by 1.15-1.75 S, and makes one full turn, flipping over a random horizontal axis (even squares) or spinning flat (odd squares). Landing spots: two rows of six at 50% and 74.2% of the viewport height, step min(0.142 vw, 1.95 S), the top row shifted a quarter step left and the bottom row a quarter step right, small vertical jitter. Bar column c maps to field columns 2c and 2c+1; bar rows 0-1 go to the top row.
- The foil tray slides off the bottom of the page with an ease-in from 2.72s over 0.85s.
- Labels fade in 0.55-0.95s after each launch. The intro plays once on load.

RECORDING MODE
With ?capture=1 add class is-capture to body (shows a dark arrow cursor) and drive everything from window.__seek(t), a pure function of t (springs are analytic, noise is seeded, no rAF state). window.__ready() is true after fonts are loaded, the scene is built and the first frame is rendered. Clip 7.0s: peel 0-1.6s, foil open 1.55-2.3s, snap 2.3-2.5s, fan out 2.56-3.9s; the cursor fades in at 3.8s from the bottom-right, eases to the "Cedar" square (4.45s, hold to 5.05s), then "Orange peel" (5.6s, hold to 6.05s), then "Black tea" (6.6s to the end).

QUALITY BAR
- 60 fps at DPR 2 on a laptop; every edge sharp at 2x.
- Chocolate reads as real satin chocolate with a crisp deboss; foil reads as crumpled metal with bright facets, never as grey card or noise.
- Shadows are soft, cool and consistent with one top-left key light; squares sit on the page with contact shadows.
- No beige, no pills, tags or badges; the only colour besides chocolate and silver is the cobalt wrapper and headline accent.
```

### Asset prompts

#### No image files
The page ships only index.html. The wrapper print, the chocolate deboss normal map and the contact-shadow sprite are all drawn on canvases at load time (see HOW IT RENDERS); the chocolate squares, foil and paper ribbon are generated geometry.
