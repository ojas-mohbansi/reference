## 03 · Kuro Aero Apex GT-04
> A signal-orange helmet page whose hero is a live rain lab: drag the intensity slider and real refractive drops bead and run down a hooded rider's forged-carbon helmet while streaks fall in depth and splash on the hood, then scroll into a split lookbook and a track-bag checkout.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework, one plain WebGL2 canvas plus HTML/CSS; Google Fonts Barlow Condensed 600/700/800, Inter 300-700 and Inter Tight italic 800) for "Kuro Aero", the product page of the Apex GT-04 forged-carbon motorcycle helmet. One fixed stage moves through three states: a rain-lab hero, a split lookbook and a checkout. It loads from assets/: rider_front.webp, rider_side.webp, lb_rider_full.jpg, lb_visor_macro.jpg, lb_helmet_stand.jpg, lb_rider_back.jpg, lb_helmet_profile.jpg and bag_thumbs.jpg.

LOOK
- Full-viewport fixed stage, no page scroll, signal orange #FF4800. Deep tone #E63E00, cyan #00B8FF, ink #121316, muted #7D8188, hairlines rgba(255,255,255,0.26).
- Behind the hero: three thick #E63E00 arcs (stroke 116/86/64, opacity 0.72/0.56/0.44) sweep up from the bottom-left. In the split they fade out and three thin white rings (opacity about 0.09, one dashed) fade in.
- Hero rider: the front cut-out, height min((VH+10)*0.965, VW*0.68/aspect), bottom edge 10px below the viewport, centred at 51.5% VW.
- Headline "built / for / velocity": Inter Tight italic 800, clamp(80px, 8.4vw, 150px), line-height 0.86, letter-spacing -0.03em, first baseline at 47.5% VH. "built" (x 64.8% VW) sits BEHIND the rider: the hood overlaps its first letter and darkens it slightly. "for" (50.5%) and "velocity" (43%) sit IN FRONT, white, with "ity" in cyan. Where the front words cross the rider they cast a soft shadow offset 8,11px.
- Rain lab, top-left (left 3%, top 6%, 268px wide): a frosted panel with a 1px rgba(255,255,255,0.30) border, a 7% white fill and a 14px backdrop blur. Header: "Test your visor" (Barlow Condensed 700, 18px, uppercase) and "Live" after a 6px white square. Three slider rows (Inter 500, 12px), label left and value right: "Rain intensity 40%", "Drop speed 72%", "Drop size 52%". Each has a 2px track (white up to the value, 34% white after) and a 12px square white thumb that scales to 1.3 on hover or hold.
- Top nav (right 3%, top 6.2%): a segmented group of white buttons "Explore", "Gear", "Wind Tunnel", "Contact" (Inter 600, 11.5px). The active one is #0B0C0E with white text.
- Telemetry at 70.5% / 16.5%: a water-drop icon and an outlined, fully rounded capsule holding a live number (Inter 300, 34px) and "%", labelled "Visor / hydro-sheen" (9.5px, uppercase). A 1.2px white leader line ends in an 8px white square on the visor pivot cap (rider image point 0.585, 0.303).
- Bottom-left: a brand mark (two nested quarter-arcs) and "Kuro / Aero" (Barlow 800, 15px). Below, "We engineer shells / for every lap and / storm." (Barlow 700, 26px, uppercase) and "Autoclave forged carbon and nano-hydrophobic optics, validated at 280 km/h in monsoon spray." (11px).
- Bottom-right: a 196x147 outlined frame with a 7px white corner square, holding lb_visor_macro.jpg, captioned "Hydro-Shield Visor" and "KA-04 · 2.2 mm". In live mode only, "Scroll to explore ↓" sits at the bottom centre.
- Split: a white panel covers 44-100% of the width. Its lookbook rail (left 53.6% of the panel, width 41.2%, 14px gaps) holds five cover-fit cards: lb_rider_full 4:5, lb_visor_macro 4:3, lb_helmet_stand 4:5, lb_rider_back 4:5, lb_helmet_profile 1:1. Images scale to 1.035 on hover.
- The spec column (0-44%) holds "BEYOND / THE APEX" (Barlow 700, clamp(32px, 3.1vw, 46px)) and "Autoclave-cured T800 forged carbon, tuned in a 280 km/h wet-track tunnel for zero lift and instant water shear." Below that is a 236px hairline table (metric in Inter 300 15px, description 11px): "100% T800 forged carbon", "1,240 g Feather shell", "ECE 22.06 FIM track rated", "Hydro-Coat Optical visor", "6-Port Aero intake". At the bottom: "$890" (Inter 300, clamp(44px, 4vw, 58px)), "Includes the smoked Hydro-Shield visor, a tear-off stack and titanium HANS posts.", and a white button "Order helmet →" with orange text that turns black on hover. A 56px corner-bracket reticle sits at 33.5% / 9%.
- The side rider (height min((VH+14)*0.95, VW*0.6/aspect), centred at 46.8%) straddles the seam. The title "Apex / GT-04 / Aero" (Inter Tight italic 800, clamp(76px, 7.9vw, 140px), line-height 0.88, x 23.8% VW, first baseline 55.5% VH) is three-toned: cyan left of the seam, ink #0E0F12 right of it, white wherever it crosses the rider. The rider takes the title's soft shadow.
- Checkout, left: an orange bag pane, 64% wide, with an outlined 36px back button, "Your track bag" (Barlow 700) with the count "04", and "4 items staged for your next session." Its table (Item / Quantity / Total) has rows with an 80px thumbnail, the name, the spec, the unit price, a 96x34 outlined − 1 + stepper, the row total and a × button:
  - "Apex GT-04 Carbon Helmet" (Forged carbon · Size M) $890;
  - "Monsoon 3L Track Shell" (Taped ripstop · Obsidian · M) $420;
  - "Hydro-Shield Smoked Visor" (Optical polycarbonate · Tear-off ready) $190;
  - "Thermal Track Balaclava" (Nomex knit · Obsidian) $95.
  The summary reads Subtotal $1,595.00, Delivery Free, and Total in Inter 300 at 32px.
