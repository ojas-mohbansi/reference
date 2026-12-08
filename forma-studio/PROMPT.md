## 10 · Forma Studio
> Milo, the studio's clay-style creative director, turns his head and eyes to follow your cursor around the screen, driven by 120 frames of one gaze-sweep video, beside a chat-style intro whose four buttons answer you.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for Forma, an interactive 3D and motion design studio: plain HTML/CSS/JavaScript with one 2D canvas (no WebGL, no libraries) that picks one of 120 frames of a character's gaze-sweep video from the pointer position, so the studio's creative director Milo looks at your cursor. Font: DM Sans (400/500/600/700) from Google Fonts. It loads assets/frames/frame_001.jpg ... frame_120.jpg (1280x720 JPEG) and nothing else.

LOOK
- Colours: emerald #0D4132 (page and hero), deep emerald #092E23, cream #F6F3EC, ink #12221C, muted #52665E, light text #F7F5F0, gold #E9C77B, footer #062119. body uses -webkit-font-smoothing: antialiased.
- Hero (#hero): 100vh, min-height 760px, overflow hidden, user-select none. The canvas fills it at z-index 2. A left blend at z-index 5, 46% wide, full height: linear-gradient(90deg, rgba(13,65,50,0.88) 0%, rgba(13,65,50,0.52) 68%, rgba(13,65,50,0) 100%), so the copy reads on any width. The footage puts Milo, chest up, in the right third against a dark teal-green wall (about #093126 in the corners to #116A56 near him).
- Header (absolute at the top of the hero, 82px, padding 0 54px, z-index 30): "Forma®" (700, 20px, letter-spacing -0.02em); nav "Work", "Approach", "Openings", "Contact" (500, 15px, gap 30px, rgba(247,245,240,0.86), white on hover) linking to #work, #approach, #contact, #contact; "Start a project" (padding 10px 18px, radius 8px, 1px rgba(247,245,240,0.34) border, rgba(255,255,255,0.08) fill, 8px backdrop blur, 600 13.5px).
- Copy block (left 56px, top 50% with translateY(-48%), max-width 580px, z-index 25): two muted lines "Hey there, meet Milo." / "Forma's Creative Director & Interactive Guide" (18px/1.5, rgba(247,245,240,0.56), 24px below); h1 "Glad you stopped in. Good craft tends to find us. Now, what are we building?" (500, 30px, line-height 1.32, letter-spacing -0.02em, 30px below).
- Button row (wrap, gap 10px, 22px below): four pills (radius 999px, padding 11px 20px, fill #F7F5F0, text #0F2B21, 600 14.5px, shadow 0 10px 24px rgba(5,24,18,0.28)): "Pitch us an idea" (active at load), "See selected work", "Send a brief hello", "How we operate". Hover (and class hovered) lifts 2px, scales 1.03, fills #FFFFFF, shadow 0 14px 28px rgba(5,24,18,0.38), 0.2s ease; active fills #E9C77B with #12221C text. Then inline text "Reach us hello@forma.studio" (14.5px, rgba(247,245,240,0.72), 8px left margin; the address underlined with 3px offset, linking to #contact).
- Reply box: rgba(8,36,27,0.72) fill, 1px rgba(247,245,240,0.16) border, radius 12px, padding 18px 22px, 12px backdrop blur, 15px/1.55 at rgba(247,245,240,0.92), max-width 500px, min-height 76px. Every reply starts with "Milo:" in #E9C77B 600. At load: "Milo: Move your cursor anywhere on screen — I track your pointer in real time across 120 Google Flow frames. Pick a button above or tell us what you want to launch."
- Bottom-left hint (left 56px, bottom 34px): "Move your cursor across the screen to guide Milo's gaze" (13.5px, rgba(247,245,240,0.58)).
- Below the hero, on cream with ink text: sections in a 1220px column, padding 112px 48px. Headings 700, 48px, letter-spacing -0.03em, line-height 1.05; leads 17px/1.6 muted, max-width 540px, 52px below.
- Work (#work): "Selected Interactive Launches", lead "We pair custom 3D motion, Google Flow video pipelines, and 60 fps browser engineering for flagship product drops." Three white cards (gap 28px, radius 16px, padding 32px, 1px rgba(18,34,28,0.09) border): tag 13px 600 #0D4132, title 24px 700 (-0.02em), text 15px/1.6 muted, a metric line (14px 600) under a hairline:
  "Hardware · Stockholm" / "Knurl Field Launch Film" / "Interactive overhead anodized synthesizer with real rotating photographed encoders and live WebAudio sound engine." / "3.4× preorder conversion lift"
  "Culinary · New York" / "Sora Kitchen Vertical Drop" / "One-continuous-shot vertical scroll noodle twirl dropping onto stoneware built from 120 Flow Omni 1.2 Flash frames." / "68% average scroll completion"
  "Identity · Tokyo" / "Miso & Mochi Shoji System" / "Spring-overshoot Japanese shutter interface with 38° rotating ceramic trays and live box builder." / "Awwwards Site of the Day"
- Approach (#approach, #092E23, light text): "How We Build Living Interfaces", lead "No heavy bloated 3D bundles that choke mobile browsers. Just crisp studio art direction and frame-accurate motion." (0.72 alpha). Three columns (gap 36px, 1px rgba(247,245,240,0.18) top rule, 24px above the title; title 22px 600, text 15px/1.6 at 0.72):
  "Art-directed cinema capture" / "We direct clean locked-off studio sweeps in Google Flow (Omni 1.2 Flash) with calibrated neutral lighting and exact color matching."
  "Polar frame scrubbing" / "120 predecoded JPEG frames paint directly to HTML5 Canvas on mouse or scroll input for zero-latency 60 fps bidirectional tracking."
  "Zero-bloat production code" / "Clean semantic HTML, tactile spring physics, instant load speed, and zero visual AI clichés."
- Contact (#contact): a white card (radius 18px, padding 48px, 1px rgba(18,34,28,0.1) border, 1.1fr 1fr grid, gap 48px). Left: "Tell Us What You're Launching" (40px) and "Two new client slots open for Q1. Share your product link, timeline, and ambition — Milo and our lead engineers respond within 24 hours." Right: three cream inputs (radius 8px, 1px rgba(18,34,28,0.18) border, padding 13px 16px, 500 15px) with placeholders "Your name & studio", "Email address", "What are we building?", prefilled "Maya Chen · Orbit Labs", "maya@orbitlabs.co", "Interactive product drop + Flow hero"; then "Send project brief" (emerald fill, white, radius 8px, padding 15px, 600 15px, full width).
- Footer (#062119, padding 48px, 14px, rgba(247,245,240,0.62)): "Forma® Studio" left, "© 2026 Forma Interactive · Copenhagen · Brooklyn · Tokyo" right.
- Under 960px: grids in one column, nav hidden, the copy block pinned 54px from the bottom with 24px sides, h1 22px.

ASSETS
- frames/frame_001.jpg ... frame_120.jpg (1280x720): one locked-off 8-second gaze sweep (see the asset prompts). Only the head and eyes move. In this set frame 0 looks into the lens, 24 far left, 34 up-left, 48 straight up, 60-72 left again, 84 low left, 100 down-left, 110-119 back into the lens.

HOW IT RENDERS
- Preload all 120 frames as Image objects at start and draw frame 0 as soon as it arrives.
- Canvas backing store = window size x min(devicePixelRatio, 2), reset on resize (then redraw the current frame). Draw the frame "cover" (scale to fill, centre, crop the overflow) from naturalWidth/naturalHeight. The index is rounded and wrapped into 0-119.
- The canvas also carries a CSS transform translate3d(shiftX px, shiftY px, 0) scale(1.03); the 3% overscan hides the edges when it shifts.

INTERACTION
- pointermove on window (mouse, pen, touch drag): nx = clientX / innerWidth, ny = clientY / innerHeight. Milo's eyes sit at (0.685, 0.38) of the viewport.
  dx = clamp((nx - 0.685) / 0.56, -1, 0.35); dy = clamp((ny - 0.38) / 0.48, -1, 1); left = max(0, -dx); dist = clamp(hypot(left, dy), 0, 1).
  Upper half (dy <= 0): up = -dy / (left - dy + 0.001); edge = lerp(24, 48, up); target frame = edge x dist. So eye contact is frame 0, far left 24, up-left about 34, straight up 48.
  Lower half (dy > 0): down = dy / (left + dy + 0.001); edge = lerp(84, 100, down); target frame = lerp(119, edge, dist). So eye contact is frame 119, low left 84, down-left 100.
  The cursor right of his face only reaches dx = 0.35 and moves no frames; instead the canvas shifts shiftX = 8dx px and shiftY = 5dy px so it still responds.
  These indices are calibrated to this video's sweep; re-map them for your own footage.
- Clicking a pill makes it the only active pill and swaps the reply box:
  "Pitch us an idea": "Milo: Drop your concept below — we turn raw ideas into living 60 fps launch sites in 3 weeks flat."
  "See selected work": "Milo: Scroll down to explore our recent Flow-powered launches for Knurl Field, Stackhouse, and Miso & Mochi." and smooth-scrolls to #work.
  "Send a brief hello": "Milo: Always down for a quick coffee or 15-minute Loom critique. Write us at hello@forma.studio."
  "How we operate": "Milo: Fixed-scope sprints, zero account-manager telephone, direct access to our motion directors and engineers."
- "Send project brief" changes its label to "Brief sent — Milo will reply within 24h". Anchors scroll smoothly (html scroll-behavior: smooth).

MOTION
- A requestAnimationFrame loop eases the shown frame toward the target the short way round the 120-frame ring: diff = target - current, minus 120 if it is over 60, plus 120 if under -60; current = (current + 0.14 diff + 120) mod 120. shiftX and shiftY ease 12% per frame. With no pointer movement Milo holds his last gaze; there is no autoplay.

RECORDING MODE
- ?capture=1 ignores the real pointer and shows a demo cursor: a 26px SVG arrow (path M4 2 L4 20 L9 15.5 L13.2 22 L15.6 20.6 L11.4 14.2 L18.5 14.2 Z in a 24 viewBox, fill #141816, 1.6px white stroke, round joins, drop-shadow 0 6px 12px rgba(0,0,0,0.42), z-index 60). window.__ready() is true once the 120 frames have loaded. window.__seek(t) loops every 8.4 s through waypoints in viewport fractions, cubic in-out per segment: 0.0 s (0.68, 0.38) eye contact; 1.4 s (0.14, 0.40) far left at the headline; 3.1 s (0.44, 0.06) up at the nav; 5.0 s (0.14, 0.66) down-left on "Pitch us an idea"; 6.4 s (0.31, 0.66) on "See selected work"; 8.4 s back to (0.68, 0.38). It draws the target frame and shift directly (no smoothing) and gives class hovered to the segment's end pill once the eased segment progress passes 0.65 (before that, the start pill). Record by calling __seek(frame / 60) at 1440x900. Thumbnail at 5.0 s.

QUALITY BAR
- 60 fps at DPR 2; never a blank frame while the gaze moves.
- His eyes clearly meet the cursor to the left, above and below, and look into the lens when the cursor is on his face.
- Shoulders and torso never move; only the head and eyes turn.
- The footage wall melts into #0D4132 under the left blend with no visible seam.
- No added labels, pills or step numbers beyond the four reply buttons; all copy stays on the empty left side of the wall.
```

### Asset prompts

#### frames/frame_001.jpg … frame_120.jpg (1280×720, JPEG)
One locked-off 8-second gaze sweep from an image-to-video model (16:9, 720p, 8 s; the prompt alone is enough, a start frame is optional), cut into 120 frames with `ffmpeg -i character.mp4 -vf "fps=15,scale=1280:720:flags=lanczos" -q:v 3 frames/frame_%03d.jpg`. The model will not hit the timings exactly, so step through your frames and update the gaze indices in the build prompt.

```text
Locked-off static tripod studio camera portrait of a charming original stylized 3D clay-and-felt animated-feature-style creative studio designer character positioned cleanly on the right third of the frame against a completely flat, solid, uniform rich emerald-pine green studio wall backdrop (#1D5C46), leaving generous completely empty solid green space across the left half of the frame for website text. The character is a warm, friendly young studio director with softly sculpted tousled dark-brown hair, sleek matte-black round glasses, expressive animated eyes, subtle tactile handcrafted clay skin texture, wearing a cozy textured oatmeal-cream ribbed knit turtleneck sweater and a tiny brass wireless studio earpiece. Chest-up framing, shoulders and torso stay completely still and anchored in place, zero camera movement, zero background shift. Over 8 seconds in ultra-smooth continuous animation with zero cuts, ONLY the character's head and eyes turn smoothly through a complete gentle studio gaze sweep: starting looking warmly straight at the camera (0-0.8s), smoothly turning to look far left (0.8-2.0s), lifting gaze to look up-left and straight up (2.0-3.5s), curving smoothly to look up-right and far right (3.5-5.2s), sweeping down to look down-right and straight down (5.2-6.8s), and gliding back to look down-left and straight into the lens with a warm subtle smile (6.8-8.0s). Soft cinematic studio rim lighting, zero text, zero hands, zero logos.
```
