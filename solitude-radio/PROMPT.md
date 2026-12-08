## 07 · Nocturne Broadcast
> A broadcast-studio footer where a beige field monitor on a grassy hill warms up into glowing colour bars as the sky turns from afternoon to a starry midnight; click the monitor to switch it on or off, drag across the sky to scrub the time of day.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) in plain WebGL2 with a DOM footer on top. It loads two images from assets/: crt.webp (the monitor cut-out) and hill.webp (the grassy hill cut-out). Fonts: Instrument Serif and Inter (400/500/600) from Google Fonts.

LOOK
A full-viewport footer scene. One WebGL2 canvas (DPR capped at 2) draws sky, clouds, stars, hill, monitor, a code-drawn CRT picture, bloom and light spill. Page background #060D1E.
Footer: absolutely positioned, top clamp(40px, 7.4vh, 76px), left and right 7.6vw, grid 1.6fr 1fr 1fr 1fr, column gap 32px, text-shadow 0 1px 1px rgba(6,14,36,.14), 0 0 22px rgba(6,14,36,.16).
- Brand column: wordmark "nocturne" in Instrument Serif, clamp(30px, 2.65vw, 42px), line-height .9, letter-spacing -0.012em, white. Caption "Everything you need to tune before you sign off" (Inter 450, clamp(13px, 1vw, 15px), line-height 1.5, rgba(255,255,255,.88), max-width 250px, 14px above). Then "© 2026 Nocturne Archive. All rights reserved." (clamp(11px, .8vw, 12px), letter-spacing .01em, rgba(255,255,255,.6), 18px above).
- Three link columns, headings Inter 600 clamp(13px, .98vw, 14.5px), 15px below. Broadcast: Manifesto, Shortwave, Frequencies, FAQ. Station: About, Field Notes, Privacy, Terms. Channels: Bandcamp, Instagram, Radio Log. Links are Inter 450 at the same size, 9px apart, colour rgba(255,255,255, .74 + .26*h). The hover value h is a registered @property --h that transitions over .26s cubic-bezier(.22,1,.36,1) and also drives a 1px white underline, scaleX(h) from the left. No pills, no boxes.
- Below 760px the grid becomes two columns, the brand spans both and Channels is hidden.
Scene layout (CSS px): monitor height crtH = min(0.40*vh, 0.252*vw / (1600/1567)); on narrow screens use 0.34*vh and 0.62*vw. The crest line sits at 0.805*vh. The hill is max(1.04*vw, crtW/0.25) wide, centred, aspect 3840/963, placed so its crest (112/963 of its height from the top) lands on the crest line. The monitor is centred with its top at crest - 0.955*crtH. The hill is drawn OVER the monitor, so the feet sink behind the crest blades.

ASSETS
- crt.webp, 1600x1567 RGBA: front view of the monitor. In image UV: glass opening centre (0.4977, 0.4037), half size (0.3772, 0.2919), superellipse exponent 5.2. Power lamp centre (0.4923, 0.8315), radius 0.0184 of the width. Toggle switch at (0.580, 0.818).
- hill.webp, 3840x963 RGBA: the grass dome with the sky removed and a crisp blade fringe.

