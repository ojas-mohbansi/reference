## 06 · Kuru Capsule
> A glass-domed capsule machine in a dark studio: drag its crank through a ratchet, the capsules jostle, one rolls out to a plinth, pops open and a soft-vinyl figure stands up.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for "kuru", a capsule-figure machine rendered as a real 3D object with three.js 0.170.0 loaded from a CDN as an ES module (import map for "three" and "three/addons/"; uses RoundedBoxGeometry and RoomEnvironment from the addons). Load Bricolage Grotesque (opsz 12..96, 400-700) and IBM Plex Mono (400, 500) from Google Fonts, and four cut-out figure images from assets/.

LOOK
- One full-viewport WebGL canvas. The scene is a dark, calm studio: a seamless sweep (floor that curves up into a back wall) in matte #252A35 (roughness 0.9), background and fog #11141B (fog 12 to 30). No UI boxes.
- Centre: a premium capsule machine. Body: rounded box 1.06 x 0.92 x 0.88 (corner radius 0.08), cool white enamel #E9EDF2 with a glossy clearcoat (roughness 0.38, clearcoat 1, clearcoat roughness 0.07), on four satin-metal feet. On top a polished chrome collar (cylinder r 0.50-0.52 plus a torus ring) and a clear glass dome: a sphere of radius 0.62 centred at y 1.40, cut where it meets the collar at y 0.98; MeshPhysicalMaterial with transmission 1, roughness 0.03, thickness 0.06, ior 1.46. A chrome cap and small knob crown it.
- Body front, top to bottom: a printed series card (0.68 x 0.21 plane, scaled 0.86, inside a satin bezel) drawn on a canvas at load time with a pale #E6EAF2 to #CFD6E3 gradient, the four figures in a row with soft floor shadows and the tiny mono line "kuru · series one"; a small satin coin plate with a black slot at the left; the crank; and the chute.
- Crank (whole assembly scaled 0.82, hub at y 0.555): a satin back plate, a chrome 12-tooth ratchet gear (extruded, outer r 0.19, root r 0.168), a dark graphite dial #1F232C with a chrome edge ring, a chrome wing handle (rounded box 0.36 x 0.082 x 0.07) and a satin grip knob at its right end. To the right a small chrome pawl lever rests on the gear teeth.
- Chute: an extruded chrome rounded-rectangle frame (0.44 x 0.31 outer, 0.355 x 0.235 inner), a near-black mouth, a smoked acrylic flap (#3A4150, opacity 0.62, clearcoat) hinged at its top edge, and a chrome lip below.
- Inside the dome: 40 capsules, radius 0.105. Each is two hemispheres: a coloured lid on top in one of #EE93B4 (pink), #9AA3E8 (lavender), #F09E72 (apricot), #EECB5A (butter), and a white cup #F3F5F9 below, both glossy with clearcoat, joined by a thin #D4D9E2 seam ring.
- Left and right of the machine, at x ±1.24, z 0.55: two low plinths (cylinder r 0.33, 0.03 tall, graphite #1C2029 with a fine chrome edge ring) waiting for figures.
- Overlay type: top-left wordmark "kuru" (Bricolage 21px, 700, -0.035em, #F2F4F8) with a 20px capsule mark (white circle, pink lower half, dark seam); under it the heading "One turn, / one friend." (Bricolage 500, clamp(38px, 3.5vw, 52px), line-height 1.02, -0.035em, second line #8E98AC); top-right "Drag the crank" in Plex Mono 11.5px #7E889B with a small circular-arrow icon. Under each plinth, a name tag that appears with its figure: name in Bricolage 600 34px #F2F4F8, and a Plex Mono 11px #8F99AD line: Momo "Soft vinyl bunny · 72 mm", Kumo "Soft vinyl cat · 66 mm", Anzu "Soft vinyl pup · 70 mm", Kinako "Soft vinyl pup · 68 mm".
- Lighting: HemisphereLight (#DFE6F2 / #0B0D12, 0.32); a key SpotLight (intensity 95, angle 0.5, penumbra 0.95) from up-front-left (-2.4, 5.4, 4.4) casting soft PCF shadows (2048 map); a cool rim DirectionalLight #C6D4FF (1.6) from back-right; a wall-wash spot that lights the back wall behind the dome so the glass reads; RoomEnvironment through PMREM at environmentIntensity 0.62 for reflections. ACES filmic tone mapping, sRGB output. Radial soft contact-shadow planes under the machine, the plinths and each figure.

ASSETS
- assets/toy_01_mochi.webp, toy_02_kiri.webp, toy_03_yuzu.webp, toy_04_taro.webp: four transparent cut-out figures (about 490-690 x 690-755 px, 18 px transparent margin). Each is shown as a camera-facing plane standing on a plinth (heights 0.64, 0.60, 0.62, 0.62 units), MeshBasicMaterial with toneMapped false and a slight 0.93 tint so it sits in the scene; a MeshDepthMaterial with the same map and alphaTest 0.5 lets it cast a real silhouette shadow. Order: Momo (bunny, pink capsule), Kumo (cat, lavender), Anzu (pup, apricot), Kinako (pup, butter).

HOW IT RENDERS
- Camera: 27° perspective, framed each resize so a 2.78 high by 3.9 wide window around (0, 0.9, 0.35) fits; slightly above, looking down. Pixel ratio min(devicePixelRatio, 2).
- The capsule pile is packed at load by a seeded relaxation (mulberry32): random start points, then 700 iterations of a small gravity step, pairwise sphere push-apart and clamping inside the dome (inner radius dome - 0.022 - capsule radius) and above the collar floor. Each capsule keeps a seeded random orientation.
- The released capsule is the lowest, most central one (min y + 0.8 x horizontal distance). After it leaves, the rest are relaxed again (260 iterations) and spring (zeta 0.45, wn 11) into the gap.
- Everything is a pure function of time and an event list (crank angle, ratchet click times, drop times), so it can be seeked.

INTERACTION
- Press on the crank (within 1.55 x the grip radius of the hub, on screen) and drag around it: the pointer angle around the hub drives the crank. Only clockwise motion counts (ratchet). Each full turn releases one capsule (queued at least 1.05 s apart).
- Click the machine body or dome (or press Space / Enter) to auto-turn one full revolution in 0.9 s.
- Cursor shows grab / grabbing on the crank and pointer on the machine.
- Released capsules alternate right then left plinth. A new capsule bound for an occupied plinth fades out the old figure, shells and name tag. Figures follow the capsule colour. If fewer than 10 capsules remain, 20 new ones spring in (staggered).
- Original detail: the studio light follows the cursor. The pointer position, smoothed, rotates scene.environmentRotation (x by (y - 0.5) x 0.35, y by (x - 0.5) x 1.5) and shifts the key and rim lights, so the soft-box highlights glide over the glass dome and chrome as you move.

MOTION
- Ratchet: 12 detents per turn. At each click the crank overshoots slightly (damped sine, 16/s decay, 40 rad/s, 0.012 rad), the machine shakes by about 1.6 mm, and the pawl rides up each tooth (rotation 0.1 - 0.2 x frac^1.4) then drops with a small bounce. The whole pile turns about the vertical axis by -0.09 x crank angle (stirred by the agitator), and every capsule jostles per click: seeded direction x exp(-7 dt) x sin(24 dt), amplitude 0.0075, stronger for lower capsules, plus a small wobble.
- Release sequence, seconds after the turn completes: 0 to 0.26 the capsule sinks out through the bottom of the dome; 0.28 to 0.50 it rolls out through the chute (the flap swings up to 1.05 rad and swings shut with a damped cosine); 0.50 to 0.62 it drops off the lip to the floor; 0.62 to 1.32 it rolls along a quadratic curve (out toward the viewer, then to the plinth) with ease 1 - (1 - u)^2.3, bumping up the 0.03 step of the plinth. Rolling is integrated at 240 steps/s (axis = up x velocity, angle = distance / radius), and the start orientation is set to the inverse of the total roll so the capsule stops exactly upright. It rocks to rest (0.16 rad, decay 9, 17 rad/s).
- 1.50: it opens. The coloured lid arcs up 0.36, flips 180° and lands cup-up behind and outside the plinth, rocking; the white cup slides out to the front-outer side in 0.42 s with an easeOutCubic and rocks.
- 1.53: the figure stands up on the plinth from 0.28 scale with an underdamped spring (zeta 0.42, wn 13), squash and stretch from the spring overshoot, fading in over 0.08 s. 1.62: the name tag rises 26px into place with a spring (zeta 0.78, wn 13).

RECORDING MODE
- ?capture=1 adds body.is-capture (shows a white SVG arrow cursor) and pre-builds two drops: forced pink (Momo, right plinth) and lavender (Kumo, left plinth). window.__ready() is true after fonts, textures, the card and renderer.compile; window.__seek(t) renders the state at t.
- Timeline (7.0 s): 0 to 0.36 the cursor glides from the lower right onto the grip; 0.38 to 1.28 first full turn (easeInOutSine, 12 clicks; the cursor rides the grip, pressed); capsule rolls to the right plinth, Momo stands at about 2.8 s; 3.00 to 3.90 second turn; Kumo stands on the left plinth at about 5.4 s; 5.7 to 6.8 the cursor drifts up over the dome and the highlights follow it. Thumbnail at 6.9 s.

QUALITY BAR
- 60 fps at DPR 2 on a laptop. Glass, enamel and chrome must look like real materials with real reflections; every object has contact shadows from one key light.
- Capsules never intersect each other or the dome; the released capsule's roll matches its travel.
- No cartoon UI, no badges, pills, counters or step numbers. Text stays minimal: wordmark, heading, hint, name tags.
```

### Asset prompts

#### toy_01_mochi.webp, toy_02_kiri.webp, toy_03_yuzu.webp, toy_04_taro.webp (about 490-690 x 690-755, WebP with alpha)
Four soft-vinyl figures, cut out on transparency; each stands on a plinth after its capsule opens, and all four are printed on the machine's series card. Any image model, then background removal.

```text
Studio product photo of a small designer soft-vinyl collectible figure, front view, slightly above eye level, centred, full body with feet visible. Matte soft-touch vinyl with a faint subsurface glow, rounded chubby proportions, closed or simple dot eyes and a small smile in dark brown paint, airbrushed pink blush on the cheeks, small paws resting on the belly. Soft diffused key light from top front left, gentle fill, subtle ambient occlusion where the paws meet the body. Plain light background for clean cut-out. No text, no labels, no logos, no props. Variants:
1. pink bunny (#FAD0DF) with tall upright ears, sleepy closed eyes;
2. lavender-blue cat (#B9BFE8), wide cloud-like body with soft lumps, closed eyes, fine whiskers;
3. apricot puppy (#F2A578) sitting, floppy ears, round black eyes;
4. butter-yellow puppy (#F4D55B) standing, long floppy ears, happy closed eyes.
```

#### Series card (drawn at load)
Not an image file: a 1360 x 420 canvas painted at load with a pale cool gradient, the four figure images in a row with soft ellipse shadows and the mono line "kuru · series one", used as the texture of the card on the machine's front.
