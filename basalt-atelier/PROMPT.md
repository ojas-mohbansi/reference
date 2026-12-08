## 01 · Basalt Atelier
> A dark studio-pricing page with a photoreal floating island of basalt, moss and amber quartz; flip the fidelity switch and the price ticks up while every bud on the island opens into a flower, left to right, as warm light crosses it.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that renders a studio-rate pricing section over one full-viewport plain WebGL2 canvas. It loads five files from assets/: island_bloom.jpg, island_bud.jpg, island_half.jpg, island_mask.png and island_band.png, plus Inter (300-600) from Google Fonts.

LOOK
- Page background #000000, no scroll, user-select none. Everything sits in a centred band min(1044px, 72.6vw) wide.
- Title "Studio" / "rate" on two lines, top 11.2%, Inter 400, clamp(68px, 6.4vw, 94px), line-height 0.92, letter-spacing -0.04em, #FAFAFA.
- The island floats in the upper half, right of the title: a wide slab of porous basalt with a jagged hanging keel, velvet moss, lichen, three small mushrooms, a cluster of amber-quartz crystals right of centre, and eight flowers (two cream anemones, three coral roses, two pink ranunculus, one tall pink cosmos). Width min(64vw, height fit), centred at 63.2% of the viewport width; its keel tip (96% of the image height) sits 30px above the pricing dock.
- Pricing dock at top 64.2%, height 226px, grid 316px / 1fr / 262px, gap 40px.
  - Card: gradient rgba(22,22,25,.92) to rgba(14,14,16,.92), 1px rgba(255,255,255,.10) border, radius 12px, padding 22px 24px 20px, shadow 0 24px 60px rgba(0,0,0,.8). Title "Want sculptural GI?" 15px/500. Copy "Activate full spectral caustics, subsurface botanical scattering, and museum-grade atmosphere." 12.75px, line-height 1.55, #9D9DA8, max-width 252px. Foot: "+$540" 14px/500 tabular and a 46x26 switch (track #232428 with a 1px inner hairline, 20px knob #8E9098 with a small drop shadow).
  - Middle: price "$2,940" (becomes "$3,480") in Inter 400, clamp(50px, 4.4vw, 64px), letter-spacing -0.035em, tabular numerals, then "/commission" 13.5px #7E7E89 on the baseline. At the bottom a 1px rgba(255,255,255,.11) rule, then a 6px dot + "Expedited studio" 12.8px #B4B4BE and "18–36 hours" 12.8px/500 #F2F2F7.
  - Right: four rows with 15px circle-check icons (#B6D44A): "Unlimited art direction", "4K archival master", "Custom mineral shaders", "Dedicated lead artist" (13px, #D2D2D9, gap 11px). Below, a #C5E252 button "Commission work" (42px high, radius 8px, 13.4px/600, #0B0B0B text, inner top highlight) and a 42px square arrow button. Hover: #D2EE62, lift 1px, arrow nudges 1.5px up-right. Click shows "Slot reserved · Studio brief dispatched" in #C5E252 for 3.4 s.
- Light on the void, drawn in the shader: a warm back light behind the island (rgb .72,.42,.19), a small warm pool under the keel, a faint brown haze near the title; all three rise when GI is on. Add +/-0.5/255 noise so gradients never band.

ASSETS
- island_bloom.jpg 2304x1296: the island in full bloom on pure black (the rest state).
- island_half.jpg and island_bud.jpg 2304x688: the top 688 rows of two registered edits of the same photo, flowers half open and closed buds; everything else overlays the bloom image exactly.
- island_mask.png 2304x1296 RGB: R = bloom alpha matte, G = crystal mask, B = open-flower petal mask (dilated about 10px).
- island_band.png 2304x688 RGB: R = bud alpha matte, G = half-open petal mask, B = flower label byte (open-flower id * 16 + half-open id, ids 1-8, 0 = none).
Upload all with UNPACK_COLORSPACE_CONVERSION_WEBGL = NONE, no premultiply, mipmaps, sampled with textureLod at lod max(0, log2(1/scale) - 0.55); read labels with texelFetch.

HOW IT RENDERS
Canvas size = viewport x min(devicePixelRatio, 2), alpha false. Pass 1 is a full-screen fragment shader that maps each pixel to island image pixels p.
- Base: start from the bloom image. Inside the 688-row band, each flower i has a region ellipse (centre, radii, feather from 0.76 to 1.0). moss = max over i of weight_i * (1 - swap_i). budAmount = mix(moss, petBud, petalMask). base = mix(bloom, bud, budAmount), alpha = mix(bloomMatte, budMatte, budAmount). petBud stays 1 until every flower is fully open, then fades to 0 over 0.25 s, so the rest frame is the bloom still, pixel for pixel.
- Each flower is drawn twice as a cut-out from the stills, never as a crossfade. For the half-open layer and then the open layer: inverse-transform p around a pivot (scale s, rotation r), keep only pixels whose label matches, multiply the petal mask by a radial reveal 1 - smoothstep(R - 0.2, R, d * (1 + 0.085 sin 5a + 0.05 sin 9a + 0.03 sin 14a)) so the edge opens in petal-shaped lobes, and composite colour plus matte over the base. The half-open pivot sits 0.55 x its radius below its centre, so it rises as it opens; the open layer's pivot is placed so that at scale 0.5 its centre lands on the half-open flower.
- Grade: gi = clamp(front * 1.6 - x * 0.6, 0, 1), a wavefront moving left to right. GI off = 20% desaturated, cool tint (.86,.9,1) x 0.86. GI on = the photo as shot plus an amber inner glow on the crystal mask that breathes (0.13 + 0.03 sin 1.9t). A specular band along s = x - 0.55y crosses the crystal mask every 3.8 s.
- Pass 2, additive points: 64 seeded spores (mulberry32) rising 9-24 image px/s with sideways sway, fading at both ends, brighter near the back light and when GI is on (10% are soft 9-15px bokeh), plus 7 tiny four-ray sparkles on crystal tips that flash when the band passes.

INTERACTION
- Click the switch or anywhere on the card (or Space/Enter on the focused switch): GI toggles. On: the price rolls up, flowers open left to right 0.12 s apart, the light front crosses in 1.3 s. Off: flowers close right to left 0.07 s apart.
- If the visitor has not clicked, the page flips GI on by itself 1.3 s after the images are ready.
- Pointer: the island shifts up to 9px x / 5px y toward the cursor (damped, rate 5/s), spores twice as much, and the crystal sheen follows the pointer.

MOTION
- Each flower runs an under-damped spring, omega 5.2 rad/s, damping ratio 0.62 (about 8% overshoot, settles in about 1.2 s). From its value x: half-open scale 0.36 to 1 with an ease-out over x 0 to 0.55, twist 0.42 rad unwinding, reveal 0.12 to 1.42; it fades out over x 0.62 to 0.96. Open scale = 0.5 + 0.5 * max(0, (x - 0.3) / 0.7), so it overshoots past 1 with the spring; twist 0.26 rad the other way; reveal 0.28 to 1.4; opacity rises over x 0.26 to 0.44. The moss and leaves around a flower swap from the bud still to the bloom still over x 0.55 to 1.
- Switch: track #232428 to #C5E252, knob slides 20px, darkens to #0C0C0C and stretches up to 4px mid-travel; press scales the switch to 0.92. Card border warms toward rgba(197,226,82,.26), the rule fills with a chartreuse gradient, the dot lights up.
- Odometer: three digit columns in 1.05em slots with soft top and bottom masks, each rolls one stride ($2,940 to $3,480) with ease-in-out-cubic over 0.56 of the progress, starting right to left at 0, 0.2 and 0.4.
- Float: island bob 4.6 sin(1.21t) + 1.4 sin(2.03t + 1.1) px; the pool under the keel brightens 25% as the island sinks.

RECORDING MODE
With ?capture=1, add class is-capture to body (shows a 46px arrow cursor that crossfades to a pointing hand), expose window.__ready() (fonts loaded and textures uploaded) and window.__seek(t) for t in 0 to 7.4 s; everything is a pure function of t (spring in closed form, seeded particles). Beats: the cursor glides from 250px left and 132px below the switch (ease-out, 0 to 0.84 s), presses at 0.9-1.08 s, GI flips at 0.98 s, the price rolls from 1.02 s, the light front ramps 1.0-2.3 s, flowers start at 1.08 s + rank x 0.12 s, the cursor arcs to the CTA at 2.35-3.3 s and hovers it, and the rest of the clip is the settled bloom with glints, spores and bob. The island leans toward the scripted cursor as it does for a real pointer.

QUALITY BAR
- 60 fps at DPR 2; at 2x the island is about 1:1 with its texture, so moss, petals and crystal facets stay sharp. The page always rests on a sharp still.
- The bloom must read as growth: petals open from the centre out, flowers rise and twist open; no visible crossfade, no ghost outlines, no stray petal fragments.
- No halos around the island; the void stays pure black apart from the soft warm light.
- No extra badges, pills or neon borders; type crisp and aligned.
```

### Asset prompts

#### island_bloom.jpg (2304×1296, JPEG)
The island in full bloom on pure black: the page's rest state and the source of every open-flower cut-out. Generate at 3840×2160 with any image model, then resize to 2304×1296.

```text
Hyper-detailed macro studio photograph of a single floating island diorama levitating in a pure black void: solid #000000 background edge to edge, no floor, no ground, no horizon, no fog, no gradient, no backdrop glow.

Subject: a wide, horizontal floating slab of dark volcanic basalt (#181615 to #2A2522) with a fractured, porous, vesicular surface and crisp sharp edges. Its underside tapers into a jagged inverted keel of broken columnar basalt, with a few fine hanging roots and thin moss strands. On top: dense velvety cushion moss in olive and chartreuse (#5B6B1E to #9DB032) with fine fronds and tiny star-moss tips, small clusters of pale lichen, three small amber-capped mushrooms, and a cluster of amber-quartz crystals: one tall faceted spire rising right of centre (its height above the moss about 45% of the island's total height), with five smaller crystals around it and two small ones on the left; clear to honey amber (#E4BE8A), glassy, crisp facets, internal refraction, bright specular edges.

Flowers in FULL BLOOM growing out of the moss on short stems, about nine blooms spread along the whole top from left to right, each clearly separated from its neighbours by moss: blush-pink ranunculus (#F4CFCB) with layered petals, coral garden roses (#E9A4A0), two cream anemones with dark centres, one pale-pink cosmos on a slightly taller stem. Soft translucent petals with fine veins and backlit edges, plus small glossy green leaves.

Composition: the island is centred, spans about 84% of the frame width; the tip of the tallest crystal is about 8% below the top edge and the keel tip about 8% above the bottom edge; the whole island in frame with black margins on every side. Camera: slightly above the island top looking down about 10 degrees, 100mm lens, everything sharp front to back (f/16), no depth-of-field blur.

Lighting: warm amber key light (3800K) from upper right and slightly behind, carving bright rim highlights along crystal edges, petal edges and moss tips; a soft cool fill from front left so the basalt crevices read; deep shadows; no light spill on the background.

Photoreal, crisp micro-detail, rich natural colour, high dynamic range. No text, no labels, no logos, no frame, no reflection, no floor. It is shown on a black web page about 900 px wide, so the background must stay pure #000000.
```

#### island_half.jpg (2304×688, JPEG)
The same photo with every flower half open, used as the first growth stage. Make it with an image model that can edit an input image (give it island_bloom at full size), check that it overlays the bloom image exactly, then keep the top 688 rows at 2304 px wide.

```text
Edit of the attached floating-island photograph. Keep everything identical: the same camera, framing and scale, the same basalt rock and keel, every moss cushion, lichen, mushroom, leaf, stem and amber-quartz crystal in exactly the same position and size, the same lighting and the same pure black #000000 background.

Change only the flowers: every open flower (the cream anemones, coral roses, pink ranunculus and the tall pink cosmos) is shown half open, just starting to bloom, at exactly the spot where that flower's centre is now on the same stem. Each half-open flower is about 55% of the open flower's diameter, its outer petals loosely cupped and just parting, the inner petals still furled, colours a little deeper. Where the full open petals used to cover the moss, leaves and background, show the moss, leaves and black background continuing naturally. Photoreal, same crisp detail. No text, no labels.
```

#### island_bud.jpg (2304×688, JPEG)
The same photo with every flower a closed bud: the GI-off state. Made and cropped the same way as island_half.jpg.

```text
Edit of the attached floating-island photograph. Keep everything identical: the same camera, framing and scale, the same basalt rock and keel, every moss cushion, lichen, mushroom, leaf, stem and amber-quartz crystal in exactly the same position and size, the same lighting and the same pure black #000000 background.

Change only the flowers: every open flower (the cream anemones, coral roses, pink ranunculus and the tall pink cosmos) becomes a tightly closed flower bud sitting at the top of its own stem, at exactly the spot where that flower's centre is now. Each bud is small and teardrop-shaped, about one quarter of the open flower's diameter, petals furled tight in a deeper tone of the same colour (dusty rose, deep coral, creamy green-white for the anemones), wrapped by green sepals. Where open petals used to cover the moss, leaves and background, show the moss, leaves and black background continuing naturally. Photoreal, same crisp detail. No text, no labels.
```

#### island_mask.png (2304×1296, PNG) and island_band.png (2304×688, PNG)
Made by code from the three images, no image model. Alpha mattes come from a local background-removal model, tightened where the photo is pure black. Petal masks are where each flowering image differs strongly from the bud image (blurred difference above about 55/255, brighter than 10% luminance, holes filled). They are split into eight flowers by a watershed seeded from each flower's centre, then dilated about 10 pixels so the petal fringe travels with its flower. The crystal mask is the amber pixels inside the crystal clusters, closed, hole-filled and blurred. Labels are stored as open-flower id * 16 + half-open id.
