## 04 · Sora Kitchen
> Scroll carries you down one unbroken food shot: chopsticks lift wok noodles on terracotta, the noodles unspool into a floating spiral of prawns, lime and chili with callouts that draw themselves, and everything lands on a cream plate under "Your table is waiting".

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for Sora Kitchen, a wok-seared noodle bar: plain HTML/CSS/JavaScript with one 2D canvas (no WebGL, no libraries) that scrubs a 120-frame vertical food shot with scroll, an SVG layer of self-drawing callouts over it, and a full restaurant page below. Fonts from Google Fonts: DM Sans (400/500/600/700) and Fraunces (opsz 9..144, weights 600/700). It loads assets/frames/frame_001.jpg ... frame_120.jpg (1280x720 JPEG) and nothing else.

LOOK
- Colours: paper #F5EFE6 (page), ink #1F1610, muted #5F4E42, header cream #FBF4E9, terracotta #9C3E18 (runway and stage background, seen while frames load), craft band #E7DCCB, footer #1A130E.
- Header: position fixed, 82px tall, padding 0 56px, logo / nav / button spaced apart. Logo "Sora Kitchen" in Fraunces 700, 26px, letter-spacing -0.02em. Nav "The Twirl", "Wok Menu", "Wok Hei" (DM Sans 500, 14.5px, gap 38px, opacity 0.92) linking to #runway, #menu, #craft. Button "Reserve a table": padding 11px 22px, radius 8px, 1.5px currentColor border, transparent fill, DM Sans 600 14px. Text starts cream #FBF4E9 over the terracotta. Class dark-ink turns it ink; class scrolled (once the page is past the runway) adds a rgba(245,239,230,0.90) background, a 10px backdrop blur and a 1px rgba(31,22,16,0.08) bottom border. In either class the button fills ink with paper text. Colour, background and border transitions 0.35s (button 0.25s).
- Runway (#runway): a 4400px section holding a sticky 100vh stage (overflow hidden, user-select none) with the canvas filling it at z-index 2 and the text layers above.
- Beat 1 copy (left 64px, top 50% with translateY(-48%), max-width 470px, cream): h1 "Love at / first / twirl" on three lines in Fraunces 700, 96px, line-height 0.92, letter-spacing -0.03em, 22px below it the paragraph "Hand-pulled egg noodles flash-seared in a blistering carbon-steel wok with seared tiger prawns, toasted peanuts, and fresh lime." (DM Sans 18px/1.55, rgba(251,244,233,0.90), max-width 370px, 32px below), then the button "Explore the menu →" (fill #FBF4E9, text #24150D, padding 15px 30px, radius 8px, DM Sans 600 15px, shadow 0 14px 28px rgba(46,12,4,0.28)). Bottom left (left 64px, bottom 38px): "Scroll straight down to drop onto the plate ↓" in 14px 500, rgba(251,244,233,0.82).
- Beat 2 heading (left 56px, top 108px, max-width 400px): "A little bit of / everything" in Fraunces 700, 56px, line-height 0.98, letter-spacing -0.03em, ink.
- Beat 2 callouts: one SVG over the stage, viewBox 0 0 1440 900, width and height 100%, pointer-events none. Each callout is an ink dot (r 4), a polyline (stroke #1F1610, 1.35px, no fill, stroke-dasharray 260) and two text lines: label DM Sans 600 18px ink, sub DM Sans 400 13.5px #544133. The dots sit on the floating ingredients of the footage at a 1440x900 viewport:
  1 dot (842,195), line 842,195 972,195 1004,168; label at (1016,168) "Fresh squeezed lime"; sub at (1016,190) "Bright citrus cut against smoky wok char".
  2 dot (886,404), line 886,404 992,404 1020,382; label (1032,382) "Bird's-eye chili"; sub (1032,404) "Sliced red heat & roasted chili oil".
  3 dot (845,610), line 845,610 976,610 1008,638; label (1018,640) "Seared tiger prawn"; sub (1018,662) "Garlic-butter glaze with blistered shell".
  4 dot (566,445), line 566,445 438,445 408,420; label (144,420) "Crisp bean sprouts"; sub (144,442) "Tossed last second for bright cold crunch".
  5 dot (598,645), line 598,645 454,645 424,672; label (136,674) "Wok-seared egg noodles"; sub (136,696) "Tamarind soy glaze & crushed roasted peanuts".
  The SVG keeps its default "meet" scaling while the footage is cover-cropped, so recalibrate these points if you change the footage.
- Beat 3: "Your table is waiting" centred 136px from the top (width 90%) in Fraunces 700, 62px, letter-spacing -0.025em, line-height 1.02, ink; the button "Reserve a table" centred 42px from the bottom (ink fill, paper text, padding 16px 38px, radius 8px, DM Sans 600 15px, shadow 0 14px 28px rgba(31,22,16,0.22)).
- Below the runway, sections sit in a 1220px column with padding 112px 48px. Headings: Fraunces 700, 52px, letter-spacing -0.03em, line-height 1.04. Leads: 17px/1.6 muted, max-width 520px, 52px below.
- Menu (#menu): "From The Open Wok", lead "Four signature plates fired over 90,000-BTU jet burners for unmistakable smoky wok hei." Four rows on a 1.2fr 2fr auto grid (gap 32px, padding 28px 0, 1px rgba(31,22,16,0.14) rules, top rule 0.16): name in Fraunces 700 26px, description 15.5px/1.55 muted, price 22px 700.
  "Tiger Prawn Sesame Twirl" / "Springy alkaline noodles, char-kissed wild tiger prawns, roasted tamarind tare, crushed peanuts, crisp bean sprouts, bird's-eye chili, and lime." / $22
  "Black Pepper Beef Chow" / "Ribeye strips seared with Sarawak cracked black pepper, sweet soy, charred scallions, and wide hand-cut rice ribbons." / $24
  "Chili Crisp Dan Dan" / "Sichuan numbing chili oil, roasted sesame paste, crispy maitake mushrooms, pickled mustard greens, and springy wheat noodles." / $19
  "Charred Gai Lan Greens" / "Chinese broccoli blistered over high flame with roasted garlic oil and flaky sea salt." / $11
- Craft band (#craft, #E7DCCB): "Breath Of The Wok", lead "Every order is tossed solo in a seasoned carbon-steel pan — never steamed in bulk batches." Three paper cards (gap 32px, radius 14px, padding 32px, 1px rgba(31,22,16,0.08) border), titles Fraunces 24px, text 15px/1.6 muted:
  "90,000 BTU flame" / "Vaporizes sauce micro-droplets on contact, locking smoky caramelization onto every noodle strand."
  "House-aged tamarind soy" / "Simmered slowly with toasted shallots, palm sugar, roasted chilies, and cold-pressed sesame oil."
  "Pulled fresh each morning" / "High-protein wheat dough rested cold overnight for resilient bounce right to the final bite."
- Footer (#1A130E, padding 56px 48px, text rgba(245,239,230,0.72)): "Sora Kitchen" (Fraunces 24px, #F5EFE6) left, "214 Mulberry St, New York · Daily 12:00 PM – 11:00 PM" right.
- Reservation modal: fixed overlay rgba(20,14,10,0.52) with a centred paper card (radius 16px, padding 40px, max-width 440px): "Reserve The Wok Counter" (Fraunces 30px), "Counter and dining room tables in Nolita, New York." (15px muted), two white inputs (1px rgba(31,22,16,0.22) border, radius 8px, padding 13px 15px, DM Sans 500 15px) with placeholders "Your name" and "Party size & time", prefilled "Sam Patel" and "2 guests · Tonight 8:00 PM", then "Cancel" (outlined) and "Confirm table" (ink, flex 1).
- Under 960px: copy at left/right 24px, h1 56px, nav hidden, menu rows and craft cards in one column, sections padding 72px 24px.

ASSETS
- frames/frame_001.jpg ... frame_120.jpg (1280x720): one continuous 8-second vertical shot (see the asset prompts). Chopsticks hold a cluster of noodles with a prawn and lime on terracotta; the camera tilts straight down onto a cream wall as the noodles unfurl into a floating spiral ringed by prawns, lime, chili rings, sprouts and peanuts; the spiral then drops into a dome on a cream plate. The cream takes over around frame 40.

HOW IT RENDERS
- Preload all 120 frames as Image objects at start and draw frame 0 as soon as it arrives. Do not scrub a <video> element: seeking backwards stutters.
- Canvas backing store = window size x min(devicePixelRatio, 2), reset on resize (then redraw the last frame). Draw each frame "cover" (scale to fill, centre, crop the overflow) from naturalWidth/naturalHeight, so a sharper frame set drops in.
- Progress p = clamp(-runway.getBoundingClientRect().top / (runway height - viewport height), 0, 1). Frame index = floor(p x 119). No blending between frames.
- One ease everywhere: cubic in-out, ease(t) = 4t^3 below 0.5, else 1 - (-2t + 2)^3 / 2, with t clamped to 0-1.

INTERACTION
- Scrolling is the whole show; a passive scroll listener only updates the target p.
- "Explore the menu →" smooth-scrolls to 56% of the runway, into the floating spiral. Both "Reserve a table" buttons open the modal; "Cancel" closes it; "Confirm table" reads "Table confirmed — see you tonight", then after 1400 ms the modal closes and the label resets. html has scroll-behavior: smooth for the nav anchors.

MOTION (all driven by p)
- Beat 1 leaves over p 0.14-0.34: o = ease((p - 0.14) / 0.20); opacity 1 - o, transform translateY(calc(-48% - 280o px)), so the copy rises with the terracotta wall; it stops taking clicks once o reaches 0.4. The scroll hint fades as 1 - 7p.
- The header turns dark ink at p >= 0.34, where the cream backdrop takes over.
- Beat 2 heading: in = ease((p - 0.36) / 0.10), out = ease((p - 0.68) / 0.10); opacity in x (1 - out), translateY((1 - in) x 44 - out x 56 px).
- Callout i (0-4): in = ease((p - (0.40 + 0.025i)) / 0.10), out = ease((p - 0.70) / 0.09); group opacity in x (1 - out); the line draws itself from the dot with strokeDashoffset = (1 - in) x 260.
- Beat 3: in = ease((p - 0.84) / 0.12); the heading rises from 28px below and the button from 24px below as both fade in; the button takes clicks once in > 0.4.
- Smoothing: a requestAnimationFrame loop moves the displayed p 14% of the way to the scroll target each frame (cur += (target - cur) x 0.14) and renders every frame. Nothing moves on its own when the page is idle.

RECORDING MODE
- ?capture=1 skips the smoothing loop. window.__ready() is true once all 120 frames have loaded. window.__seek(t) sets the real window scroll (behavior 'instant') and renders from it, so each frame is a pure function of t. 10.0 s clip at 1440x900: 0-1.0 s at the top; 1.0-7.8 s linear through the whole runway; hold to 8.9 s; 8.9-9.95 s eased scroll another 0.92 viewport heights into the menu. Record by calling __seek(frame / 60) and capturing each frame. Thumbnail at 4.8 s.

QUALITY BAR
- 60 fps at DPR 2 while scrubbing in both directions; never a blank or half-decoded frame.
- The footage reads as one unbroken shot that only moves vertically, and the opening copy leaves upward with the terracotta.
- At 1440x900 every callout dot sits on its real ingredient (lime, chili, prawn, sprouts, noodles) and each line draws outward from its dot.
- The header stays readable on terracotta and on cream.
- No added pills, step numbers or eyebrow labels; solid buttons with 8px corners; real food footage, no illustrations.
```

### Asset prompts

#### frames/frame_001.jpg … frame_120.jpg (1280×720, JPEG)
One 8-second shot from an image-to-video model (16:9, 720p, 8 s; the prompt alone is enough, a start frame is optional), cut into 120 frames with `ffmpeg -i noodles.mp4 -vf "fps=15,scale=1280:720:flags=lanczos" -q:v 3 frames/frame_%03d.jpg`; the page scrubs them with scroll.

```text
One single continuous unbroken vertical slow-motion commercial studio food shot with zero jump cuts. Starts (0-2.0s) against a rich warm burnt-terracotta studio backdrop (#9E3E18) where dark wooden chopsticks coming in from top-right hold up a gleaming golden cluster of wok-seared spicy sesame noodles wrapped around a seared tiger prawn, fresh lime wedge, crushed peanuts, and scallions positioned right-of-center with clean empty terracotta space on the left. From 2.0-5.2s in one silky continuous downward camera tilt and vertical follow shot, the background transitions seamlessly straight down into a clean seamless warm cream studio backdrop (#F4ECE0) as the chopsticks gently release and lift away—the golden noodles unfurl vertically down the exact center of the frame in a sculptural twisting floating spiral ribbon surrounded in crisp slow motion by separated floating ingredients: plump seared tiger prawns, fresh lime wedge, crisp white bean sprouts, sliced red bird's-eye chilies, and roasted peanuts hovering in airy studio space with generous empty warm cream margins on the left and right. From 5.2-8.0s continuing straight downward with zero cuts, the entire twisting golden noodle spiral and floating shrimp drop smoothly straight down and land gracefully in a neat appetizing dome centered onto a wide minimalist matte cream ceramic dinner plate resting on a warm cream surface. Crisp magazine studio food photography lighting, razor-sharp focus, zero hands, zero text, zero logos.
```
