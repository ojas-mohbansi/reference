## 01 · Hesper Glass
> Move the low evening sun with your cursor: window light slides across a plaster wall, and a cut-crystal decanter throws a moving shadow full of caustics and rainbow streaks. Click the decanter to turn it.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that renders a sunlit room in plain WebGL2 from one photograph, assets/room.webp (2880×1800), and one greyscale silhouette mask, assets/decanter-mask.png (512×768). Fonts come from Google Fonts: Cormorant Garamond (300, 400, 500, italic 300) and Geist (400, 500).

LOOK
A quiet room at golden hour, full-bleed. The photograph shows a cool blue-grey limewash plaster wall (top 67% of the image), a dark smoked-oak tabletop seen at a shallow angle (67%–83%), a near-black table apron below, and one hand-cut crystal decanter with a faceted ball stopper standing right of centre. Everything in the photo is in soft shade; all sunlight is drawn by the shader. Lit plaster turns warm amber, shade stays blue-grey, so the palette is #8E9AA6 plaster, #2E2620 oak, #15120F apron, sun light from rgb(1.0, 0.64, 0.30) at the highest sun down to rgb(1.0, 0.50, 0.17) at the lowest.
Type, all in HTML over the canvas:
- Nav, 84px tall, 56px side padding, a three-column grid: left links "Pieces", "Studio"; centre wordmark "HESPER" in Cormorant Garamond 500, 25px, letter-spacing 0.32em, #141A20; right links "Visit", "Bag (0)". Links are Geist 13px, rgba(28,35,43,0.78).
- Headline centred at top 11.2vh: "Cut glass for the last hour of light", with "last hour" in italic. Cormorant Garamond 300, clamp(44px, 4.6vw, 72px), line-height 1, letter-spacing -0.012em, #151B22. Under it, 16px gap, Geist 14.5px rgba(24,31,39,0.72): "Hand-cut crystal, made slowly by two people in a small studio."
- Footer on the dark apron, 56px from the sides, 44px from the bottom. Left: a clock in Cormorant Garamond 400, 30px, #EDE6DA, tabular numbers (for example "18:36"), then Geist 12.5px rgba(217,210,200,0.62) "sun 9° above the sea". Right: "Lead-free crystal, 1.1 L — €340" (Geist 12.5px), "No. 4 Decanter" (Cormorant 26px, #EDE6DA) and a "Reserve" link with a 1px rgba(237,230,218,0.38) underline.
No pills, badges, borders or boxes.

ASSETS
- assets/room.webp: the room photograph (see asset prompt).
- assets/decanter-mask.png: 512×768 single-channel mask. The decanter silhouette fills a 256×512 block placed at (128,128), with empty padding around it so blurred mip levels never touch the texture edge.

HOW IT RENDERS
One full-screen fragment shader, then a second draw for dust motes. Canvas resolution is CSS size × min(devicePixelRatio, 2). The photo is cover-fitted with its focus at u=0.6.
Scene model in image space (u right, v down, image aspect A=1.6): wall/table seam VS=0.671, table front edge VF=0.829, table depth ZD=1, KZ=(VF−VS)/ZD. A pixel above VS is the wall point (u·A, 1−v, 0); a pixel on the tabletop is (u·A, 1−VS, (v−VS)/KZ). The apron gets no sun.
Sun: pointer x maps to azimuth φ from 38° to 68°, pointer y to elevation θ from 16° (top) down to 4° (bottom). L = (cosθ·cosφ, sinθ, cosθ·sinφ) points toward the sun.
Window: an opening in an unseen side wall at x=1.95, spanning z 1.10–3.00 and y 0.62–1.34, with two vertical bars at 1/3 and 2/3 of its width and a transom at 64% of its height, bars 0.05 wide. For a surface point P, step along L to x=1.95 (s=(1.95−P.x)/L.x) and test the hit against the opening and bars with smoothstep edges whose penumbra is 0.006 + 0.016·s, so shadows get softer with distance.
Decanter shadow: treat the silhouette as a vertical card through the decanter's axis (x = 0.62·A, depth DZ = 0.511) turned to face the sun (normal = horizontal part of L). Intersect the ray P + s·L with that card; if s>0, convert the hit to mask coordinates and sample the mask with textureLod at lod log2(max(1, 40·s)) for a soft, distance-dependent edge. Low sun stretches the shadow across the wall and the table.
Light through the glass: inside the shadow the sun is replaced by a transmission pattern computed per wavelength at 7 samples of a soft spectrum, normalised so white sums to white. In decanter-local coordinates (0..1 box): the fluted body gives one broad focus line (gaussian, 2.3× sun, centre shifting with azimuth and with wavelength) plus about 7 softer flute lines whose phase wobbles with height and slides with the sun, plus a faint caustic web (1 − |sin·sin|^0.16); the diamond band gives soft displaced sparks; the neck one bright thread; the ball stopper one focused hot spot. Small wavelength offsets give the lines coloured fringes.
Rainbow streaks: 16 short spectra thrown from the shoulder facets. Each has a hashed anchor, angle and distance; its angle swings with azimuth, elevation and the turn of the decanter, and its length and width grow with distance s (brightness falls as 1/scale). They are added wherever the window lets light through.
Shading: colour = photo × (ambient + sunColour × 1.55 × light). Ambient is rgb(0.66,0.71,0.82) at high sun and rgb(0.56,0.60,0.72) at low sun. A high-pass of the photo (mip 0 minus mip 3.2) is boosted ×3.2 where sun falls, so raking light lifts the plaster texture; this boost fades out at the seam. Glass pixels (mask at screen position, smoothstep 0.3–0.95) instead show the sunlit room seen through the glass (the lighting sampled at a horizontally flipped, 0.55× position around the decanter), warm highlights on bright facets, a rim on the sun side, and rare hashed twinkles. A 6-sample march along the view ray adds a faint warm haze where beams cross the air (×0.035). A soft shoulder above 0.84 keeps highlights from clipping. Add ±0.5/255 dither.
Dust motes: 110 seeded points in the room volume drawn as gl.POINTS with additive blending, sized (2.2 + 2.8·depth)·DPR, gaussian falloff, tinted by the sun colour. A mote is only visible when its own window test passes, so motes glitter inside the beams and vanish in shade. They drift on slow sines and twinkle.

