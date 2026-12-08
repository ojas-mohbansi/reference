## 04 · Vela
> A white studio page where a chrome-and-cobalt mechanical hornet hovers inside the giant word HOVER, passing in front of and behind the letters, and banks, pitches and springs back in real 3D when you drag it.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for VELA®, a maker of hovering precision machines. It uses three.js r170 imported as an ES module through an import map (https://unpkg.com/three@0.170.0/build/three.module.js), Google Fonts (Anton; Archivo at width 125, weight 800; Inter 500/600), and no image files: the studio environment, the wing textures, the eye normals and the type are all generated in code at load.

LOOK
- Pure white page (#ffffff), text #050505, no scroll (overflow hidden, touch-action none, user-select none). One full-screen WebGL canvas sits under the DOM chrome.
- Top bar (padding 24px 32px): a 22px black dot (#060606) on the left. On the right, two 26px-high pills 8px apart (Inter 600 10px, 0.08em, uppercase): solid "EN" (#080808 fill, white text, 12px side padding; a click cycles EN → DE → JP) and outline "Manifest" (white, 1px #111111 border, 14px padding; hover inverts).
- The word "HOVER" in Anton 400, #050505, letter-spacing -0.006em, drawn on a canvas at device pixels. Measure its ink box by scanning the pixels of a 300px test render (not font metrics), scale it so the ink spans 92% of the viewport width (90% in portrait), cap the ink height at 58% of the viewport height, and centre it at 45% of the height. On 1440×900 the letters are about 400px tall, edge to edge, evenly spaced.
- Bottom lockup centred 30px from the bottom: the tagline "Precision aerodynamics, machined to hold still in mid-air" (Inter 500 13px, #3a3a3a, 8px gap), then the wordmark "VELA" in Archivo 800 at 125% width, 40px, 0.02em, with a superscript "®" (Inter 700 11px).
- "Drag to rotate" bottom-right (right 32px, bottom 34px; Inter 600 9px, 0.16em, uppercase, #9a9a9a). In portrait it is centred at 74% height.
- The hero is a mechanical hornet in polished chrome and deep cobalt, centred on the word, about 1.4× the cap height tall, overlapping O, V and E. Its antennae rise above the letters and its body sits in front of them. Its legs and wing tips pass behind the strokes and show again in the white counters. A soft, cool contact shadow falls below it and slightly to the right.
- Materials (MeshPhysicalMaterial, metalness 1 unless noted): chrome #f3f5f9, roughness 0.055; soft chrome #e6eaf1, roughness 0.16 (bolts, beads); cobalt #1a40f0, roughness 0.14, clearcoat 1 (0.03), iridescence 0.25; gunmetal #2a2f3a, roughness 0.32; seams #0c0e13 (metalness 0.6, roughness 0.45); eyes #05070c, metalness 0, roughness 0.07, clearcoat 1, hex-facet normal map.
- Lighting is image-based only: a procedural studio environment (below), NeutralToneMapping at exposure 1, sRGB output.

ASSETS
None loaded. Every texture is generated at load; see the notes under the asset prompts.

HOW IT RENDERS
- Renderer: antialias on, white clear colour, pixel ratio min(devicePixelRatio, 2). The camera is perspective with a 20° vertical FOV, placed at z = 5 / tan(10°) so the plane z = 0 is exactly 10 world units tall; near 2, far 80.
- Environment: a 1024×512 float equirect map, written per pixel and run through PMREMGenerator. It has a crisp horizon at latitude -0.36, with a dark floor below (0.06–0.22) and a grey studio above (0.3–0.46). Above the horizon in front there is a lit band (+1.15), five soft rectangles (strengths 3.2, 2.6, 1.7, 2.2, 1.4) and a hard strip (3.0) far right. A 1.4 rim light sits behind, and blue is multiplied by 1.03. Polished bands then read bright-over-dark with a clean line.
- Type as a depth layer: the word canvas fills a plane at z = 0 that exactly fills the frustum (MeshBasicMaterial, toneMapped false, alphaTest 0.01, depthWrite on). Insect parts at z < 0 are hidden by black ink but visible through the white gaps: real per-pixel depth, not a cut-out.
- The hornet is built from primitives in a group that pivots at the waist (7.35 units from antenna tip to sting):
  - Thorax: a gunmetal ellipsoid core (0.7, 0.8, 0.52), two cobalt dorsal half-shells with a 0.07 rad centre gap, chrome side shells and collar, a chrome spine tube, two rows of six hex bolts.
  - Head: a chrome capsule (0.5, 0.38, 0.36), black faceted eyes (0.22, 0.34, 0.3), hooked mandibles, and elbowed antennae of 12 tapering segments (every third bead cobalt).
  - Abdomen: 7 telescoping lathe bands, alternating chrome and cobalt, each with a rolled rim and a dark seam ring. Seven hex bolts sit on each cobalt band, and a chrome sting finishes it.
  - Six legs: hip ball, a chrome femur with a cobalt sleeve, a hinged knee, a tibia with 3 spines, a 4-bead tarsus and claws. They sit at z -0.2 to -0.8, behind the type plane.
  - Four wings on chrome hinge hubs: forewings 4.0 long × 1.42 chord, hindwings 2.85 × 1.06, each a 120×28 cambered grid.
- Wing material: physical, using colour, metal/rough and normal maps, ior 1.6, iridescence 0.25, envMapIntensity 1.5. It uses premultiplied glass blending (One, OneMinusSrcAlpha). In onBeforeCompile, replace #include <opaque_fragment> with gl_FragColor = vec4(totalDiffuse*a + max(outgoingLight - totalDiffuse, 0.0), a). The clear film then fades with its alpha while its reflections stay full strength. depthWrite off, double-sided, renderOrder 6 for forewings and 5 for hindwings.
- Contact shadow, every frame: render the insect's silhouette (body white, wings at 0.22) from an orthographic camera (±5.2 units) into a 512² target. Blur it with a 9-tap separable Gaussian into a tight pass (1.2 texels × 2) and a soft pass (3.4 texels × 4). Show both as alpha maps on #0a0f1e planes at z = -2.6, scaled by (camD + 2.6) / camD: tight at opacity 0.2, offset (+0.06, -0.32) × scale; soft at 0.16, offset (+0.2, -0.9) × scale.
- Scale = min(1.38 × ink height / 7.35, 0.66 × ink width / 9.4); in portrait, min(2.2 × ink height / 7.35, 0.86 × viewport width / 9.4). Home is x 0, y = word centre - 0.1·scale, z = +0.6·scale.

INTERACTION
- Pointer down anywhere except the top bar grabs (setPointerCapture; the cursor changes from grab to grabbing). The drag delta (dx in screen-height units, dy) sets these spring targets:
  - yaw = clamp(2.5·dx, ±1.25);
  - pitch = clamp(2.35·dy, -0.75..1.05);
  - bank = clamp(-0.32·dx, ±0.3);
  - offset x = 1.1·dx (clamped ±1.2) and y = -0.9·dy (clamped ±0.9), both times scale;
  - wing spread 0.6.
  Release springs everything home.
- Hover without pressing: the insect leans toward the pointer (yaw ≤ 0.2, pitch ≤ 0.16, a slight drift) and spreads its wings, both weighted by a Gaussian of distance (σ 0.34 screen heights). Leaving the window, or lifting a touch, clears this.
- Touch works the same way through pointer events.

MOTION
- Each degree of freedom has its own damped spring: k 150, c 15.2 (ζ ≈ 0.62, a short settle with one small overshoot). The wing-spread spring is k 60, c 11. Integrate at 1/120 s in a rAF accumulator, with frame time clamped to 0.1 s.
- Wings trail the body: a flex spring (k 90, c 9.5) targets -(0.06·yaw velocity + 0.05·pitch velocity), clamped to ±0.22, and bends each wing at its root.
- Idle hover is always on:
  - bob 0.07·sin(2πt/2.6) + 0.012·sin(2πt/1.15 + 0.7);
  - heading drift 0.045 rad (4.4 s period);
  - pitch drift 0.03 (3.3 s);
  - bank drift 0.018 (5.2 s).
- Wing beat: droop varies by ±(0.045 + 0.04·spread) at 1.7 Hz, plus a 0.008 shimmer at 9 Hz; the hindwings lag 0.35 rad. Rest pose: droop 0.36 / 0.4 rad and sweep +0.17 / -0.3 rad, rotation order ZYX.
- Orientation = rotX(pitch) · rotY(yaw) · rotZ(bank).

RECORDING MODE
- ?capture=1 adds body.is-capture: the real cursor is hidden and a 44px SVG hand, which closes while pressed, takes its place. window.__ready() and window.__seek(t) cover t = frame/60 over 7.4 s. Physics steps from 0 at 1/60 and is cached per frame, so every seek is deterministic.
- The scripted pointer eases cubic in-out between keys:
  - 0.34 s: grab the right wing root and whip down-left into a hard 3/4 bank by 0.98 s; hold to 1.45 s, then release.
  - 1.99 s: grab the head and pull down (nose to camera) by 2.6 s; hold to 3.1 s.
  - 3.5 s: grab the left side and flick right by 4.1 s; hold to 4.6 s.
  - 4.95 s: grab the tail and lift it up-left by 5.55 s (the abdomen swings toward the camera and the head dips behind the V); hold to 6.1 s.
  - Release and settle into the hover by about 6.9 s.

QUALITY BAR
- 60 fps at DPR 2; the full frame, shadow pass included, renders in about 5 ms.
- Chrome shows crisp bright-over-dark studio reflections, never flat grey. Cobalt stays deep and glossy, not purple.
- The letters are razor-sharp, evenly tracked and fill the width. The insect visibly passes behind strokes and reappears in the counters.
- Thin parts (antenna beads, leg spines, wing veins) stay sharp at 2×, with no halo or fringe on white.
- No accidental faces in the machinery (such as two blue dots reading as eyes on the thorax), no glow, no extra UI.
```

### Asset prompts

The page loads no image files. These textures are generated in code when the page loads:

#### studio environment (1024×512, float equirect, code)
Per-pixel HDR studio, described in HOW IT RENDERS. It is prefiltered with PMREMGenerator and set as scene.environment, and it is the only light in the scene.

#### wing maps (2048 px along the span, canvas, three per wing type)
- **Outline:** the leading edge is 0.12 + 0.07·sin(πu) of the chord; the trailing edge is 0.08 + 0.5·sin(π·u^0.7)^0.8; the tip rounds off by (1 - u^3.4)^0.45.
- **Longitudinal veins:** they fan from the root at chord levels 0.9 / 0.72 / 0.53 / 0.34 / 0.16 on forewings and 0.8 / 0.55 / 0.3 on hindwings, under a 14px leading-edge spar.
- **Cross veins:** seeded (mulberry32, seeds 404 and 1404), about every 0.12 of the span (0.15 on hindwings), with cells growing toward the trailing edge.
- **Colour map:**
  - membrane rgba(230,235,244) at alpha 0.24 at the root, fading to 0.08 at the tip;
  - veins rgba(176,184,198,0.97);
  - a dark pterostigma cell rgba(58,66,84,0.92) at 60–71% of the forewing span.
- **Metal/rough map:** the membrane is metalness 0 with roughness 10/255; the veins are metalness 1 with roughness 52/255.
- **Normal map:** flood-fill every pane between veins and give each a random tilt of ±0.09 plus a pillow bulge of up to 0.09 toward its edges, so the panes catch the light one by one.

#### compound-eye normal map (512×512, canvas)
A hex grid 40 cells across. Each cell is a dome whose slope steepens at the rim (k = 0.55 + 1.6·r^6). It is used at repeat 3×2 and normal scale 0.9.

#### type (viewport × pixel ratio, canvas)
"HOVER" in Anton, redrawn on resize at device pixels, so it is always pixel-sharp.

#### concept reference (1536×1024, PNG, optional)
Not used by the page. This art-direction still is useful to look at before modelling; any image model suits it.

```text
Photoreal studio product render of a mechanical hornet made of polished mirror chrome and deep cobalt-blue anodised metal, seen exactly top-down (dorsal view), head pointing up, four clear glass wings spread wide to the sides in flight pose, six jointed chrome legs, segmented abdomen with alternating cobalt (#1846FF) and chrome bands, large dark glossy compound eyes, machined panel seams, tiny hex bolts, piston joints. Crisp white softbox reflections and dark studio flag reflections on the chrome, sharp specular streaks. Pure white seamless background (#FFFFFF), soft grey contact shadow below. Jewellery-grade precision, macro lens, everything in focus. No text, no labels, no logos.
```
