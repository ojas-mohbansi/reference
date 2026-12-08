## 03 · Halden Vale
> A real 3D rangefinder camera whose aperture ring, focus ring and shutter-speed dial you turn with the mouse, while a night-street photo beside it changes live: bokeh, focus, motion blur and exposure, then a shutter press drops the frame onto a film strip.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for a camera maker called Halden, showing one camera, the Halden Vale. Use three.js 0.170.0 from unpkg as an ES module through an import map ("three" -> build/three.module.js, "three/addons/" -> examples/jsm/), with two WebGL renderers: one for the 3D camera, one full-screen-quad shader for the photograph. It loads assets/street_plate.webp and assets/street_rider.webp.

LOOK
- Page: light cool studio grey. Body background #E3E5E8 with a fixed layer of radial-gradient(ellipse 52% 62% at 27% 44%, #F1F2F4, transparent 70%) over linear-gradient(#E8EAEC, #DFE1E5). Ink #121417, muted text #5A6067. No borders, no pills, no badges.
- Fonts (Google Fonts): Instrument Serif (display), Geist 400/500/600 (UI), Geist Mono 400/500 (numbers).
- Header (84px tall, side padding 4.4vw): "Halden" in Instrument Serif 27px on the left; on the right links "Cameras", "Lenses", "Darkroom", "Bag 0" in Geist 13.5px #555B62 (Bag in ink), 34px apart.
- Left: a transparent WebGL canvas, fixed, 56vw x 100vh, holding the camera on its own soft shadow.
- Bottom-left copy block (left 4.4vw, bottom 7.2vh, 360px wide): h1 "Halden Vale", Instrument Serif 66px, line-height 0.95, letter-spacing -0.012em; paragraph "A mechanical rangefinder with three dials and no screen. Turn one, and the picture answers." Geist 15px/1.55 #5A6067; then a row: "€ 2,480" in Geist Mono 12.5px muted, and "Reserve one" in Geist 13.5px with a 1px rgba(18,20,23,.35) underline.
- Right: a figure at left 55.6vw, top 16.2vh, width 38.9vw. A 3:2 photo frame (2px radius, shadow 0 34px 60px -34px rgba(20,24,30,.55) plus 0 8px 18px -10px rgba(20,24,30,.35)) containing the photo canvas and a shutter curtain div. Under it, 16px down, a readout row in Geist Mono 13px: "f/16", "1/15 s", "3 m" with 34px gaps and, right-aligned, "12 / 36" in #6B7178. While a dial is being turned, the other two values dim to #8A9097.
- 40px below: a 35mm film strip, 120px tall, running off the right edge of the window, its left 26px masked to transparent. Film base gradient #1B1C1F -> #151618, two rows of rounded-square perforations (6x6px, 1.3px radius, every 11px, colour #E1E3E6) 5px from the top and bottom edges. Frames are 120x80 at a 132px pitch, top 18px, background #232427; under each, its number (9, 10, 11 ...) in Geist Mono 7.5px #E07A3E at 80% opacity. Frames 9, 10 and 11 already hold earlier shots of the same street (f/16 1/500, f/16 1/15, f/1.4 1/15); frame 12 onward is empty.