INTERACTION
- Pointer move: sets the sun. The live sun follows the pointer with a spring (stiffness 70, damping 15).
- Motes within 150px of the pointer are pushed away with a slight swirl, (1 − d/150)² × 46px.
- Click on the decanter (cursor becomes a pointer over it): the decanter turns 0.9 rad on the table with a spring (ω 9.5 rad/s, damping ratio 0.42). The turn slides the flute caustics, reshuffles the band sparks and swings every rainbow streak; the glass twinkles brighter while it is moving.
- The clock follows the sun: 17:58 at the highest sun to 19:04 at the lowest, with "sun N° above the sea".

MOTION
All motion comes from the sun position, the click spring and the slow mote drift. No autoplay in the live page; the room rests where the pointer leaves it.

RECORDING MODE
With ?capture=1, add is-capture to body to show a white arrow cursor (22×30, dark 1.5px outline). window.__ready() returns true once both images are uploaded and fonts are loaded. window.__seek(t) renders frame t as a pure function. The cursor moves through keys (t, x, y): (0, 0.50, 0.44), (1.15, 0.84, 0.30), (2.45, 0.24, 0.46), (3.55, 0.40, 0.86), (4.50, 0.61, 0.57), (5.40, 0.615, 0.565), with cubic ease-in-out between keys. The sun uses the average of the path at t and t−0.08 so it trails the cursor. At t=4.6 the cursor clicks the decanter (scale 0.86 for 0.18 s) and the turn follows the closed-form spring step. Hide the cursor whenever is-capture is absent.

QUALITY BAR
- 60 fps at DPR 2 on a laptop.
- Sun patches, window bars and the decanter shadow must agree on one light direction, with soft edges that widen with distance.
- Caustics read as light focused through glass: white cores with thin coloured fringes, never neon stripes.
- Shade stays cool blue-grey and the light warm amber; no cream page background.
- No halos around the glass and no hard box edges in the shadow.
```

### Asset prompts

#### room.webp (2880×1800, WebP)
The whole room in even shade. The page draws all sunlight, shadows and caustics on top of it.

```text
Photograph, straight-on eye-level view of a quiet, minimal room interior in soft even shade just after the sun has left the window. Composition, 16:10 landscape: a smooth hand-trowelled limewash plaster wall in muted cool blue-grey (#8E9AA6 to #7D8996, subtle cloudy trowel marks and fine mineral texture) fills the top 64% of the frame edge to edge, no skirting, no pictures, no window, no light switch. A long low table of dark smoked oak (#2E2620, fine straight grain, matte oiled finish) runs the full width of the frame: its top surface is seen at a shallow angle as a band from 64% to 82% of frame height, the back edge of the tabletop touches the wall in a clean straight horizontal line, the front edge is a crisp straight horizontal line at 82%, and below it the table apron falls into deep shadow (#15120F). One object only: a heavy hand-cut lead-free crystal decanter with a faceted ball stopper, sitting on the tabletop at 62% from the left, its base on the tabletop about 74% down, about 34% of the frame tall; clear colourless glass, deep vertical flutes on the lower body, a band of diamond cuts around the shoulder, thick bevelled base; it holds no liquid. Lighting: soft diffuse cool ambient light only, gentle overall, no direct sunlight, no hard shadows, no light patches, no caustics, no rainbow, the decanter has only a soft faint contact shadow directly under it. Calm, premium, gallery-quiet, photoreal, natural colour, slight film grain, sharp focus across the frame, 35mm lens look, no vignette. No text, no labels, no logos, no people, no plants, no other objects. The image fills a full-screen website hero; code adds moving sunlight on top, so the wall and table must stay evenly lit.
```

#### decanter-mask.png (512×768, PNG greyscale)
Not generated by an image model. Crop the decanter from room.webp, cut it out with any local background-removal tool, and remap the alpha to (alpha − 30)/110. Close small holes with a 5px max filter then a 5px min filter, blur it by 1.2px, resize it to 256×512, and paste it at (128,128) on a black 512×768 canvas. In image coordinates the 256×512 block covers u 0.540–0.700 and v 0.260–0.770.
