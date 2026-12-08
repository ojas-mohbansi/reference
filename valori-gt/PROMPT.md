## 07 · Lacca Onda
> A sports coupe in a pale studio: pick a lacquer or touch the body and the new colour pours over the panels from that point, runs down in drips and sets to a wet gloss; new wheels spin up and swap behind motion blur.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that shows a configurator for an invented sports coupe called "Onda" by the brand "LACCA". It uses plain WebGL2 (one full-screen fragment shader) and loads from assets/: car_cobalt.webp, car_paint_mask.png, wheel_turbine.webp, wheel_aero.webp, thumb_twin.webp, thumb_turbine.webp, thumb_aero.webp. Fonts: Instrument Serif (regular and italic) and Manrope 400/500/600 from Google Fonts.

LOOK
- A calm, cool light-grey studio filling the viewport. Page background #D3D6DD, ink #101318, muted text #5B616B. No beige, no neon, no boxes, no pills.
- The car photo (a pure side elevation of a cobalt-blue coupe, car facing left) sits in the WebGL canvas. On viewports 760 px and wider the image is drawn 16:9 at width min(0.85 * vw, 1.38 * vh), centred at x = 0.458 * vw, with the tyre contact line (source y 1755 of 2160) at 0.80 * vh. Below 760 px it is 1.34 * vw wide, centred, contact line at 0.62 * vh. Outside the photo the studio continues seamlessly: sample the photo at clamp(uv, 0.015, 0.985) from mip level 6.5 and blend it with the sharp photo over the outer 5 percent of the image.
- Top bar 30 px from the top, 48 px from the sides: wordmark "LACCA" (Manrope 600, 13 px, letter-spacing 0.34em) left; right a text nav "Models", "Atelier", "Reserve a drive" (13 px, 500, gap 34 px, muted, last item ink).
- Title block left 48 px, top 104 px: "Onda" in Instrument Serif 400, clamp(84px, 9.4vw, 156px), line-height 0.9, letter-spacing -0.02em. Under it, 22 px gap, a 14.5 px / 1.6 muted paragraph, max-width 300 px: "Pick a lacquer, or touch the body. The colour pours from the point you touch and sets to a mirror gloss."
- Right column, right 48 px, top 28 percent: the active paint name in Instrument Serif italic 36 px, a 12.5 px muted line under it, then five round paint drops (30 px, gap 18 px, stacked vertically). Each drop is a radial gradient (light tint at 38% 30%, the paint, 55 percent darker at the rim) with inset shading, a small soft white specular ellipse and a drop shadow. A 42 px circle with a 1 px ink border marks the active drop.
- Paints (name, colour used for recolouring, price note): Cobalt rgb(0,23,206) "Gloss lacquer · included"; Ember rgb(222,74,24) "Gloss lacquer · + $3,200"; Graphite rgb(46,49,55) "Satin metallic · + $2,400"; Verde rgb(14,104,82) "Deep gloss · + $3,800"; Pearl rgb(228,230,233) "Tri-coat pearl · + $4,600".
- Bottom left (48 px, bottom 42 px): three round 46 px wheel thumbnails (gap 16 px) with a 58 px 1 px ink ring on the active one, then the wheel name (14 px, 600) and a 12.5 px muted note: "Twin Spoke 20″" "Forged, satin graphite · included"; "Turbine 20″" "Diamond-cut blades · + $4,100"; "Aero Disc 20″" "Closed gloss black · + $2,900".
- Bottom right: "As configured" (12.5 px muted) over the price, Manrope 500 26 px tabular figures, base "$ 172,400", rounded to tens, with a 44 × 2 px rule under it in the current paint colour.
- Under 760 px: hide the nav items except "Reserve a drive", the paragraph, paint label and wheel label; the drops become a horizontal row above the bottom bar.

ASSETS
- car_cobalt.webp 3840×2160: the studio photo of the cobalt coupe (prompt below).
- car_paint_mask.png 1920×1080 greyscale: white where the painted body is, made from the photo by code (see below).
- wheel_turbine.webp and wheel_aero.webp 512×512: face-on rims centred, rim lip radius 200 px.
- thumb_*.webp 192×192: square crops of each wheel for the picker.