THE CAMERA (three.js, units = millimetres)
- Renderer: antialias, alpha, ACESFilmic tone mapping, sRGB output, VSM shadows, pixel ratio min(devicePixelRatio, 2). PerspectiveCamera fov 19, looking at (-2, 32, 8) from 27 degrees above, distance 650 (pushed back when the canvas is narrower than 0.98 aspect). The camera group is yawed -0.46 rad so the lens points to the lower left.
- Environment: build a small studio scene and prefilter it with PMREMGenerator: a dark #2B2E33 sphere, a floor plane with a radial gradient (#DFE2E5 centre -> #A9ADB3 -> #6D7177 -> #3A3D42) and two dark bands, and emissive panels: a key softbox top-left-front (intensity 5), a tall strip on the right (2.6), a low front fill (1.4), a top-back panel (2.0), a long back-wall softbox (1.25), a left kicker (1.1). This is what makes the chrome read as metal on a light page.
- Lights: directional key at (-110, 420, 150), intensity 1.6, 2048 VSM shadow map, radius 14; hemisphere light 0.35. A ShadowMaterial floor (opacity 0.13) and a blurred rounded-rectangle contact-shadow texture (opacity 0.42) under the body.
- Materials: satin chrome MeshPhysical #D9DCDF metalness 1 roughness 0.17 with a fine horizontal brushed roughness map; bright chrome roughness 0.16; black pebbled leatherette #191A1B roughness 0.82 with a procedural pebble bump map (5,200 soft blobs on a 512 canvas); window glass with a dark diagonal-highlight gradient map; a frosted bright-line window; lens glass #07090C at opacity 0.3 with iridescence (IOR 1.75, 260-640 nm) for coating colours.
- Body 138 x 77 x 33: rounded-plan extrusions with beveled edges: a 7mm chrome bottom plate, a 49.5mm leatherette band, a 22.5mm chrome top plate, and a thin bright seam between them. Front: viewfinder window, frosted window and rangefinder window in bright bezels, two screws, strap lugs (tori) on both ends, a lens release button and a self-timer lever.
- Top plate: shutter-speed dial (radius 11.2, 72 knurl ridges made by displacing cylinder vertices) with a black face texture carrying 1000 500 250 125 60 30 15 8 4 2 1 B (B in #FF7A45) at 30 degree steps; a black index line in front of it; concentric film-advance lever (flat beveled extrusion, black tip) and shutter button with a cable socket; frame counter window; accessory shoe; knurled rewind knob with a fold-out crank; "Halden" engraved in Instrument Serif on the top plate.
- Lens on axis +Z: bright mount ring; focus ring (60 knurl ridges, distance scale ∞ 10 5 3 2 1.5 1 .8 .7, a focus tab); a fixed depth-of-field ring with 16 and 8 marks and an orange #FF5A1F index line at 12 o'clock; aperture ring engraved 1.4 2 2.8 4 5.6 8 11 16 with dots at half stops; chrome front barrel; a black front ring printed "HALDEN OPTIK 1:1.4 f = 50 mm No 2 041 577"; black interior; a 9-blade iris disc behind the glass; a spherical front element.
- Engravings are canvas textures wrapped on open cylinders; a value at angle theta sits under the index when the ring is rotated by PI - theta. Aperture ring: 15 degrees per stop. Focus ring: 70 degrees per dioptre. Shutter dial: 30 degrees per speed.
- Iris (the extra detail): a 512px canvas redrawn whenever the f-number changes: a metal disc with a 9-sided opening with slightly bulged sides, radius 0.93R x (1.4/N), rotated a little as it closes, with dark blade seams. You can watch it close to a pinhole at f/16 through the glass.

THE PHOTOGRAPH (fragment shader on a 2x2 quad, drawn at the frame's size x DPR)
- The street plate is treated as a corridor to get depth with no depth map: in image pixels (1800x1200), focal length 2500, horizon y 520, vanishing x 1560; inverse depth = max of ground (y-520)/(2500*1.5), side walls |x-1560|/(2500*4), canopy (520-y)/(2500*6), times 2.5. The cyclist sits at 0.34 dioptres (about 3 m).
- Blur radius in output pixels = K x |invDepth - focus| / N, with K = 80 x (width / 560).
- Background: 128-tap golden-angle disc gather with a random per-pixel rotation, sampled with textureLod at lod log2(r x 1800/width x 0.36); a second probe 1.4 mips sharper finds point lights, and taps where its luminance passes smoothstep(0.32, 0.9) get that colour and weight 1 + 60h², which turns street lights into bright discs. When stopped down past f/1.6 the disc becomes a 9-sided polygon (blend up to 0.9).
- Cyclist: the RGBA cut-out placed in its box (x 320, y 390, 670x660 in image pixels), blurred with 56 taps that combine its own focus blur with a horizontal smear of 300 px/s x shutter time (x width/560), premultiplied over the background.
- Exposure: stops = log2(t/N²) - log2((1/500)/1.4²); gain = 2^(1.15 x tanh(stops/4)); soft shoulder above 0.8; a lens vignette that grows wide open (0.22 + 0.26 x 1.4/N); sRGB encode; ±1.75% grain.
- Strip thumbnails and the flying shot are copies of the photo canvas (preserveDrawingBuffer).

INTERACTION
- Hover a dial: grab cursor; the shutter button shows a pointer.
- Drag a ring or the dial: raycast the part, keep the grabbed surface point under the pointer by solving the ring's value from the projected tangent (3 Newton steps per move). Aperture and shutter values pass through a magnetic click-stop curve x - 0.8·sin(2πx)/(2π) and settle on the nearest stop on release (exponential, rate 18). Focus is continuous from ∞ to 0.7 m.
- Click the shutter button or press Space: take a picture (up to 13 shots).

MOTION (seconds after the press)
- Button travels down 1.5 mm in 0.09 s and back from 0.13 to 0.27.
- A black curtain wipes across the frame left to right: covers from 0.01 to 0.09, holds, uncovers to the right from 0.13 to 0.22.
- From 0.20 to 0.56 a copy of the frame flies (cubic ease-out, translate + scale) into the next empty film frame.
- The advance lever swings out 1.5 rad from 0.24 to 0.52, then springs home (damping 0.62, 15 rad/s).
- From 0.58 the strip moves one frame pitch left on a spring (damping 0.6, 17 rad/s); the counter goes 12 / 36 -> 13 / 36.

RECORDING MODE
- ?capture=1 adds body.is-capture (shows a white SVG arrow cursor) and exposes window.__ready() and window.__seek(t), which sets every value as a pure function of t and renders both canvases synchronously.
- Timeline (7.0 s): 0.15-1.45 aperture f/16 -> f/1.4 with click-stops (the street melts into bokeh and brightens); 1.75-2.30 focus 3 m -> ∞, 2.45-2.95 back to 3 m; 3.30-4.40 shutter 1/15 -> 1/500 (the smeared cyclist freezes, exposure settles); press at 4.80; strip advance done by about 5.75; the cursor drifts toward the strip. The cursor rides the grabbed point of each ring (its screen position is projected from the 3D part every frame) and scales to 0.88 while pressed.

QUALITY BAR
- 60 fps at DPR 2; both canvases sharp at 2880x1800.
- The camera must read as chrome, leatherette and glass under studio light, with a soft contact shadow, never as flat grey plastic.
- The photo must react to every click-stop: bokeh discs with a polygon shape when stopped down, a visible focus plane, a horizontal motion smear that steps with the shutter speed, and believable exposure changes without clipping to white.
- Nothing added beyond the camera, the photo, the readout and the strip: no badges, no captions, no pills.
```

### Asset prompts

#### street_plate.webp (1800×1200, WebP)
The empty street photograph: the background of the live photo, blurred per pixel by the depth-of-field shader. Made in two steps with any image model that accepts a reference image.

```text
Step 1 (source photograph, not shipped):
A real 35mm film photograph, landscape 3:2. Blue hour in a narrow old European street, shot from the pavement at eye height with a 50mm lens. In the middle distance, about four metres from the camera, a cyclist in a dark wool coat and a knit cap rides from left to right on a black city bicycle, seen exactly side-on; the rider and bicycle sit left of centre (bicycle spans roughly x 22%–52% of the frame, wheels touching the wet cobblestones at about 78% of frame height, head at about 38%). Behind: the street recedes to a vanishing point right of centre, lined with shop windows glowing warm amber, strings of small warm bulbs zig-zagging across the street overhead, old street lamps, a few far car tail lights — many small, bright point lights at different distances, ideal for bokeh. Wet cobblestones and tram rails reflect the lights. Sky a deep cool blue (#24324D) above the rooftops. Shot at f/16: EVERYTHING in deep focus, crisp, sharp from foreground to background, no bokeh, no blur, no motion blur, the cyclist frozen and sharp. Natural colour grade, fine film grain, believable real photograph, no people facing camera, no legible signs, no text, no logos, no watermark, no border.

Step 2 (this file, made with step 1 attached as a reference image):
The exact same photograph as the attached image, pixel-for-pixel identical framing, perspective, lighting, colours, buildings, lights, reflections and grain, with one change only: the cyclist and the bicycle are completely removed. Where they were, continue the wet cobblestones, the reflections, the shop window and the pavement naturally, as if nobody had been there. Everything else must stay exactly where it is. Deep focus, everything sharp. No text, no border.
```

#### street_rider.webp (670×660, WebP with alpha)
The cyclist cut out of the step 1 photograph above, so it can be blurred and smeared separately. Run background removal on the crop x 320–990, y 390–1050, then fade out semi-transparent pixels (alpha below 0.97) that hardly differ from the clean plate, which clears the cobblestones seen through the wheels.

```text
Use the step 1 photograph from street_plate.webp. No new image prompt: this file is a cut-out of that photograph.
```
