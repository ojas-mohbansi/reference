## 04 · Velin
> A printed magazine page lies on a flatbed scanner's glass; drag the glowing light bar up or down and every line it has passed re-sets as a clean, editable document.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for "Velin", a scanner that turns printed pages into live documents. Plain HTML, CSS and JavaScript, Google Fonts (Bodoni Moda, Bricolage Grotesque, Geist, Geist Mono, Source Serif 4), and two photos from assets/: photo_train.jpg and photo_berth.jpg. No canvas library, no WebGL.

LOOK
- Design space 1440x900 in one #stage div, scaled with transform to fit the window (scale = min(W/1440, H/900), centred). Page background #0B0C0E with one very faint radial light (rgba(120,150,160,0.07)) centred on the scanner.
- Left column (x 80, width ~470):
  - Top row at y 44: wordmark "Velin" (Bricolage Grotesque 20px/600, -0.02em, #F1F3F5) after a 22px rounded mark: a dark square with a thin glowing mint bar across its middle (#DFFBF3, glow rgba(150,236,214,0.7)). Nav to the right: "Product", "Pricing", "Sign in" (Geist 13px #7E858E).
  - Heading at y 262: "Every page," / "set live." in Bricolage Grotesque 66px/500, line-height 0.98, letter-spacing -0.045em; line 1 #F2F4F6, line 2 #737B85.
  - Copy (Geist 15.5px/1.58, #959CA5, 380px): "Lay any printed page on the glass. Velin reads it one line at a time and hands it back as a clean document: headings, lists and tables you can edit."
  - Actions: light button "Scan a page" (44px tall, radius 11, #ECEFF2 on #0C0E11 text, 14px/600, soft drop shadow) and a text link "How it reads" (#A9AFB7).
  - Readout at y 748, 300px wide: a 1px hairline (rgba(255,255,255,0.10)) whose fill (#BFEFE2 with a faint glow) grows with progress, then Geist Mono 11.5px #6E7680: "N of 18 lines set" (N in #C5CBD2) left and "Northbound, p. 42" right.
- Scanner housing at x 660, y 22, 700x856, radius 24: graphite aluminium gradient #1D2024 -> #16181B -> #121417, inset top highlight rgba(255,255,255,0.09), inset 1px rim rgba(255,255,255,0.06), deep shadow 0 40px 80px rgba(0,0,0,0.55).
- Glass bed inset 26px (648x804, radius 10): near-black radial #0E1216 -> #07090B, inset shadow. Ruler ticks every 10px along the top and left edges (1px rgba(255,255,255,0.22) at 55% opacity) and a small registration triangle in the top-left corner. A diagonal glass sheen sits over everything (112deg, two faint white stripes at 0.045 and 0.025 alpha).
- The page (540x764) sits at bed offset (20, 10), pressed to the glass: 1px dark edge and 0 18px 40px rgba(0,0,0,0.55) shadow. It has two stacked layers of identical size.
- PRINT layer, a magazine page: paper #EEF0EE with a seeded grain canvas (540x764, each pixel 255 - floor(r*r*34), multiply at 55%). Content in fixed bands (left/right padding 36):
  - y 26: masthead "NORTHBOUND" (Bodoni Moda 14px/600, tracking 0.34em) and italic "Winter 2026 · Rail" (Source Serif 4, 9.5px), 1px plum (#7B2346) rule under.
  - y 66: headline Bodoni Moda 45px/42px 600: "The last sleeper / trains of the / north." with "north." italic 500 in #7B2346. Ink #16171A.
  - y 204: italic standfirst 12.5px/17px #33353A: "Six overnight lines still run above the sixtieth parallel. We rode every one of them in a single January week."
  - y 252: photo_train.jpg, 468x200, object-fit cover, contrast 1.1 / saturate 0.86, with a 3px halftone dot overlay (radial dot 0.75px, multiply 38%). An inset photo_berth.jpg 112x112 with a 5px paper border overlaps its bottom-right corner (right 50, top 386).
  - y 458: italic caption 8.5px "Platform 3, Narvik, 16:40. The train leaves in the dark and arrives in the dark."
  - y 512: two columns 224px + 224px, gap 20. Left: justified Source Serif 9.3px/13px body with a 37px plum Bodoni drop cap ("Nobody takes the night train north to save time. You take it because the berth is made before you board, because the window turns from grey to blue to black before Boden, and because somewhere past the Arctic Circle the carriage goes quiet in a way an airport never does. Six lines are left. All six ran on time."). Right: plum Bodoni italic 17px/20px pull quote under a plum rule: "You fall asleep in one country and wake up in a quieter one." with "CONDUCTOR, LINE 94" below.
  - y 622: "THE SIX LINES" (Bodoni 10px, tracking 0.3em, plum) over a 1.5px ink rule, then a table with columns 1fr/64/64/52: ROUTE, DEPARTS, ARRIVES, BERTH; rows "Stockholm — Narvik 18:02 13:10 €89", "Oslo — Bodø 23:25 09:39 €74", "Helsinki — Kolari 19:12 07:58 €96", 18px rows with 0.5px rules, old-style tabular numerals.
  - y 742: folio "42" left, "Northbound — Winter 2026" right.
- DOC layer, the live document, white #FFFFFF, same bands but an editor's layout:
  - y 28: breadcrumb "Scans / Northbound / Sleeper trains" (Geist 11px #8A919A, slashes #C5CAD0) and right "Editable copy" after a 6px cobalt (#3557F0) dot.
  - y 70: H1 Bricolage Grotesque 31px/36px 600, -0.03em, #111418, two lines "The last sleeper trains" / "of the north", then "Imported from print · 6 min read" (11.5px #8A919A).
  - y 204: lead paragraph Geist 13px/19px #4A515A, two lines with the standfirst text.
  - y 252: a gallery grid (1fr + 128px, gap 8, height 200): the same two photos, crisp, no halftone, radius 10 with a hairline ring. Caption at y 460 in Geist 11px #8A919A.
  - y 494: H2 "What we found" (Bricolage 15px/600) and four bullets (Geist 12.5px/20px #2B3038): "Six overnight lines still run north of 60°." "All six ran on time, every night." "A berth costs less than a hotel room." "The best window is the one after Kiruna."
  - y 614: H2 "The six lines" and a real table (radius 9, 1px #E3E6EA ring): header row #F6F7F9 "Route Departs Arrives Berth" and the three rows, times in Geist Mono 11.5px; the last cell "€96" has a 1.5px cobalt selection ring.
  - y 744: Geist Mono 10px #A2A8B0 "Set from print by Velin" / "3 blocks · 1 table · 164 words".
  - Every text line is its own element (class ln), so the document sets line by line.
- The lamp: a 360px tall element across the whole bed width, centred on the bar. A soft mint halo gradient (rgba(140,232,208) / rgba(170,242,222) rising to rgba(230,255,248,0.55) at the centre) and a 4px core #F4FFFC with box-shadows 0 0 6px 2px rgba(210,255,242,0.95) and 0 0 22px 6px rgba(130,230,204,0.55). Over the bare glass to the right of the page a brighter blurred lamp tube shows. A faint screen-blended spill follows it.
- The grip: a 28x64 brushed aluminium handle (radius 9, horizontal gradient #2A2E33 / #4A4F56 / #353A40 / #24272B, grooves in the middle, highlight and shadow) sticking out of the housing's right edge at the bar's height, with a small glowing mint LED where it meets the housing.

ASSETS
- assets/photo_train.jpg (1100x470): sleeper train at a snowy platform at blue hour.
- assets/photo_berth.jpg (520x520): sleeper compartment interior at night.

HOW IT RENDERS
- One CSS variable --b on the page = bar position in page px (range -24 to 786).
- PRINT layer: clip-path: inset(var(--b) 0 0 0), so only what the lamp has not reached stays printed. A shade overlay on it, built from --b with calc(): a mint lit band (rgba(200,245,232,0.30)) just below the bar fading by +70px, then darkening to rgba(8,12,18,0.24) by +260px and 0.28 at the bottom, so the paper under the glass is dim except where the lamp shines.
- DOC layer: clip-path: inset(0 0 calc(100% - var(--b)) 0).
- Per frame, for each document line with page-space bottom `bot` (measured once after fonts load): d = b - bot; opacity u = smoothstep((d - 2) / 16); translateY (1 - u) * 5px; and dry = smoothstep((d - 14) / 120). Colour = color-mix(in oklab, var(--ink) dry*100%, #3FB896), so freshly set lines arrive in the lamp's mint and dry to their ink colour. The photo gallery instead fades with smoothstep((b - top) / 30).
- A 1.5px cobalt caret sits at the end of the last set line; it blinks at 1.9 Hz and stays solid while the lamp moves faster than 20 px/s.
- The lamp, spill and grip are moved with translate3d; the grip also tilts by clamp(v * 0.018, -9, 9) degrees from the bar's velocity.
- The readout counts lines with u > 0.5 out of 18 and sets the hairline fill width.

INTERACTION
- Drag the grip: the bar follows the pointer with the grab offset kept. Press anywhere on the glass bed: the bar target jumps to that height and you can keep dragging. Pointer capture, touch-action none, so touch works too.
- The bar is a spring follower: stiffness 210, damping 2*sqrt(210)*0.72 (slightly under-damped), integrated in 1/240 s substeps, so it settles with a soft overshoot after you let go.
- "Scan a page" sends the bar to the top and starts a fresh downward sweep.
- Hovering a set block shows a faint cobalt wash (rgba(53,87,240,0.06), 1px ring at 0.18) and a dotted drag handle at its left.
- Idle: 0.9 s after release the target sweeps down at 82 px/s, waits 2.2 s at the bottom, sweeps back up at 190 px/s (the page reprints), waits 0.8 s, and repeats.

MOTION
- All motion comes from the spring and the per-line ramps above; nothing pops. Ease used for scripted moves: easeInOutCubic.

RECORDING MODE
- With ?capture=1 the body gets is-capture and a scripted cursor (arrow, grab hand, I-beam SVGs) shows; without that class the cursor is hidden. window.__ready() is true after fonts and decoded images; window.__seek(t) is a pure function of t.
- The bar target over 6.5 s: 150 + 120t until 2.45 s (headline to photo); dragged up to 238 by 3.55 s (photo reprints); dragged down to 710 by 5.15 s (list and table set); then released and drifting at 95 px/s to 786. The spring is re-simulated from t = 0 in fixed 1/60 frames with 4 substeps each, cached by frame.
- Cursor: rests at (470, 640), glides to the grip by 2.35 s, holds it as a grab hand until 5.2 s, then moves to the H1 (1210, 178) and becomes an I-beam; the H1 block shows its hover state from 5.75 s.

QUALITY BAR
- 60 fps at device pixel ratio 2; every line stays sharp at 2x.
- The page must read as real paper under glass: grain, halftone photo, contact shadow, dim unlit paper and a lit band at the lamp.
- The document side must look like shipped editor UI, calm and white, with real headings, a list and a table.
- No pills, badges, neon borders or debug text. No beige, no orange.
```

### Asset prompts

#### photo_train.jpg (1100×470, JPEG)
The main photo of the printed feature (shown halftoned in print, crisp in the document gallery).

```text
Editorial travel photograph for a printed magazine feature. A dark bottle-green vintage sleeper train stands at a quiet northern railway platform at blue hour in light snowfall; a row of warmly lit compartment windows recedes in gentle perspective from right to left, soft snow on the platform edge, one platform lamp, deep blue sky, faint mountain silhouette. Camera: 50mm, eye level from the platform, wide landscape framing with the train filling the lower two thirds, calm and cinematic, shallow depth of field on distant carriages. Lighting: cold ambient blue (#1E2A3D, #3A4C66) against warm tungsten window light (#F2B66A). Real photographic grain, natural colour, no people in focus. No text, no labels, no logos, no signage lettering, no numbers. Shown as a wide magazine photo about 1000x470 px.
```

#### photo_berth.jpg (520×520, JPEG)
The inset photo on the printed page and the second gallery image in the document.

```text
Editorial interior photograph for a printed magazine feature. Inside a vintage sleeper train compartment at night: a neatly made narrow berth with crisp white linen and a folded grey wool blanket, polished walnut panelling, a small brass reading lamp glowing warm, the dark window showing blurred snowy landscape and blue dusk. Camera: 35mm, slightly above, tight square-ish framing, quiet and tactile. Lighting: warm lamp (#E9A95C) against cool window blue (#2C3B55). Real photographic grain and natural colour. No people, no text, no labels, no logos. Shown as a small inset photo about 400x400 px.
```

The paper grain is drawn in code at load time from a seeded random generator; it is not an image file.
