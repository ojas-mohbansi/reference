## 07 · Auralis Observatory
> A dark observatory footer where a huge glossy black ribbed globe rises from the bottom-right under a hard electric-blue rim light, tilts toward your cursor, and frosted glass cards and a cobalt badge light up as you hover them.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for "Auralis", a deep-space radio observatory, shown as a full-screen footer section. It uses three.js r170 imported as an ES module through an import map ("three": "https://unpkg.com/three@0.170.0/build/three.module.js", loaded with a dynamic import so the page still works if it fails), Google Fonts Geist 300/400/500/600, and no image files: every texture is drawn in code.

LOOK
- Background #08090C. One fixed full-viewport WebGL canvas (z-index 0) draws a blue halo and the globe; a fixed DOM stage (z-index 1, pointer-events none except on links, cards and the badge) sits above it. Nothing scrolls.
- Headline, centred, top 6.2%, Geist 400, clamp(52px, 6.9vw, 126px), line-height 1.0, letter-spacing -0.042em, two block lines with background-clip:text gradients: "Your Signal across" (#FFFFFF 8% → #E3E9F2 52% → #AEB9CB) and the dimmed "the Horizon" (#7D8CA8 → #5F6D89 55% → #4A5670, margin-top -0.07em). Give each span 0 0.04em 0.07em padding so descenders are not clipped.
- Left block at left 5.9%, top 49.6%: a 3-column grid (172px 192px auto). Headings 15.5px/600, #F4F6FA, -0.01em, 17px below: "Observatory" (links Calibration, Array Map, Telemetry Log), "Coordinates" (plain text 64.1466° N, 21.9426° W, Reykjavík, tabular numbers), "Auralis" (links Archive, Instrumentation, Contact). Items 15px/1.35, 11px apart, #8B95A7. Each li is a fixed 20px tall block so text and link rows share one baseline.
- 60px below: "We are calibrated to:" (same heading style), then "Deep-Space Radio Telemetry / Acoustic Architecture Standard" (15px/1.6, #8B95A7), then a 356×62 badge button, radius 12: background linear-gradient(rgba(27,35,56,.70), rgba(14,19,33,.70)), backdrop blur(14px) saturate(140%), inset 1px hairline rgba(150,172,222,.17), soft drop shadow. Inside: a 22×24 outline shield with a check (1.5px stroke, #C8D8FF), a 1×30px divider, and two lines: "ISO-CLASS · VERIFIED" (12.5px/600, 0.16em) and "PHASE-LOCKED ACOUSTIC ARRAY" (10.5px/500, 0.13em, #8092B8).
- Three frosted glass cards over the globe, centre-anchored at (85.4%, 70.4%), (80%, 79.4%), (85.9%, 88.4%): 264px wide, padding 14px 18px 14px 16px, radius 14, a 20px line icon (orbit, wave, dome) in #BAD0FF and two lines of 14px text at 82% white: "Sub-millisecond orbital / phase lock", "Deep-array interferometry / & live telemetry", "All-weather acoustic / dome housing". Glass = white gradient .085 → .03 over rgba(8,11,19,.34), backdrop blur(22px) saturate(160%), inset top highlight rgba(255,255,255,.14), a 1px gradient hairline drawn with a mask-composite ring (140deg: bright rgba(225,236,255,.34) at the top-left, faint in the middle, rgba(160,195,255,.16) at the bottom-right) and a deep shadow 0 24px 46px -20px rgba(0,0,0,.9).
- The globe: a giant glossy black-chrome sphere made of 21 fat rounded latitude ribs, centred off-screen at the bottom-right so only its upper-left shoulder shows. Every rib carries a crisp white softbox streak on top, a graphite gradient on its body and razor electric-blue rim lines on the edges that face the backlight; a blue haze hugs the silhouette.

HOW IT RENDERS
- Renderer: antialias on, ACESFilmic tone mapping, sRGB output, clear #08090C, pixel ratio min(devicePixelRatio, 2), preserveDrawingBuffer true.
- Studio environment, built once: a scene of emissive planes (MeshBasicMaterial, colour multiplied above 1 for HDR, toneMapped false) placed at a direction × distance and turned to face the origin. Two canvas textures give them soft edges: a 512×128 rounded rect blurred 5px (strips) and a 256×256 one blurred 34px (soft boxes). Panels (direction, distance, size, colour, intensity): key strip (-0.34,0.86,0.40) 14, 16×1.3, white, 5.5; broad overhead box (-0.12,0.88,0.46) 18, 26×11, #DFE6F2, 1.15; floor bounce (0.10,-0.92,0.38) 18, 26×12, #8EA0C0, 0.10; right strip (0.62,0.62,0.48) 14, 9×0.8, #E8F0FF, 3.4; front fill (0.05,-0.05,1) 14, 16×9, #B9C6DC, 0.30; blue backlight (-0.42,0.55,-0.72) 14, 15×4.5, #2A66FF, 3.6; dim blue wall straight behind (-0.05,0.12,-1) 19, 30×18, #1D55F0, 0.8; thin rim-core strip (-0.25,0.80,-0.55) 14, 18×0.55, #A8CCFF, 11; low rim line (-0.70,0.05,-0.70) 14, 0.45×16, #8FB8FF, 6; blue kicker (0.45,-0.35,-0.82) 14, 16×6, #1A4CFF, 2.2. Inside a radius-40 back-faced sphere with vertex colours v = 0.014 + 0.15·smoothstep(-0.35,0.95,y)·(0.35+0.65·smoothstep(-0.7,0.8,z)) (slightly blue-tinted). Render it with a CubeCamera into a 1024 half-float cube target and convert with PMREMGenerator.fromCubemap so reflections stay sharp.
- Rib geometry, generated in the vertex shader: one indexed grid per ring, 22 rings (21 + 1 for wrap) × 261 × 45 vertices; attribute aRib = (ring k, u 0..1 around the ring, v 0..1 around the tube). With pitch dθ = π/21: θ = (k + phase)·dθ; ph = 2πu + spin; wobble w = 0.6·sin(3ph + id·1.71 + 0.21t) + 0.4·sin(5ph − id·0.93 − 0.17t) where id = k − floor(totalPhase) so each ring keeps its pattern when the phase wraps; θ' = θ + 0.16·dθ·w; n0 = sinθ'·radial + cosθ'·axis, t0 = cosθ'·radial − sinθ'·axis; half-width tb = min(0.5·dθ·(1 + 0.10·sin(2ph + id·2.37 + 0.13t))·edge, 0.92|sinθ'|) with edge fading rings out over 1.4·dθ at both poles; radial half-height rb = 1.3·tb; P = n0·(1 + rb·cos 2πv) + t0·tb·sin 2πv. Normal = normalize(cross(P(v+0.0012) − P, P(u+0.0006) − P)). Triangle winding (a, a+1, b), (b, a+1, b+1) so outer faces are front faces. Inject this with onBeforeCompile into a MeshPhysicalMaterial: colour #B3B9C4, metalness 1, roughness 0.16, clearcoat 1, clearcoatRoughness 0.035, envMap = the PMREM texture.
- Shader extras in the same material: pass cos v as a varying. Crease occlusion: occ = mix(smoothstep(-0.5,0.6,cos v), 1, 0.85·(1 − N·V)^5); multiply indirect diffuse by occ, indirect specular by mix(0.05,1,occ), clearcoat indirect by mix(0.12,1,occ). Electric rim: add to emissive #3A78FF · (1 − N·V)^4.5 · smoothstep(-0.10,0.80, N·normalize(-0.58,0.80,-0.12)) · mix(0.25,1,max(smoothstep(-0.55,0.45,cos v),(1 − N·V)^5)) · rimAmt (view space).
- A dark core sphere (radius 1 − 0.15·dθ, 160×96 segments, colour #010204, roughness 0.45, env intensity 0.25) fills the creases. Ribs and core sit in one group whose local +z axis is turned to (0.48, 0.84, -0.20).
- Framing: silhouette radius r = min(0.665W, 1.065H), centre (W − 0.127r, H + 0.37r); portrait phones under 820px: r = 0.5W, centre (1.04W, 0.36H). Camera at distance 3.3 on the globe's axis, with a lens shift so the globe stays a true circle: Wf = 2·max(gx, W−gx), Hf = 2·max(gy, H−gy), f = r·√(3.3² − R²)/R (R = outer radius 1 + 0.65·dθ), fov = 2·atan(Hf/2 / f), camera.setViewOffset(Wf, Hf, Wf/2 − gx, Hf/2 − gy, W, H).
- Halo: a full-screen triangle drawn first (depth off) in sRGB: base #08090C plus three blue falloffs outside the silhouette (o = distance/r − 1): (0.035,0.11,0.36)·e^(−3.2o)·0.28, (0.07,0.24,0.78)·e^(−10o)·0.34, (0.30,0.55,1.0)·e^(−34o)·0.30, each weighted toward the upper-left limb by smoothstep(-0.25,0.95, dir·(-0.6,0.8)), plus ±0.5/255 dither.

INTERACTION
- Pointer anywhere: the globe tilts toward it (yaw = (x/W − 0.62)·0.24, pitch = (y/H − 0.55)·0.18, Euler YXZ applied before the base axis) through a critically damped spring, ω = 4.2; it settles back when the pointer leaves the window.
- Links: colour ramps from #8B95A7 to white and a 1px gradient underline scales in from the left. Click is prevented.
- Cards: hover level h lifts the card 3px, brightens the glass and hairline, adds a 28px blue glow, a 170px radial sheen at the pointer, and a 3D tilt toward the pointer (perspective 800px, rotateY up to 7°, rotateX up to 6°, scaled by h). Focus gives the same state.
- Badge: a cobalt fill (#1834A0 → #1D4BD2 → #2C64EA at 74% opacity, top sheen) fades in with a 40px rgba(37,99,235,.45) glow, the hairline brightens, a light band sweeps across once (0.95 s, ease-in-out cubic).
- Any hover raises the halo by 10% and the rim by 12%.

MOTION
- All hover states are a number h driven by JS (no CSS transitions): ease-out cubic, 0.26 s up and 0.38 s down, starting from the current value.
- Ribs glide slowly from one pole to the other at 0.10 rib per second while the wobble pattern turns at 0.22 rad/s; the axis sways ±0.02 rad. prefers-reduced-motion cuts glide, spin and tilt to 35%.
- Intro: the globe rises 70px and slides 26px left (ease-out cubic, 1.5 s) while exposure goes 0.78 → 1 (1.2 s) and the halo 0.55 → 1 (1.4 s). Headline opacity 0.72 → 1 and 12px rise (0.95 s, ease-out quint). Columns at 0.30/0.37/0.44 s and the certification block at 0.52 s fade up 14px over 0.62 s; cards at 0.58 + 0.09·i s fade up 18px over 0.66 s.

RECORDING MODE
- With ?capture=1 the body gets "is-capture", a 40px black-and-white arrow cursor is shown and nothing runs on requestAnimationFrame: window.__seek(t) sets every style and renders one frame as a pure function of t, and window.__ready() is true once fonts, the environment and the first frame are done. The tilt spring is re-simulated from 0 in 1/60 s steps on every seek.
- 7.4 s script: cursor fades in at 0.95 s from (1.03W, 0.40H) and glides across the globe to (0.585W, 0.47H) by 2.00 s; then card 1 (2.00–2.48), card 2 (2.98–3.24), card 3 (3.74–4.00), an arcing sweep to "Telemetry Log" (4.50–5.16) and down to the badge (5.62–6.02), with tiny drift during holds. Hovers: cards 2.36–3.02, 3.14–3.80, 3.92–4.58; link 5.04–5.70; badge from 5.92 to the end.

QUALITY BAR
- 60 fps at DPR 2 on a laptop; every rib edge sharp at 2880×1800, no stair-stepping on the silhouette.
- The globe must read as real glossy black metal: white streaks, graphite gradients, thin electric-blue rims, no flat fills, no neon blobs.
- Glass cards are real frosted glass over the ribs with fine hairlines, never plain outlined boxes. No extra labels, pills or badges.
```

### Asset prompts

This page loads no image files. These textures are drawn in code when the page loads:

#### strip light (512×128, canvas)
A white rounded rectangle blurred 5 px on a transparent canvas, mapped onto the long emissive planes that become the hard strip lights.

#### soft box (256×256, canvas)
A white rounded rectangle blurred 34 px, mapped onto the large emissive planes that become the soft boxes.

#### studio environment (1024 cube map)
The strip lights and soft boxes rendered once into a 1024 cube map, which is the only thing the glossy globe reflects. The globe, its ribs and the halo are generated geometry and shader code; the icons are inline SVG.