HOW IT RENDERS
- One full-screen triangle; canvas size = viewport × min(devicePixelRatio, 2); preserveDrawingBuffer true. Work in "q" units: image uv × (16/9, 1), so 1 unit = image height.
- Recolouring: decompose every photo pixel c into a × P0 + s × white by least squares, with P0 = rgb(0,23,206)/255 (the measured body colour): det = 3·P0·P0 − (ΣP0)², a = max((3·P0·c − ΣP0·Σc)/det, 0), s = (P0·P0·Σc − ΣP0·P0·c)/det. The new pixel is c + a × (paint − P0). This keeps every white studio reflection and the shading, and changes only the lacquer. Blend by the mask.
- Liquid pour, up to 3 layers drawn oldest first, each with origin o, elapsed e, radius R, duration T and a seed. For v = q − o: distance dd = length(v.x, 1.05·v.y) − 0.42·max(v.y,0) + 0.22·max(−v.y,0) (paint runs down twice as fast and climbs slowly). Front noise: (fbm(q·(3, 4.2)+seed) − 0.5)·(0.10 + 0.07R) + (fbm(q·14 + seed·1.7 + 0.4e) − 0.5)·0.014. Drips: value noise along x, vnoise(q.x·13 + seed·3.1)^2.4 · 0.20, applied only below the origin. f = dd + (noise − drip)·smoothstep(0, 0.30, R) − R; coverage = 1 − smoothstep(−1.6 px, 1.6 px, f).
- Wet look: take the front normal from dFdx/dFdy of f. A thin highlight ridge 0.005 units behind the front (Gaussian width 0.0036, strength 0.34) on up-facing edges; a soft shadow lip just ahead of it (0.16 + 0.22 on down-facing edges); behind the front a wet film exp(−behind/0.13) that darkens the paint by 8 percent and boosts existing highlights (0.30 × smoothstep(0.28, 0.75, s)), fading out over T + 1.1 s. Near the front the photo is sampled with a small lens offset (0.010 units along the front normal) so reflections bend over the liquid lip. Ridge and lip fade as e/T goes from 0.8 to 1.
- R(e) = Rmax · (1 − (1 − u)^1.75) · (0.25 + 0.75·smoothstep(0, 0.12, u)), u = e/T. Rmax is the largest distance from the origin to the body bounding box (source px 267..3584 × 799..1668) plus 0.14; T = 0.62 + 0.36 · Rmax seconds. A layer is merged into the base colour once e > T + 1.1.
- Wheels: centres (920.5, 1465) and (3030.5, 1461.5) source px, rim radius 233 px. Inside the rim the shader draws the rim rotated by θ, averaging N = clamp(blur·40, 12, 64) taps over the blur angle with a per-pixel jitter. Rim 0 is the photo itself sampled around the centre; rims 1 and 2 come from the wheel textures, mapped so 233 source px = 200 texels. The rim edge blends over 3 px into the photo's own tyre.
- Cursor softbox: a soft slanted vertical reflection, width 0.038 units, slant 0.32, added on the paint with strength 0.11 + 0.45 × highlight, at the x of a spring that follows the pointer (stiffness 60, damping 13); when the pointer leaves the car it rests at x = 1.05 and dims to 55 percent.
- Add ±0.5/255 hash dither. The paint mask was made by code: pixels where blue − max(red, green) > 30, closed with 12 iterations, small holes (< 60,000 px) filled, dilated 5 px, red tail-lamp pixels and tyres removed, Gaussian blur 1.6 px, halved.

INTERACTION
- Click a drop: that paint pours onto the top of the rear haunch (x = 2860 + (index − 2) × 70 source px, 36 px below the first masked pixel).
- Click the car body (mask > 0.5): the next paint in the list pours from exactly that point. The cursor becomes a pointer over the body.
- Click a wheel thumbnail: wheel spin and swap. Pointer movement steers the softbox.
- Drops and thumbnails grow on hover with a springy 0.35 s cubic-bezier(.3,1.6,.5,1).

MOTION
- Wheel spin lasts 1.55 s and turns exactly 7 full revolutions (so it lands on the rest pose): speed curve sin(π·u^0.58)^1.7, integrated and normalised. The motion blur angle is speed × 1/42 s (max 1.6π). The new rim fades in for u 0.28 to 0.44, while the blur is heaviest. Wheels turn counter-clockwise (the car faces left).
- The paint and wheel rings slide between items with an underdamped spring (ω 15, ζ 0.62). The paint name rises 10 px and fades in over 0.45 s. The pressed item squashes to 86 percent for 0.12 s. The price rolls to its new value over 0.7 s ease-out.