HOW IT RENDERS
Time of day tod runs from 0 to 1 through five palette stops (sky top/mid/horizon, sun glow, light key, desaturation, rim, cloud lit/shadow, haze), eased with smoothstep between stops:
0 afternoon #2D62AE/#4F88CC/#A6C8EC, key 1.0;
.32 golden #2E5596/#6C7FB0/#F2B47E, sun #FFB45E, key (1.10,.90,.66);
.56 rose dusk #1D2A4E/#584A70/#DB7E62, sun #FF7A4A, key (.62,.46,.46);
.78 blue hour #0D1630/#1C2647/#3E3F62, key (.27,.29,.42);
1 midnight #040A1A/#0A1632/#18305A, key (.17,.21,.32), desat .46.
night = smoothstep(.45, 1, tod).
1. Emission pass: render the tube into a 352x268 half-float target that covers the glass extended 2.2x (p in [-2.2, 2.2], y down).
2. Bloom chain: a separable 5-tap linear-sampled gaussian (weights .2270, .3162 at 1.385, .0703 at 3.231). A = 352x268 with a 1.4-texel step, B = 176x134 with 2.2, C = 88x67 with 2.4.
3. Main full-screen pass:
- Sky: gradient by h = y / crestY, from top to mid over 0-.62, then to the horizon with pow(smoothstep(.42, 1.02, h), 1.35). A low sun glow sits behind the hill at (0.16W, 1.02*crestY), exp(-7d)*.55 + exp(-2.4d)*.28.
- Clouds: 5-octave value-noise fbm, rotation matrix (1.62, 1.18, -1.18, 1.62), coordinates css/(560, 210), drifting 0.014/s, one domain warp. Band smoothstep(.36, .56, h)*(1 - smoothstep(.86, 1, h)), density smoothstep(.52, .80). Shaded lit/shadow from an offset fbm difference.
- Stars: two seeded grid layers (34px and 13px cells), radius 0.5-1.45 CSS px, twinkle .72 + .28*sin(t*(1.3 + 3.1h) + 40h). They appear one by one as smoothstep(.55, 1, tod) rises and are hidden by clouds.
- Monitor: un-premultiply the texture, then relight: mix(albedo, luma, desat)*key + a thin rim from the alpha gradient (mip 1.5) facing (-.62, -.78). Plastic gets x1.5 at night so it reads under moonlight. Darken the case by 38% over the 16% above the crest (grass occlusion). The recessed bezel (superellipse norm 1.0-1.34) gets albedo*(B*2.4 + C*1.4) of the bloom textures, so each wall takes the colour of the bars beside it. The ruby lamp glows (1, .16, .05) when on. Sample the texture outside any branch: implicit derivatives inside a branch make a grey line at the rect edge.
- Glass: by day, keep the image's own glass. By night, blend toward dark glass (.016, .021, .025) plus a faint sky reflection, weight smoothstep(.12, .62, night)*.92. Add a soft sheen ellipse at (-.52, -.62), radii (.56, .22), and a rim highlight on the upper-left edge.
- Hill: wind sway of up to about 2 px near the crest only (scaled by 1 - alpha at mip 4.5, with travelling gusts). Light lod blur on the foreground, grade mix(c, c*c*1.3, .4)*.97, drifting fbm cloud shadows (-22% by day), horizon haze on the far flanks, shade toward the bottom.
- Tube light on the grass: an ellipse at the monitor's base, radii 0.9*crtW and 0.34*crtW (2.4x tighter above the base), falloff exp(-1.6r^2)*.8 + exp(-6r^2)*.6. Its colour mixes the average of five samples of bloom C with the local column (30%), 25% desaturated, x2.2. Add albedo*tube*fall*(.04 + .95*night).
- Bloom: A*.35 + B*.55 + C*.65, times mix(.8, 1.2, night). Then a highlight shoulder above .82 and +-0.5/255 dither.
Tube picture, drawn per pixel at full resolution:
- 75% SMPTE bars: top 67% has grey, yellow, cyan, green, magenta, red, blue; 8% castellations; bottom 25% has -I (0, .13, .30), white, +Q (.20, 0, .42), black .075 and PLUGE .035/.075/.115.
- Glass mapping: q = p*(1 + (p.y^2, p.x^2)*.055), s = q*.4875 + .5. The picture fades in the gasket (superellipse .935-.965), corner vignette pow(16 s.x s.y (1-s.x)(1-s.y), .22).
- Convergence offset .0018*(.4 + 1.8|x|), a .003 bandwidth smear, a 3.5% hum bar rolling at .27/s, +-2.5% per-frame noise.
- Scanlines: count = raster height in device px / 3.2, gaussian beam width .26-.46 by brightness.
- Aperture-grille RGB stripes locked to device pixels (mod 3): strength .26 at DPR 2, .16 at DPR 1.
- Collapse: the picture is scaled by (sx, sy). Below sy .30 it smears to each column's mean colour and burns toward (1, .86, .74). Brightness boost min(1/sqrt(sy), 9)*min(1/sqrt(sx), 4). Once thinner than the beam (1.1 device px) it becomes an energy-conserving gaussian line. Final dot (1, .93, .86)*(6e^(-r^2/.00006) + .6e^(-r^2/.0012)); afterglow (.72, .82, 1)*e^(-r^2/.012).
- Motes: 56 seeded points drifting up and right (7-22 px/s, 2.4-6.8 px, soft cores, palette tint), dimmed 80% over the monitor.

INTERACTION
Click or tap the monitor (a transparent button over it, so Enter/Space work too) to switch it on or off. Drag horizontally anywhere on the sky to scrub the time of day (dx / 0.6vw), then it holds. ArrowLeft/ArrowRight step it by .05. The pointer adds parallax: sky +-7/4 px, hill and monitor 0.35x, eased with k = 1 - e^(-5dt). Links underline on hover and focus.

MOTION
Power on (seconds since the switch): lamp in .06 s; hot dot 0-.14 s; line opens sideways .04-.16 s (easeOutCubic); raster opens vertically .13-.65 s with cubic-bezier(.16, 1, .3, 1) from sy .006. Whiteness follows thickness (1 - smoothstep(.02, .32, sy)). Brightness .5 to 1 over .22-1.35 s, saturation .12 to 1 over .22-1.45 s, a vertical roll of .11 settling over .2-1.1 s.
Power off: a 25% surge in .03 s; squash to sy .006 by .24 s (ease-in, power 2.6); pinch sx to 0 over .30-.52 s (power 2); dot .42-.92 s; afterglow decays at e^(-4.2t) and is gone by 1.2 s.
Idle loop of 11.4 s: the 7.4 s demo timeline without the cursor, 1.6 s of night, then 2.4 s of dawn back to day.

