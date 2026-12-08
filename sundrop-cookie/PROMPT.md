## 05 · Sundrop Cookies
> Scroll cranes a floating brown-butter cookie down from a blue summer sky into a buttercup meadow while it turns on its axis, the "Taste The Sky" letters scatter upward, and "The Difference" and four craft notes rise around it, above a full cookie shop.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for Sundrop, a brown-butter cookie bakery: plain HTML/CSS/JavaScript with one 2D canvas (no WebGL, no libraries) that scrubs a 120-frame sky-to-meadow cookie shot with scroll, DOM headlines and hotspots over it, and a cookie shop below. Fonts from Google Fonts: DM Sans (400/500/600/700) and Syne (700/800). It loads assets/frames/frame_001.jpg ... frame_120.jpg (1280x720 JPEG) and assets/cookie_cutout.png (343x335, transparent PNG).

LOOK
- Colours: ink #1B1815, muted #5C5349, cream #FBF7F0 (page), meadow #F1EBE0 (craft band), sky blue #4B8EC7 (runway and stage background, seen while frames load), gold #F4C46D, footer #141210.
- Header: position fixed, 82px tall, padding 0 54px, logo / nav / button spaced apart. Logo "Sundrop" in Syne 800, 28px, letter-spacing -0.03em, white with text-shadow 0 2px 14px rgba(14,28,48,0.34). Nav in a dark glass bar (padding 6px, gap 6px, radius 10px, rgba(18,22,26,0.52), 12px backdrop blur): "The Cookie", "Shop Cookies", "24h Dough" (DM Sans 600 14px, rgba(255,255,255,0.92), padding 8px 16px, radius 7px, hover fill rgba(255,255,255,0.14)) linking to #runway, #flavors, #craft. Right: "Cookie Tin (0)" (fill #1B1815, white, padding 11px 22px, radius 8px, DM Sans 600 14px). Once the page is past the runway the header gets class solid: rgba(251,247,240,0.92) background, 12px backdrop blur, 1px rgba(27,24,21,0.08) bottom border, logo in ink with no shadow (background transition 0.3s).
- Runway (#runway): 3600px tall, holding a sticky 100vh stage (overflow hidden, user-select none). The canvas fills it at z-index 2. A bottom scrim 270px tall at z-index 6: linear-gradient(180deg, transparent 0%, rgba(16,22,12,0.44) 100%).
- Sky headline "Taste The Sky": centred, top 14%, Syne 800, 114px, letter-spacing -0.03em, line-height 0.94, white, nowrap, text-shadow 0 12px 34px rgba(14,34,62,0.28). At load, split it into one inline-block span per character (spaces become &nbsp;): 13 spans.
- Meadow headline "The Difference": centred, bottom 48px, Syne 800, 112px, same tracking and line-height, white, text-shadow 0 14px 36px rgba(18,22,12,0.38), opacity 0 at first.
- Four hotspots around the cookie (z-index 24, gap 12px). Each is a 46px dark tile (#141210, radius 10px, white DM Sans 700 15px, shadow 0 14px 28px rgba(14,12,10,0.38)) beside a light card (rgba(251,247,240,0.92), 10px backdrop blur, padding 10px 16px, radius 10px, shadow 0 12px 28px rgba(14,12,10,0.18)) holding a 14px 700 title over a 12.5px muted line:
  top left (left 11%, top 30%): "70%" / "Single-origin dark" / "Hand-chopped Valrhona puddles"
  top right (right 11%, top 30%, tile on the outside, text right-aligned): "✦" / "Browned butter" / "Toasted alpine creamery gold"
  bottom left (left 11%, bottom 26%): "24h" / "Cold-rested dough" / "Deep toffee caramelization"
  bottom right (right 11%, bottom 26%, mirrored like top right): "◎" / "Maldon sea salt" / "Crisp pyramid finish flakes"
- Scroll hint centred 28px from the bottom: "Scroll to drop from sky to meadow ↓" (DM Sans 600 14px, rgba(255,255,255,0.9), text-shadow 0 2px 10px rgba(0,0,0,0.28)).
- Below the runway, sections sit in a 1220px column with padding 112px 48px. Headings: Syne 800, 52px, letter-spacing -0.03em, line-height 1.02. Leads: 17px/1.6 muted, max-width 540px, 52px below.
- Shop (#flavors): "Baked Thick, Crisp-Edged & Gooey", lead "Every dough batch rests cold for 24 hours so browned alpine butter, raw muscovado sugar, and hand-chopped chocolate bake into crisp lacy rims and molten centers." Four white cards in a row (gap 24px, radius 16px, padding 26px, 1px rgba(27,24,21,0.08) border, hover translateY(-6px) over 0.25s). Each starts with a 195px tinted tile (radius 12px, 20px below) showing the cookie cutout 148px wide with filter drop-shadow(0 16px 22px rgba(27,20,14,0.28)); the same image is recoloured per flavour with CSS filters. Title Syne 700 20px, text 14px/1.55 muted, then a row with the price (18px bold) and an ink "Add" button (padding 10px 16px, radius 8px, DM Sans 600 13.5px):
  "Sea-Salt Dark Chunk", tile #F7ECD9, no filter: "Our flagship brown-butter dough loaded with 70% dark chocolate pools and flaky Maldon salt." $6
  "Toasted Pecan Toffee", tile #EFE0CE, sepia(0.18) saturate(1.12): "Caramelized Georgia pecans, house-shattered butterscotch toffee, and roasted milk chocolate." $6.50
  "Double Espresso Fudge", tile #E6DFD8, brightness(0.74) contrast(1.22), shadow alpha 0.34: "Black Dutch cocoa dough folded with dark espresso ganache chunks and crisp cacao nibs." $6.50
  "Pistachio White Chunk", tile #E6EFE0, hue-rotate(32deg) saturate(1.05), shadow alpha 0.26: "Roasted Sicilian pistachio paste swirled into caramelized white chocolate chunks and crisp edges." $7
- Craft band (#craft, #F1EBE0), a 1.15fr 1fr grid (gap 60px, centred): left, "Baked To Order. Shipped Warm-Sealed.", lead "We brown grass-fed cultured butter in copper kettles until hazelnut-fragrant, chill the dough overnight, and bake thick 5 oz rounds on stone decks." (20px below), then "Three minutes in a 325°F oven brings back the exact molten chocolate puddle straight from our bakery." (16px/1.65 muted). Right, a dark tin card (#1B1815, cream text, radius 18px, padding 42px): "The Signature Tin of 6 — $34" (Syne 34px), "Pack six thick brown-butter cookies in our reusable embossed cream tin. Ships nationwide every Monday–Thursday." (rgba(251,247,240,0.75)), three stats between two rgba(255,255,255,0.14) hairlines (value in Syne 28px #F4C46D over a 13px caption): "5 oz" Per thick cookie, "24h" Cold dough rest, "70%" Dark cacao pools; a full-width gold button "Order Signature Tin — $34" (#F4C46D, ink text, DM Sans 700 15px, padding 15px, radius 8px).
- Footer (#141210, padding 48px, 14px, rgba(251,247,240,0.65)): "Sundrop Cookies" (Syne 22px, white) left, "© 2026 Sundrop Cookie Co. · Portland & Austin" right.
- Under 1024px: two cookie columns, craft band in one column, both headlines 56px, hotspots and nav bar hidden, sections padding 72px 24px.

ASSETS
- frames/frame_001.jpg ... frame_120.jpg (1280x720): one continuous 8-second crane-down shot (see the asset prompts). The cookie faces the camera high in a blue sky full of cumulus clouds; the camera descends past alpine ridges into a buttercup meadow framed by pale limestone boulders while the cookie turns about its vertical axis (edge-on around frame 50) and ends centred above the flowers, showing its other face.
- cookie_cutout.png (343x335): the cookie's front face cut out of the first frame; used only in the four shop cards.

HOW IT RENDERS
- Preload all 120 frames as Image objects at start and draw frame 0 as soon as it arrives. Do not scrub a <video> element: seeking backwards stutters.
- Canvas backing store = window size x min(devicePixelRatio, 2), reset on resize (then redraw the last frame). Draw each frame "cover" (scale to fill, centre, crop the overflow) from naturalWidth/naturalHeight, so a sharper frame set drops in.
- Progress p = clamp(-runway.getBoundingClientRect().top / (runway height - viewport height), 0, 1). Frame index = floor(p x 119). No blending between frames.
- One ease everywhere: cubic in-out, ease(t) = 4t^3 below 0.5, else 1 - (-2t + 2)^3 / 2, with t clamped to 0-1.

INTERACTION
- Scrolling drives the stage; a passive scroll listener only updates the target p. Nav anchors scroll smoothly (html scroll-behavior: smooth).
- "Add" on a cookie card adds 1 to a tin counter shown in the header as "Cookie Tin (N)" and reads "Added" for 1100 ms. "Order Signature Tin — $34" adds 6 and changes its label to "Signature Tin added".

MOTION (all driven by p)
- Sky letters scatter while the cookie starts to turn. For span i (0-12, centre m = 6): l = ease((p - 0.14 - 0.014i) / 0.22); transform translate3d((i - m) x 26l px, (-210l - |i - m| x 14l) px, 0) rotate((i - m) x 7.5l deg); opacity 1 - l. The left letters go first; outer letters fly wider, higher and tilt outward.
- Meadow headline: k = ease((p - 0.48) / 0.20); opacity k; transform translateX(-50%) translate3d(0, (1 - k) x 68 px, 0) scale(0.92 + 0.08k).
- Hotspot i (0-3, in the order listed): v = ease((p - 0.56 - 0.05i) / 0.14); opacity v; it slides in from 22px outside (left ones from -22px, right ones from +22px) and 12px below.
- The scroll hint fades as 1 - 6p.
- Smoothing: a requestAnimationFrame loop moves the displayed p 14% of the way to the scroll target each frame (cur += (target - cur) x 0.14) and renders every frame. Nothing moves on its own when the page is idle.

RECORDING MODE
- ?capture=1 skips the smoothing loop. window.__ready() is true once all 120 frames and every <img> on the page have loaded. window.__seek(t) sets the real window scroll (behavior 'instant') and renders from it, so each frame is a pure function of t. 9.6 s clip at 1440x900: 0-1.2 s at the top; 1.2-6.8 s linear through the whole runway; hold to 8.0 s; 8.0-9.5 s eased scroll another 0.95 viewport heights into the shop. Record by calling __seek(frame / 60) and capturing each frame. Thumbnail at 6.2 s.

QUALITY BAR
- 60 fps at DPR 2 while scrubbing in both directions; never a blank or half-decoded frame.
- The cookie reads as a real baked cookie (melted chocolate pools, salt flakes, crisp rim) through the whole turn; no flat illustration.
- The letters scatter cleanly off the top while the cookie turns; "The Difference" stays readable over the darkened meadow.
- At 1440x900 the four hotspot cards sit in the corners around the cookie and never cover it.
- No added pills, step numbers or eyebrow labels; solid buttons with 8px corners.
```

### Asset prompts

#### frames/frame_001.jpg … frame_120.jpg (1280×720, JPEG)
One 8-second shot from an image-to-video model (16:9, 720p, 8 s; the prompt alone is enough, a start frame is optional), cut into 120 frames with `ffmpeg -i cookie.mp4 -vf "fps=15,scale=1280:720:flags=lanczos" -q:v 3 frames/frame_%03d.jpg`; the page scrubs them with scroll.

```text
Cinematic sunlit commercial food video with ultra-smooth downward vertical crane camera movement. Starts high in a luminous bright cerulean blue summer sky filled with soft sculpted white cumulus clouds: dead-center in razor-sharp focus hovers a single thick, artisanal gourmet brown-butter sea-salt dark-chocolate chunk cookie facing straight toward the camera, showing rich melted dark chocolate puddles and golden crinkly edges. Over 8 seconds, the camera cranes smoothly downward from the high clouds down into an idyllic sun-drenched alpine meadow carpeted in golden yellow buttercups and wildflowers framed by pale limestone boulders on the far left and right edges, while the centered floating gourmet cookie performs a slow, crisp 180-degree vertical-axis 3D rotation—turning cleanly edge-on halfway down to show its thick golden-baked rim, then revealing its crisp golden-caramelized underside dotted with chocolate, settling centered right above the glowing yellow wildflowers. Ultra-smooth camera gimbal, warm golden daylight, zero hands, zero text, zero logos.
```

#### cookie_cutout.png (343×335, PNG with alpha)
Not made by an image model: the cookie's front face was cropped from frame_001.jpg and its sky removed with a local background remover (for example rembg), then trimmed to a few pixels around the alpha. The shop cards reuse this one image four times, recoloured with CSS filters.