- Checkout, right: a white drawer, 36% wide, with a soft warm shadow to its left. It has:
  - "Checkout" (Barlow 700, 30px), a lock icon with "Secure", and "A few details, then you're grid-ready.";
  - section labels Contact / Payment / Delivery (9.5px, uppercase, #9A9DA3);
  - 46px grey fields (#F5F6F8, 1px #E3E5E9, a small label above the value, orange border on focus): Full name "Kenji Takahashi", Email "kenji@kuroaero.io", Phone "+1 415 890 4210";
  - a card tile with a dark chip, "Card •••• 4821" and "08 / 28";
  - two delivery cards: "Trackside pickup / Collect from the paddock lounge / Free" and "Express courier / Flight-case delivery in 48 h / $25.00". The selected card gets an orange border and a #FFF8F5 fill, and its radio dot springs in with cubic-bezier(0.34,1.56,0.64,1);
  - a 52px orange button "Checkout — $1,595.00 →". When clicked it turns #141414 and reads "Order confirmed · #KA-0491";
  - the line "Duties included · Free returns within 30 days".

ASSETS (see the asset prompts below)
- rider_front.webp 2400x2299 and rider_side.webp 1920x2400 (alpha): bust cut-outs of the hooded rider facing left and right, cut flat along the bottom edge.
- lb_rider_full, lb_rider_back and lb_helmet_stand (960x1200), lb_helmet_profile (1000x1000) and lb_visor_macro (1200x900): cool-grey studio lookbook photos.
- bag_thumbs.jpg 960x240: four 240px tiles (helmet, shell, visor, balaclava), used with background-size 400% 100%.

HOW IT RENDERS
- Canvas setup: one WebGL2 canvas between the background art and the HUD, DPR min(devicePixelRatio, 2), premultiplied alpha, blendFunc(ONE, ONE_MINUS_SRC_ALPHA). Images are uploaded premultiplied with mipmaps and 8x anisotropy.
- Type textures: the type is drawn at load into two full-viewport 2D canvases at DPR. The hero canvas packs "built" into red, "for"/"veloc" into green and "ity" into blue (composite 'lighter'). The title gets its own canvas.
- Passes, in order:
  1. far streaks;
  2. a full-screen figure pass: the "built" line, then the rider over it (the front and side cut-outs cross-dissolve through a 16-tap horizontal whip blur, and a wet sheen band sweeps the front);
  3. droplet shadows, then droplet lenses;
  4. a full-screen overlay: the front words and the split title;
  5. near streaks;
  6. splashes.
  Always sample a texture and then multiply by an in-range mask. Calling texture() inside a per-pixel branch breaks mip selection and leaves lines at the image borders.
- Streaks:
  - 1500 far instances (z 0-0.5) and 760 near (z 0.5-1), each with seeded position, speed, length, alpha, width and an intensity threshold.
  - Speed is v = mix(820, 2650, z^1.35) px/s. Each streak wraps in a padded viewport at y = mod(y0*span + PY*v, span).
  - The phases PY and PX are integrated every frame (PY += dt*rate, PX += dt*rate*wind, rate = 0.45 + 0.75*speed), so speed and wind changes never jump.
  - Length is v*rate*0.04*(0.65+0.7*size). Width is mix(0.8, 6.8, z²), and edge softness grows with z³, so far streaks are thin and crisp and near ones wide and soft.
  - Alpha is mix(0.5, 0.17, z) * smoothstep(th, th+0.06, intensity), brightening from tail to head.
- Droplets, rebuilt on the CPU each frame in rider-image space (up to 2600 instances), using a 240px alpha map of the front cut-out:
  - Beads: 380 seeded beads where alpha > 0.95, weighted toward the helmet ellipse (centre 0.45, 0.35, radii 0.225, 0.215), radius (0.0015 + 0.0046*rnd²) of the figure height. Each appears when wetness W passes its threshold. W lags intensity by 1.1 s: W += (I - W)*dt/1.1.
  - Runners: 28, on 1.8-3.8 s cycles, with each path precomputed in 0.04 s steps. A runner starts on the crown or a shoulder and descends in stick-slip steps, v = stepLen*stair(rate*τ + 0.5*accel*τ²) with stair(x) = floor(x) + smoothstep(0.55, 1, fract(x)). It drifts outward off the dome and stops at the silhouette edge or after 0.1-0.34.
  - Runner heads stretch with speed and leave micro-beads that fade over 1-3 s. They wipe the beads they cross (which regrow in 0.6-2.6 s) and fade in the last 0.3 s of the cycle.
- Drop shader: each drop is an inverting lens. It samples the rider at centre - s*radius*2.7, giving a flipped image composited over orange, darkens to 0.38 at the edge, and adds a warm caustic low on the drop, an upper-left Blinn specular (pow 150 * 2.6) and a thin rim. The shadow pass draws the same quads 1.45x larger, offset down-right, at 30% black, only on the rider.
- Splashes: 520 events of 7 quads (one crown ring and six droplets) on a 5 s cycle. Each cycle re-places an event along x by the golden ratio and sets its height from a 96-sample top profile of the cut-out. A ring widens from 3 to 15px in 0.17 s. Droplets fly 70-240 px/s upward, fall at 950*age² px and live 0.36 s.
- Sheen and readout: the sheen is a diagonal band exp(-d²/0.0042) sweeping at 0.32/s with strength 0.20+0.22W. The telemetry number shows round(3 + W*94).

INTERACTION
- Sliders: intensity sets how many streaks, splashes, beads and runners appear. Speed sets the fall rate. Size sets streak length and width, and scales drops by 0.8 + 0.45*size.
- Pointer x sets the wind slant: -0.13 + (x/VW - 0.5)*0.44, eased at 3.2/s.
- The wheel (deltaY*0.0018), a touch drag and Arrow/Page/Space (±0.9) move a scene time between 2.9 and 6.55 s, eased with 1 - exp(-7.5*dt).
- Nav jumps: Explore 2.9, Gear 4.35, Wind Tunnel 5.3, Contact 6.55. The visor card jumps to 4.75, Order helmet to 6.55 and Back to 4.35.
- Checkout: the steppers run 1-9, × removes a row, and the delivery cards work by click or Enter/Space. Express adds $25.00 to the totals.

MOTION (scene time)
- 0-2.95 s: the rider zooms from 1 to 1.035. The headline sways ±3px.
- 2.95-3.35: the HUD fades and lifts 26px. The rain fades over 3.0-3.45.
- Turn, 3.02-3.86: the front and side riders cross-dissolve (smoothstep 0.32-0.68) through a whip blur of sin²(π*turn)*0.065 of the width. The front rider drifts from 51.5% to 54.5%; the side rider moves from 44% to 47.5% and scales from 0.95 to 1.
- Split, 3.78-4.30 (cubic ease-out): the white panel slides in, the spec column fades in from -28px and the title rises 26px.
- 4.22-6.0: the lookbook rail scrolls through its full height.
- 5.95-6.47: the bag pane rises from the bottom as the scene lifts 32% VH. The drawer slides in from the right 0.08 s later (quintic ease-out).

RECORDING MODE
- ?capture=1 adds is-capture to body and shows a scripted SVG cursor.
- window.__ready() is true once the fonts, images, textures and rain cache are ready.
- window.__seek(t), for t in 0-7.4, renders that exact frame. The rain state (W, PY, PX, wind) is precomputed in fixed 1/60 s steps.
- The script:
  - the cursor arcs to the intensity thumb (0.12-0.80) and presses at 0.84;
  - it drags intensity from 40% to 96% (0.88-1.72) and releases at 1.78;
  - it glides to the visor (1.92-2.78), with the wind following it, then fades (3.0-3.22);
  - the turn, split, lookbook and checkout play;
  - from 6.36 the cursor returns and clicks Express courier (6.78-6.87), so the total becomes $1,620.00 at 6.82;
  - it moves to the submit button and hovers it from 7.22.

QUALITY BAR
- 60 fps at DPR 2. The rider is sharp at 1:1 at 2x, with carbon flakes and ripstop visible.
- Drops read as glass: a flipped refraction, a dark rim, a hot specular point and a soft shadow, never white dots. Streaks are graded by depth.
- No image-border lines, no popping drops, no jumps when a slider moves. A calm layout with no extra badges, and a checkout that reads like a real store.
```

### Asset prompts

#### rider_front.webp (2400×2299, WebP with alpha)
The hero rider, facing left, drawn by the WebGL figure pass. Droplets refract it and splashes land on its top edge. Make it in two steps. Step 2 uses the step-1 image as its reference image and only pulls the camera back. Then remove the flat orange background and crop the image so the bust touches the bottom edge.

```text
Step 1:
Studio campaign photograph, photoreal, of a motorcycle rider shown as a bust from mid-torso up. Body angled three-quarters toward camera-left, head turned a little further left so the helmet visor faces the left side of the frame.

Helmet: a full-face motorcycle helmet in forged carbon fibre. Marbled chopped-strand forged-carbon pattern (irregular glossy black and graphite flakes, some flakes catching light) under a deep glossy clear coat. A small sculpted rear spoiler, two low crown vents, a visor pivot plate with a round anodised-graphite screw cap, a chin bar with fine black mesh vents. A smoked, dark-tinted, glossy visor (#0E1014) carrying one crisp curved reflection of a large rectangular softbox.

Jacket: a black technical three-layer hardshell rain jacket in matte black ripstop nylon, taped seams, storm flap, high collar zipped up against the chin bar. The jacket hood is pulled up over the back of the helmet; its stiffened brim frames the helmet crown, and the visor and chin bar stay fully visible. Fine water beads and a wet sheen on the shoulders, hood and helmet.

Lighting: a large cool-white softbox key from the upper left gives crisp specular highlights on the visor and the carbon clear coat; a strong warm orange rim light (#FF4800) from the right and slightly below grazes the jacket edges and the helmet's right flank. High contrast, deep blacks, no crushed detail.

Background: perfectly flat solid signal orange #FF4800 seamless, no gradient, no vignette, no floor, no cast shadow on the background.

Framing: figure centred; the top of the hood about 6% below the top edge; the bust is cut off by the bottom edge of the frame (the jacket continues out of frame at the bottom); shoulders span about 78% of the frame width; nothing cropped at the sides. Shot on a medium-format camera, 80 mm, f/8, everything tack sharp: individual carbon flakes, ripstop weave and seam tape visible at 100%.

No text, no labels, no logos, no brand marks, no face visible. It will be cut out and shown full height on an orange web page with live rain falling around it.

Step 2 (reference image: the step-1 image):
Studio campaign photograph, photoreal. Same rider, helmet, hood, jacket, wet sheen and lighting as the attached reference image; change only the framing: the camera is pulled back. A bust from mid-chest up. Body angled three-quarters toward camera-left, head turned a little further left so the visor faces the left side of the frame.

Helmet: full-face motorcycle helmet in forged carbon fibre, marbled chopped-strand flakes (glossy black and graphite) under a deep glossy clear coat, small rear spoiler, two crown vents, a round graphite visor pivot cap, chin bar with fine black mesh vents, smoked glossy visor (#0E1014) carrying one crisp curved softbox reflection. Jacket: black three-layer ripstop hardshell rain jacket, taped seams, storm flap, collar zipped up against the chin bar, hood pulled up over the back of the helmet with its stiffened brim framing the crown. Fine water beads and wet sheen on the shoulders, hood and helmet.

Lighting: large cool-white softbox key from the upper left (crisp speculars on visor and clear coat), strong warm orange rim light (#FF4800) from the right and slightly below grazing the jacket edges. High contrast, deep blacks with detail.

Background: perfectly flat solid signal orange #FF4800, no gradient, no vignette, no floor, no shadow.

Framing: the figure occupies only the central 60% of the frame width, with clean solid orange on both sides; neither shoulder nor sleeve touches the left or right edge (at least 15% orange margin each side). The top of the hood sits 5% below the top edge. The bottom edge of the frame cuts horizontally straight across the chest. Tack sharp everywhere: carbon flakes, ripstop grid and seam tape visible at 100%.

No text, no labels, no logos, no brand marks, no face visible. It will be cut out and shown full height on an orange web page with live rain falling around it.
```

#### rider_side.webp (1920×2400, WebP with alpha)
The rider turned to face right. The page cross-dissolves to it during the turn, and in the split it straddles the orange and white halves. Use rider_front as the reference image, then remove the flat orange background.

```text
Studio campaign photograph, photoreal. The rider wears the exact same forged-carbon full-face helmet (marbled black and graphite chopped-carbon flakes under a deep glossy clear coat, small rear spoiler, two crown vents, round graphite visor pivot cap, smoked glossy visor #0E1014) and the exact same black three-layer ripstop hardshell rain jacket with taped seams, high zipped collar and the hood pulled up over the back of the helmet, as in the attached reference image. Now the rider is turned to face camera-right: body in a three-quarter right profile, head in right profile so the visor faces the right side of the frame, chin level, a calm confident stance.

Lighting: a large cool-white softbox from the upper left, behind the shoulder, draws a crisp highlight along the hood and the helmet crown; a warm signal-orange (#FF4800) fill from the front right, so the smoked visor reflects a soft orange glow and the carbon clear coat carries orange speculars. High contrast, deep blacks with detail. Fine water beads on hood, shoulders and helmet.

Background: perfectly flat solid signal orange #FF4800, no gradient, no vignette, no floor, no shadow.

Framing: a bust from mid-chest up; the figure occupies the central 58% of the frame width, clean solid orange on both sides, nothing touching the left or right edge; the top of the hood 5% below the top edge; the bottom edge cuts straight across the chest. Tack sharp everywhere.

No text, no labels, no logos, no brand marks, no face visible. It will be cut out and placed on a split orange and white product page.
```

#### lb_rider_full.jpg (960×1200, JPEG)
The first lookbook card (4:5): the full-length rider. Reference image: rider_front.

```text
Fashion lookbook photograph, full body. The rider wears the exact same forged-carbon full-face helmet (marbled black and graphite chopped-carbon flakes under a deep glossy clear coat, small rear spoiler, two crown vents, round graphite visor pivot cap, smoked glossy visor #0E1014) and the exact same black three-layer ripstop hardshell rain jacket with taped seams, high zipped collar and the hood pulled up over the back of the helmet, as in the attached reference image. He also wears slim black technical riding trousers with matte knee armour panels and black leather riding boots, black gloves. Standing pose, three-quarter view toward camera-left, weight on the back leg, one gloved hand relaxed. Full figure head to boots centred, 6% margin above the hood and below the boots.

Lighting: one large cool-white softbox key from the upper left, soft fill from the right, gentle rim; background: light cool grey seamless studio #C9CED4 with a gentle falloff to #B8BEC5 near the floor, soft contact shadow. Photoreal, medium-format camera, everything tack sharp. No text, no labels, no logos, no brand marks, no face visible. Portrait 4:5. Shown as a card in a vertical lookbook column on a white product page.
```

#### lb_rider_back.jpg (960×1200, JPEG)
A lookbook card (4:5): a rear three-quarter view showing the spoiler. Reference image: rider_front.

```text
Fashion lookbook photograph from behind. The rider wears the exact same forged-carbon full-face helmet (marbled black and graphite chopped-carbon flakes under a deep glossy clear coat, small rear spoiler, two crown vents, round graphite visor pivot cap, smoked glossy visor #0E1014) and the exact same black three-layer ripstop hardshell rain jacket with taped seams, high zipped collar and the hood pulled up over the back of the helmet, as in the attached reference image. Three-quarter rear view: the rider looks away over his right shoulder, showing the helmet's rear spoiler and crown vents, the hood's back, the jacket's taped yoke seam and a small reflective tab. Framed from the top of the hood to mid-thigh, centred, 6% margin above the hood.

Lighting: one large cool-white softbox key from the upper left, soft fill from the right, gentle rim; background: light cool grey seamless studio #C9CED4 with a gentle falloff to #B8BEC5 near the floor, soft contact shadow. Photoreal, medium-format camera, everything tack sharp. No text, no labels, no logos, no brand marks, no face visible. Portrait 4:5. Shown as a card in a vertical lookbook column on a white product page.
```

#### lb_helmet_stand.jpg (960×1200, JPEG)
A lookbook card (4:5): the helmet alone on a stand. Its square crop is also the helmet tile in bag_thumbs. Reference image: rider_front.

```text
Product photograph: the forged-carbon full-face motorcycle helmet from the attached reference image, on its own without the jacket or hood, displayed on a minimal brushed-aluminium helmet stand with a round base, three-quarter front view facing camera-left. Marbled black and graphite chopped-carbon flakes under a deep glossy clear coat, small rear spoiler, two crown vents, round graphite visor pivot cap, chin bar mesh vents, smoked glossy visor #0E1014 with one crisp softbox reflection, a black neck roll. Helmet centred, stand base near the bottom, 8% margin above the helmet.

Lighting: one large cool-white softbox key from the upper left, soft fill from the right, gentle rim; background: light cool grey seamless studio #C9CED4 with a gentle falloff to #B8BEC5 near the floor, soft contact shadow. Photoreal, medium-format camera, everything tack sharp. No text, no labels, no logos, no brand marks, no face visible. Portrait 4:5. Shown as a card in a vertical lookbook column on a white product page.
```

#### lb_helmet_profile.jpg (1000×1000, JPEG)
The last lookbook card (1:1): the helmet in exact side profile. Reference image: rider_front.

```text
Product photograph: the forged-carbon full-face motorcycle helmet from the attached reference image, on its own without the jacket or hood, resting on a low matte grey plinth, exact right side profile facing camera-right. Marbled black and graphite chopped-carbon flakes under a deep glossy clear coat, the sculpted rear spoiler clearly visible, crown vents, round graphite visor pivot cap, smoked glossy visor #0E1014 with one crisp softbox reflection along its curve. Helmet centred, filling 70% of the frame width.

Lighting: one large cool-white softbox key from the upper left, soft fill from the right, gentle rim; background: light cool grey seamless studio #C9CED4 with a gentle falloff to #B8BEC5 near the floor, soft contact shadow. Photoreal, medium-format camera, everything tack sharp. No text, no labels, no logos, no brand marks, no face visible. Square 1:1. Shown as a card in a vertical lookbook column on a white product page.
```

#### lb_visor_macro.jpg (1200×900, JPEG)
A macro of water beading on the visor. It is the 4:3 lookbook card and the hero's bottom-right preview frame, and its square crop is the visor tile in bag_thumbs.

```text
Macro product photograph, photoreal: the upper edge of a smoked, dark-tinted glossy motorcycle helmet visor (#0E1014) where it meets a forged-carbon helmet shell (marbled black and graphite chopped-carbon flakes under a deep clear coat). Dozens of round hydrophobic water beads of different sizes sit on the visor, each bead a tiny lens: a bright specular point at the top left, a dark rim, a soft bright caustic at its lower edge; two larger drops have started to run down, leaving a thin trail of micro-beads. One crisp curved reflection of a rectangular softbox crosses the visor.

Lighting: one large cool-white softbox from the upper left, soft fill from the right, cool neutral grey studio. Background beyond the helmet: out-of-focus light cool grey studio #C3C9CF.

Composition: the visor fills the lower-left two thirds diagonally, the carbon shell the upper right, shallow depth of field with the beads in the centre tack sharp. Colour palette: blacks, graphite, cool greys, white highlights only.

No text, no labels, no logos. Shown as a 4:3 lookbook card and a small preview card on a product page.
```

#### bag_thumbs.jpg (960×240, JPEG)
The track-bag thumbnail sprite, assembled in code from four 240×240 tiles and saved as one JPEG (q 88). From left to right:
1. a square crop of lb_helmet_stand.jpg;
2. the jacket image below (reference image: rider_front);
3. a square crop of lb_visor_macro.jpg;
4. the balaclava image below.

```text
Jacket tile:
Studio product photograph: the black three-layer ripstop hardshell rain jacket from the attached reference image, on an invisible ghost mannequin, front three-quarter view facing camera-left, hood up and empty, collar zipped, taped seams, storm flap, matte ripstop grid texture. Jacket centred, filling about 75% of the frame height.

Lighting: one large cool-white softbox key from the upper left, soft fill from the right, gentle rim; background: light cool grey seamless studio #C9CED4 with a gentle falloff to #B8BEC5 near the floor, soft contact shadow. Photoreal, medium-format camera, everything tack sharp. No text, no labels, no logos, no brand marks, no face visible. Square 1:1. Shown as a small square product thumbnail in a shopping bag list.

Balaclava tile:
Studio product photograph, photoreal: a black thermal knit motorcycle balaclava, flame-resistant fine-gauge knit with a ribbed neck skirt and a single wide eye opening, displayed on an invisible head form, three-quarter view facing left. The knit texture is visible and slightly matte, with soft highlights on the crown.

Lighting: one large cool-white softbox from the upper left, soft fill, a soft contact shadow below. Background: light cool grey seamless studio #C9CED4 with a gentle falloff to #B8BEC5 at the bottom.

Composition: product centred, filling about 70% of the frame height, square format. No text, no labels, no logos. Shown as a small square product thumbnail in a shopping bag list.
```
