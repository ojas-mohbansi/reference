## 05 · Semia
> Scroll and a clean 3D double helix unzips from the top, colour-coded bases drift in and spring into place, and it ends as two complete helices side by side; hover any rung to read its letter pair.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) that renders a live 3D DNA double helix with three.js (three@0.170.0 from unpkg as an ES module via an import map, plus RoomEnvironment from examples/jsm) and replicates it as the visitor scrolls. No image assets: everything is geometry, materials and light.

LOOK
- Lab-white page. A sticky 100vh stage inside a 360vh scroll track. Stage background: a white radial glow (ellipse 46% x 62% at 63% 48%) over a vertical gradient #F5F6F8 -> #EEF1F4. Ink #0D1320, muted #5A6475, hairlines rgba(13,19,32,.13).
- Fonts (Google Fonts): Newsreader 300 roman + italic for the wordmark and headline, IBM Plex Sans 400/500 for UI copy, IBM Plex Mono 400/500 for small data.
- Nav at top 34px, left/right 64px: a 26px hairline mark (two crossing S-curves with two short rungs) + "Semia" in Newsreader 300 27px. Right: "Enzymes", "Fidelity", "Journal", "Careers" (Plex Sans 13.5px, muted, 38px gap) and "Request a sample" in ink with a 1px ink underline.
- Hero copy at left 64px, top 20.5vh, width 36vw: h1 "Copied / to the last / letter." (three lines, "letter." italic), Newsreader 300, clamp(54px, 6.25vw, 108px), line-height .95, letter-spacing -.028em. Below (36px gap) a 16px/1.56 muted paragraph, max 336px: "Semia engineers polymerases that read one strand and write its partner, with one error in ten billion bases." Then a 14px 500 link "See the fidelity data" with a small diagonal arrow and a 1px underline; the arrow nudges 2px up-right on hover with a slight overshoot.
- Footer strip at bottom 34px, hairline top border, Plex Mono 12px: left "Scroll to replicate", a 168px hairline track whose ink fill scales with progress, and a two-digit percent ("00%"..."100%"); right a legend of four 8px rounded squares with letters A T G C.
- Base colours: A #3457E0 cobalt, T #E2A23A saffron, G #14A088 jade, C #7462CF violet. Parent backbone: glossy ink lacquer. New backbone: polished silver. No pills, no badges, no glow.

HOW IT RENDERS
- Renderer: antialias, alpha, pixel ratio min(devicePixelRatio, 2), NeutralToneMapping exposure 0.92, sRGB output, VSM soft shadows. Environment: PMREM of RoomEnvironment, environmentIntensity 0.6. Fog #EEF1F5 from 22.5 to 31 for depth.
- Camera: perspective fov 28 at (0, 0.9, 25) looking at (0, 0.15, 0). The parent helix axis sits at 63% of the viewport width (computed from the visible width at z=0). In portrait the helix is centred and the camera moves back 1.55x.
- Lights: hemisphere white/#D9DEE6 at 0.55; key directional 2.1 from (-5.5, 7.5, 10) casting a 2048px VSM shadow (radius 14, 20 blur samples) onto an invisible wall plane at z = -3.4 (ShadowMaterial opacity .13, colour #1A2233), so the helix throws a soft shadow on the backdrop; a cool rim light #DCE6FF at 0.9 from (8, 3, -6).
- Helix: 24 base pairs, rise 0.34, radius 1.0, twist 2*PI/10.5 per pair, the second strand offset by 0.78*PI around the axis (major/minor groove). Sequence is seeded random (mulberry32).
- Materials: ink MeshPhysicalMaterial #0F1420 roughness .34 clearcoat 1 (clearcoatRoughness .1); silver #D3D8E0 metalness 1 roughness .22 clearcoat .5; bases white base material roughness .42 clearcoat .55 tinted per instance with the letter colour.
- Geometry: each strand is a custom tube (radius 0.10, 18 radial segments) rebuilt in place every frame from a uniform Catmull-Rom spline through the 24 backbone points (12 samples per span) with parallel-transport frames, writing into preallocated position and normal buffers (no per-frame allocation). Backbone beads are instanced spheres r 0.155; bases are instanced cylinders r 0.085 running from each bead to just short (0.045) of the pair midpoint, so the two halves meet with a hairline seam.
- Four strands: parent A and parent B (ink), and the two new strands (silver). Strand A's new partner sits at angle theta+offset around the left daughter axis; strand B's partner sits at angle theta around the right daughter axis, so both daughters have exactly the parent's shape.

