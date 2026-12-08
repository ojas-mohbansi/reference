## 05 · Meridian Telemetry
> A pixel-tile globe for the Meridian telemetry product that, as you scroll, pinches into a glowing fissure and tears open onto a live dashboard; scroll back and it closes again.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework) for "Meridian", a maritime telemetry product: a pixel-tile globe that, as you scroll, pinches into a burning fissure and tears open onto the product's live dashboard. Use plain Canvas 2D only (no WebGL), Instrument Serif, Inter (400-700) and JetBrains Mono (400-600) from Google Fonts, and one image: assets/land-mask.png.

LOOK
- Stage #0B0F0E, text #F5F6F8, Inter, antialiased. One full-screen canvas plus one DOM element, a floating top bar. Title tag "Meridian — Rift Transition".
- Top bar: fixed, top 18 px, centred, pill, background rgba(12,15,18,0.82) with backdrop-filter blur(14px), 1 px border rgba(255,255,255,0.10), padding 7/10/7/18 px, gap 24 px. A 7 px #FF7E24 square (radius 1.5) and "Meridian" (Inter 600 12.5 px, -0.01em, white); links "Network", "Deck", "Routes", "API" (JetBrains Mono 10 px, uppercase, 0.14em, rgba(255,255,255,0.52), white on hover); button "Rift ↕" (#FF7E24, text #090B0E, JetBrains Mono 600 9.5 px, uppercase, 0.12em, padding 6x12, pill).
- Everything else sits on one grid of square tiles: CELL = max(9, round(0.0135*min(W,H))) px (12 at 1440x900), each tile cut by a 1.5 px dark gap (at least 2 device px) on its right and bottom.
- Globe: orthographic Earth, radius min(0.40*W, 0.64*H), centre (0.5*W, 0.55*H), so it overflows top and bottom. View centre latitude 10°, longitude -45 - 7*sin(0.2*clock). Light direction (-0.42, 0.5, 0.76). Land tiles pale mint: lerp(rgb(50,86,72), rgb(216,232,224), clamp(0.08 + 1.02*lambert)) * (0.80 + 0.20*sqrt(z)) * (0.95 + 0.07*hash), 6% of tiles 20% darker. Ocean tiles near-black green: lerp(rgb(13,21,19), rgb(25,41,36), lambert) * (0.8 + 0.2*z) + rim*rgb(14,40,32), rim = 0.9*smoothstep(0.80, 1.0, rho). Outside the disc to rho 1.16, a ragged fringe of rgb(34,62,52) tiles flickers at 4 Hz (probability 0.42*w, alpha 70 + 150*w, w = 1 - (rho - 1)/0.16).
- Ports: USNYC NEWARK (40.68, -74.15), NLROT ROTTERDAM (51.95, 4.14), BRSSZ SANTOS (-23.96, -46.33), ZACPT CAPE TOWN (-33.91, 18.42). Marker: 11 px #0B0F0E square holding an 8 px #FF7E24 square, plus a ring growing from 5 to 18 px radius while fading 0.75 -> 0, 0.9 Hz, staggered 0.27 per port. Label chip 13 px to the right: 24 px tall, radius 4, rgba(9,12,11,0.92), 1 px rgba(255,255,255,0.16) border, a 6 px orange square, code in rgba(214,228,222,0.58), name in #F4F8F6, JetBrains Mono 600 at clamp(0.0074*W, 10, 11.5) px. Hidden when z < 0.08.
- Routes NEWARK->ROTTERDAM, NEWARK->SANTOS, SANTOS->CAPE TOWN: 65 slerp points lifted by (0.025 + 0.07*angle/pi)*sin(pi*s), hidden behind the globe. Stroke a solid rgba(255,126,36,0.28) 1 px line, then dashes [5,6] rgba(255,150,62,0.95) 1.7 px with offset -36*clock. One vessel dot per route (#FFE2C4, radius 2.6, orange shadow blur 10) at 0.2 laps/s, phases 0, 0.45, 0.7.
- Deck (what the tear reveals), painted once to a device-resolution canvas:
  Centred headline at 0.118*H, Instrument Serif 400, clamp(0.032*W, 26, 46) px, #F3F6F4: "Meridian. Every corridor, on one live screen." Below it, JetBrains Mono 500 about 11.5 px, 0.12em, rgba(214,228,222,0.74): "REAL-TIME MARITIME TELEMETRY · 148 ACTIVE SENSORS · 60 HZ SYNC".
  A white app window 15.5% in from each side, from 1.8 headline sizes below the headline top down to 4% above the bottom, radius 12, shadow rgba(0,0,0,0.55) blur 54 offset-y 20, 1 px rgba(255,255,255,0.12) rim. Lay it out on a 994x676 design scaled by s = min(w/994, h/676).
  Title bar 34 high #F1F3F6, traffic lights #FF5F57 #FEBC2E #28C840, "Meridian OS — Active Corridors" (Inter 500 12, #6B7280).
  Sidebar 18.5% wide, #F6F8FA: orange square + "Meridian OS" (Inter 700 13.5), "WORKSPACE" (mono 9.5, #9AA3AF), six rows with 1.4-stroke line icons: Active Corridors (selected: white pill, #E2E6EC border), Vessel Telemetry, Thermal Drift, Port Alerts (badge "3", #C2410C on #FFEDD5), Buoy Grid, Live Webhooks; footer green dot #16A34A and "148 sensors live".
  Main: "Active Corridors" (Inter 600 17) and a segmented control "24 h" (selected) / "7 d" / "30 d". Four KPI cards (#FAFBFC, border #E8EBF0, radius 9) with a 15-point sparkline: "14.8 kt" Gulf Stream peak, "▲ 0.6 kt" #16A34A; "99.96%" Satellite uptime, "30 d" #0284C7; "2,418" Tracked vessels, "▲ 112" #EA580C; "+0.38°C" Thermal delta, "▲ 0.04" #D97706.
  Chart card (62% wide) "Corridor speed", "North Atlantic Express · knots · 24 h". Bars card "Vessels by corridor", "Under way now": North Atlantic 412 (#FF7E24), Kuroshio 366, Agulhas 298, Humboldt 241, Labrador 187 (#334155 on #EEF1F5, full scale 440).
  Table, mono headers ID ROUTE CORRIDOR SPEED TEMP STATUS, as many rows as fit (3-7), first row tinted #FFF7ED with a 2.5 px orange left bar: MR-402 USNYC → NLROT North Atlantic Express 14.2 kt 18.4°C ON TIME; MR-226 BRSSZ → ZACPT South Atlantic Gyre 13.6 kt 21.3°C ON TIME; MR-118 JPYOK → USLAX Kuroshio Boundary 16.8 kt 22.1°C SURGE; MR-771 NOOSL → ISREK Norwegian Trench 09.6 kt 07.2°C ON TIME; MR-209 ZACPT → SGSIN Agulhas Corridor 15.1 kt 20.6°C ON TIME; MR-530 CLVAL → PAPTY Humboldt Upwelling 11.3 kt 13.9°C SHIFT; MR-315 CAHAL → GBFXT Labrador Shelf 08.4 kt 04.1°C ON TIME. Status dots: ON TIME #16A34A, SURGE #EA580C, SHIFT #0284C7.
  Live chart, drawn every frame: grid lines at 10/12/14/16 (#EEF1F5), x labels 00:00 06:00 12:00 18:00 Now; 48 points of 12.7 + 1.3*sin(0.19x + 0.4) + 0.6*sin(0.61x + 2.1) + 0.24*sin(1.73x + 0.9), x = i + 0.6*clock, y range 9-17, midpoint-quadratic smoothing, #EA580C 2 px line over an rgba(255,126,36,0.22 -> 0) area; head dot (white 5 / orange 3.2) with a ring pulsing at 1.1 Hz; current value top right ("12.4 kt", Inter 700 18) beside a green "LIVE" whose dot breathes as 0.55 + 0.45*cos(4.2*clock).
  Pixel dust around the window: tiles outside the window, clear of the headline and top bar, density (0.56*e^(-d/50) + 0.24*e^(-d/190)) * (0.12 + 1.3*cluster), d = distance to the window, cluster = two-octave value noise through smoothstep(0.30, 0.80). Mostly dark greens rgb(24-42, 46-78, 39-64), fewer mid and pale ones up to rgb(210,228,220); alpha 0.55-0.95; 40% twinkle as 0.72 + 0.28*sin(2.4*clock + phase); about a quarter carry a glyph.
- Glyphs: JetBrains Mono 500 at 0.62*CELL, centred in a tile, from "1 7 / [ ] + = : < > 0 { } | - * 4 9 ~ .", in rgba(150,204,182,0.62), rgba(196,232,218,0.78) or rgba(120,170,150,0.5); at most 225 per frame.

ASSETS
- assets/land-mask.png, 2048x1024 equirectangular land/sea mask, white land, black sea (see the note below). Read once into a Uint8Array (red > 127 = land).

HOW IT RENDERS
- DPR = min(devicePixelRatio, 2). Start after the mask and fonts load (fonts capped at 3 s). Per frame, fill two Uint32 buffers at tile resolution (COLS x ROWS): tile colours and glow.
- Globe precompute on resize: per tile, lit land and ocean colours and 3x3 sub-sample lookups into the mask (inverse orthographic: lat = asin(z*sin(lat0) + y*cos(lat0)), dlon = atan2(x, z*cos(lat0) - y*sin(lat0))). Per frame, add the current longitude, count land samples f, mix ocean -> land by smoothstep(0.30, 0.64, f).
- Compose: fill #0B0F0E; where the deck is revealed, clip to those tile runs and draw the deck canvas and live chart; add bloom; scale the tile buffer up nearest-neighbour into a device-size layer, punch the gaps with a repeating pattern via destination-out, draw it; draw glyphs; draw ports and routes, clipped to the band while it closes.
- Bloom without WebGL: put the glow buffer in a COLS x ROWS canvas, downsample with high-quality smoothing to 1/2 then 1/4, draw both over the screen with 'lighter': full buffer at alpha 0.55, quarter buffer at 0.7.
- Noise: sin-hash fract(sin(x*127.1 + y*311.7)*43758.5453); 1D value-noise fbm, octaves 0.62 + 0.38; flicker from time quantised to 4, 6, 10 or 20 Hz.
- Spine, per row: x = W*(0.5 + amp*(0.058*sin(5.4*ny - 2.0) + 0.022*fbm(4.2*ny + 1.3) + 0.006*sin(13*ny - 2.2*clock))), amp = 0.45 + 0.55*smoothstep(0.25, 1.1, t).
- Band (0.22-1.80 s): only a vertical band of globe stays. Half-width HW(t) is a monotone (Fritsch-Carlson) cubic through (0.22, 0.66) (0.34, 0.26) (0.50, 0.115) (0.78, 0.062) (1.10, 0.040) (1.50, 0.020) (1.80, 0) in fractions of W: it closes fast and keeps thinning without stalling. Lens shape: hw*(1 - k*(2ny - 1)^2), k = 0.36*(1 - smoothstep(0.26, 0.95, t)). Ragged edges: fbm(6.5*ny +/- t) * (0.5 + min(3.4, 0.05*hw)) cells plus +/-0.45 cell per-row jitter at 20 Hz. Each edge is one unbroken stair of orange tiles joining row to row: rgb(255,134,40), 12% rgb(255,186,92), 6% ember rgb(122,62,22); sometimes a second tile inside; glow 0.42 + 0.2*heat, heat = smoothstep(1.38, 1.80, t) pulls them toward the core colour. From 0.23 to 1.62 s up to 4 stray tiles scatter outside each edge (dark green, ghost globe tiles at 60% alpha, ember rgb(214,110,34)).
- Fissure (from 1.50 s): a core of hot tiles on the spine, half-width 0.5 growing to 1.1 cells with fbm, appearing over 1.66-1.80 s, 14% flickering to 45% alpha. Core colour by heat: rgb(255,126,32) -> rgb(255,150,48) -> rgb(255,172,72); heat per row = smoothstep(1.70, 2.20, t + 0.30*(1 - min(1, 2.2*|ny - 0.5|))) so the middle heats first; white-hot rgb(255,250,240) in the middle 10% of the height over 1.98-2.22 s. Halo of 0.9 + 2.7*smoothstep(1.6, 2.1, t) tiles each side: dark green lerp(rgb(24,46,38), rgb(46,90,74)) with glyphs on 42% (reshuffling at 6 Hz), ember rgb(240,128,40) close to the core, rare rgb(222,234,229) sparks, 12% gaps at 10 Hz.
- Tear (2.22-3.55 s): u = (t - 2.22)/1.33, snap = smoothstep(0.70, 1, u)^1.5. Half-width A = (0.004 + 0.14*u^1.5 + 0.66*snap)*W, vertical reach E = 0.03 + 0.42*u^1.2 + 1.2*snap of the height from the centre, row half-width A*(1 - (dy/E)^2)^0.55, plus fbm ragging of (1 + 4u) cells and per-tile jitter. Inside, the deck shows. Tiles within 1.6 cells of the edge flash pale (rgb(238,243,240) / rgb(166,184,177)) 16% of the time at 10 Hz; dust fades in with depth. The fire cools toward rgb(60,112,92) as smoothstep(0.12, 0.55, u). All edge effects fade over 3.30-3.85 s. Port labels fade over 0.24-0.40 s, routes over 0.45-1.25 s; the globe stops drawing after 1.82 s.

INTERACTION
- Wheel or trackpad scroll scrubs the transition: target += deltaY*0.0007, clamped 0..1. Scrolling back closes the rift.
- "Rift ↕" toggles the target between 0 and 1. "Network" jumps to 0 (globe), "Deck" to 1 (dashboard). "Routes" and "API" are inert.

MOTION
- The timeline is 4.2 s. Progress chases its target at a constant 1.25/4.2 per second (a full open takes 3.36 s) and the frame is render(progress*4.2, clock), so scrubbing always shows the same frames.
- The clock runs in real time (frame dt capped at 50 ms) for idle loops: globe sway, flowing dashes, vessels, port pulses, dust twinkle, scrolling chart, LIVE dot. At rest, globe or deck keeps these going.

RECORDING MODE
No fake cursor. window.__ready() is true after the mask and fonts load. window.__seek(t) calls render(clamp(t, 0, 4.2), t), a pure function of t. Record 4.2 s at 1440x900, 60 fps (252 frames), one __seek per frame. Beats: globe holds to 0.22 s, lens closes into a band to 1.50, pinch to 1.80, fissure ignites white-hot to 2.22, tear opens onto the deck to 3.55, then settles.

QUALITY BAR
- 60 fps at DPR 2 with Canvas 2D only: all per-tile work in typed arrays at tile resolution (about 120x75); only the final scale-ups touch full resolution.
- Tiles stay square and on one grid in every phase, with crisp gaps; the only blur is the bloom. Band edges are one continuous stair line; continents stay recognisable hard-edged tiles.
- The deck at rest is a real, readable app screen: sharp text, no tiles over it, no dust behind the headline or top bar.
- Same progress, same frame; nothing pops when scrubbing back and forth.
```

### Asset prompts

#### land-mask.png (2048×1024, PNG)
World land/sea mask the globe samples 3×3 per tile through an orthographic projection to decide which tiles are land.

Not made with an image model. It was rasterised by code from public-domain Natural Earth admin-0 country outlines into a 2048×1024 equirectangular image (longitude -180° at the left edge, latitude +90° at the top), white land on black sea, drawn at 2× and thresholded at 50% to 1-bit. Any land/sea mask in the same projection works.