RECORDING MODE
- ?capture=1 adds body.is-capture, which shows an SVG arrow cursor. window.__ready() is true once images, fonts and textures are loaded. window.__seek(t) renders the state at t as a pure function: events are fixed, and the softbox spring is re-simulated from 0 in 1/60 s steps.
- Timeline (7.0 s): the cursor goes to Ember and clicks at 0.50; it moves onto the front door and clicks at 2.12 (Graphite pours from source px 1520, 1180); it clicks the Turbine thumbnail at 3.52; it clicks the rear door at 5.08 (Verde from 2640, 1180); then it drifts along the roof to the end. Each click squashes the cursor by 16 percent.

QUALITY BAR
- 60 fps at DPR 2; the shader does the noise only while a layer is live.
- The recoloured paint must keep the photo's white reflections, so it reads as real lacquer, not a tint. The pour edge must look like a liquid with drips and a lit lip, never a straight wipe.
- No halos at the body edges, no blue left on the arches or the mirror. The rotated rims land on the exact rest pose. The studio around the photo has no visible seam.
```

### Asset prompts

#### car_cobalt.webp (3840×2160, WebP)
The whole studio scene. The page recolours its body and rotates its rims.

```text
Photoreal automotive studio photograph of an original invented two-door mid-engine sports coupe (no real brand, no badges, no logos, no number plates), shown in a PERFECT side elevation: camera exactly level at wheel-hub height, long 300mm lens so there is almost no perspective, both wheels appear as perfect circles facing the camera, car pointing to the LEFT. Design: long low flowing body, smooth uninterrupted fenders and doors with large clean continuous panels, a gentle cab-forward glasshouse with dark tinted glass, a thin horizontal light blade at nose and tail, slim mirror, no wing, no stripes, no vents on the door. Paint: deep vivid saturated cobalt blue gloss lacquer #1F3FD6 (very saturated, high chroma, uniform across all body panels including bumpers and mirror), with crisp long white softbox reflections running along the shoulder line and roof. Wheels: 20-inch five-twin-spoke forged rims in satin graphite #3A3D42 with a dark graphite brake caliper, low-profile black tyres. Studio: seamless cool light grey cyclorama, wall #E9ECEF fading to a matte floor #DADDE1, soft overhead light, a soft dark contact shadow under the tyres and body, NO floor reflection, no colour spill on the floor. Composition 16:9: the car is centred horizontally, its length spanning about 64% of the frame width, the tyre contact line at 78% of the frame height, generous empty studio space above. Ultra sharp, premium automotive catalogue photography, no text, no labels, no logos.
```

#### wheel_turbine.webp (512×512, WebP)
An alternative rim, made as an edit of a square crop of the front wheel from the car image. The output was re-centred and scaled so that the rim lip sits at radius 200 px.

```text
Edit of the attached photo: the exact same close-up of a car wheel in the same blue car body, same camera, same lighting, same framing, same tyre, same brake disc and the same graphite brake caliper in the same place. Replace ONLY the rim face with a different forged wheel design: a bright diamond-cut machined silver aluminium turbine wheel with 14 thin curved directional blades sweeping from the hub to the lip, polished silver faces with dark graphite pockets between blades, a small dark centre cap. The rim lip must stay exactly the same diameter and position, perfectly centred on the same hub point, perfectly circular, face-on. Photoreal automotive studio photography, no text, no logos, no badges.
```

#### wheel_aero.webp (512×512, WebP)
The third rim, made the same way from the same crop.

```text
Edit of the attached photo: the exact same close-up of a car wheel in the same blue car body, same camera, same lighting, same framing, same tyre, same brake disc and caliper in the same place. Replace ONLY the rim face with a different wheel design: a gloss black aero disc wheel, a nearly closed smooth concave disc face in deep gloss black with five small teardrop apertures near the lip showing the brake disc behind, a thin polished silver lip ring at the edge, a small satin centre cap. The rim lip must stay exactly the same diameter and position, perfectly centred on the same hub point, perfectly circular, face-on. Photoreal automotive studio photography with soft studio reflections on the gloss black, no text, no logos, no badges.
```

#### thumb_twin.webp, thumb_turbine.webp, thumb_aero.webp (192×192, WebP)
Made by code, with no image model: square crops (radius 300 source px) around each wheel, taken from the car image and the two wheel images.

#### car_paint_mask.png (1920×1080, PNG greyscale)
Made by code from car_cobalt.webp, with no image model. The method is in the build prompt under HOW IT RENDERS.