REPLICATION MATH (progress P in 0..1)
- Fork front F = P * (23 + 1.3 * 5). For pair i, L = (F - i) / 5 and u = smoothstep(0, 1, L). The left axis is HX - 1.6u, the right HX + 1.6u. Parent strand A rides the left axis, parent B the right, so the top opens first and the strands form a Y fork that travels down.
- New pieces (a silver bead plus its coloured half-base) arrive per pair with tau = clamp((L - 0.3) / 0.85). Position = target + offset * (1 - s), where s is an underdamped spring step s(t) = 1 - e^(-7t)(cos 9t + 7/9 sin 9t) (about 9% overshoot). The offset is seeded per piece: 2.3-3.6 units outward from its daughter axis, 0.9-2.0 toward the camera, +-0.8 in y. While drifting the half-base tumbles about a seeded axis by 1.6-3.2 rad * (1 - s). Pieces scale in over the first 20% of tau, and the bead gives an 18% scale pulse as it lands.
- Each new silver backbone grows down through the landed pieces: its tube is drawn with a draw range up to the last pair whose tau > 0.62, with a small silver sphere capping the growing end.
- Every helix spins on its own axis at 0.32 rad/s (the phase is added to theta), so the daughters never orbit each other.

INTERACTION
- Scroll: P follows scrollY / max scroll with exponential smoothing (rate 7/s), so the unzip is scrubbed both ways.
- Hover: every frame the page projects each complete base-pair midpoint to screen (parent pairs while u < 0.12; daughter pairs once tau > 0.8) and takes the nearest to the pointer. Within 14px it is fully hovered, fading out by 34px. The hovered pair's two halves thicken by 32% and brighten 12%. A hairline label appears at the pair: a 10px ink ring, a 52px 1px leader to the right that grows from 30% to full length, then Plex Mono 12.5px "A · T" with a muted "bp 07". The label fades with a 14/s exponential ease.
- Extra detail: a soft white point light (intensity 26, distance 14) follows the pointer on a plane at z = 3.2, so specular glints slide across the lacquer and silver as you move. It fades in and out when the pointer enters and leaves.
- Touch: native scrolling drives the unzip.

RECORDING MODE
- ?capture=1 adds "is-capture" to body, which shows a scripted 22px ink arrow cursor. window.__ready() turns true after fonts load and two frames render. window.__seek(t) sets everything as a pure function of t (7.0 s): spin = 0.32t; P = easeInOutQuad over 1.0-5.3 s, written to window.scrollTo so the sticky stage scrolls for real; hover alpha computed from distance (no smoothing).
- Cursor: 0-0.7 s glides from (86.5%, 82%) onto parent pair 9 and tracks it (label "C · G bp 09"); 1.25-1.95 s it eases off to (90.5%, 60%) and drifts to (91.5%, 55%) during the unzip; 5.4-6.15 s it lands on pair 10 of the right daughter and holds the label to the end.

QUALITY BAR
- 60 fps at DPR 2 on a laptop; tubes update in place, no garbage per frame.
- Objects read as real: glossy lacquer and polished metal with environment reflections, soft cast shadow on the backdrop, no flat clip-art colours.
- The fork, the drifting pieces and the spring landing must be readable on mute in two seconds.
- No beige, no neon, no pills or badges; all text sharp and aligned to the 64px margins.
```

### Asset prompts

#### No image assets
The page loads no images or video. The helix, materials, lighting and shadow are built in code with three.js, and the fonts come from Google Fonts.