RECORDING MODE
?capture=1 adds body.is-capture and shows a 30px arrow cursor. window.__ready() is true once fonts, both textures and the first frame are done. window.__seek(t) renders t in [0, 7.4] as a pure function of t.
- Time of day = smootherstep(2.0, 5.2, t).
- 0-.30 s the cursor glides onto the toggle switch; it clicks at .32 (scale .86) and the tube starts at .36.
- It moves to Frequencies (hover 1.22-2.36), then Field Notes (hover 2.78-3.86), and back to the switch by 4.92.
- It clicks at 5.26 and the tube collapses from 5.30.
- It drifts to (70vw, 35.5vh) and rests while the stars twinkle.

QUALITY BAR
- 60 fps at DPR 2 on a laptop.
- The monitor plastic, vents and knobs stay sharp at 2x.
- Bars have scanlines, phosphor stripes, curvature, halation and bloom, never flat colour blocks.
- The crest has crisp blades and no pale halo at dusk or night.
- Screen light visibly tints the bezel and the grass after dark.
- Footer type stays legible in every phase.
- No outlines or neon rims around the monitor, no added badges or pills.
```

### Asset prompts

#### crt.webp (1600×1567, WebP with alpha)
The monitor, shown as a cut-out on the hill. The page draws the picture, lamp glow and night relighting over it in code.

```text
A vintage 1979 portable field broadcast monitor (a small CRT television monitor), photographed straight-on from the front, camera exactly at the height of the screen centre, 85mm lens, f/11, everything tack sharp, studio product photograph, photoreal.
Case: a boxy case with softly rounded corners and edges, slightly taller than wide proportions of about 1.18 : 1 (width : height) so it fits a control strip under the screen. Material: matte textured putty-beige ABS plastic (#D8C9AC base, #E8DCC4 highlights, #B9A887 shaded), fine orange-peel texture visible up close, faint age-yellowing, very slight wear on the front edges. The case depth is visible only as the rounded edge roll-off.
Front face: a deep recessed stepped inner bezel in slightly darker beige (#C8B795) whose inner walls catch the light, holding a strongly curved 4:3 CRT glass screen with rounded corners. The glass is powered off: deep smoky charcoal-green (#14181A to #242B2C), glossy, with one soft broad reflection of a bright sky in its upper-left quarter and a thin highlight along the curved glass edge. The screen opening occupies the upper 64% of the front face and is centred horizontally with about 12% margins left and right.
Below the screen: a horizontal control strip. Left: a neat grid of fine horizontal speaker slots. Right: two knurled rotary knobs (black bakelite with brushed aluminium caps), a small round power lamp of dark unlit ruby glass between them and the speaker, and a small chrome toggle switch. A row of fine vent slots runs along the top of the front face. Four small black rubber feet at the bottom.
Lighting: soft warm daylight key from the upper left, soft cool skylight fill from above, gentle shading that reveals the curvature of the plastic.
Background: plain solid flat colour #8B939C, no floor, no shadow, no gradient, no reflection. The whole monitor is inside the frame with about 6% padding on every side.
No text, no labels, no logos, no brand names, no numbers anywhere.
Shown as a cut-out at about 800 px wide on a 2880 px wide screen, sitting on a grassy hill.
```

Any image model, generated at 2400×2048. The flat background was keyed out by colour distance, then edge colours were un-mixed, the image cropped to the case and resized to 1600×1567.

#### hill.webp (3840×963, WebP with alpha)
The grass dome. The page draws the sky behind it and relights the grass for golden hour, dusk, night and screen light.

```text
Photoreal landscape photograph, ultra wide 16:9. A lush rounded grassy hill fills the lower part of the frame: its crest is a gentle smooth dome that peaks at the centre at 58% from the top of the frame and falls away to about 74% at both side edges; the hill fills everything below the crest.
Grass: dense fresh meadow grass with crisp individual blades, a few thin seed heads, everything in sharp focus (f/11, no depth-of-field blur, no motion blur), fine blade silhouettes along the whole crest line against the sky. At the very top centre of the dome, a slightly flatter patch about 25% of the frame wide where an object will be placed; the grass there is the same lush grass, just a little shorter.
Light: warm afternoon sun from the upper left, bright rim light on the crest blades, natural soft shadows between the blades, soft blue skylight fill.
Palette: #3F5E1C shadows, #5B7A26 mid greens, #8CA43A sunlit, #C9D47C highlights on blade tips.
Camera: low, at the height of the crest, looking straight at it, 50mm lens; no horizon line visible, only the hill against the sky.
Sky: one plain smooth cloudless gradient from #3A6DB5 at the top to #8FB6E4 just above the crest. Nothing else in the sky: no clouds, no sun disc, no birds, no haze, no trees, no buildings, no distant hills.
No text, no labels, no logos.
Shown full-bleed across a 2880 px wide screen; the sky will be replaced in code.
```

Any image model, generated at 3840×2160. Post-processing:
- The sky was removed with a blue-difference key, alpha = 1 - (B - 0.25G) / (B_sky - 0.25G_sky), against a fitted smooth sky gradient. This drops the pale haze at the crest.
- Edge colours were un-mixed from the sky.
- The image was cropped from 110 px above the crest.
- About 2,600 seeded, tapered grass blades (clumps of 2–6, 7–80 px tall, coloured from the grass just below) were painted along the crest so the silhouette stays crisp against any sky.
