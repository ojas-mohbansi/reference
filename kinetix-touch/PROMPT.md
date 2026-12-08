## 04 · Kinetix Lab
> A white bionics-lab hero where a human hand and a titanium bionic hand spring toward each other inside a crisp iridescent glass ring. They follow your cursor like a magnet and spark when they almost touch.

### Build prompt

```text
Build a single-file web page (index.html, no build step, no framework, one plain WebGL2 canvas plus HTML/CSS, Inter 400/500/600 from Google Fonts) for "Kinetix Lab", a bionics lab. A human forearm reaches in from the left and a bionic forearm from the right. They meet fingertip to fingertip below the headline, inside a large crisp iridescent ring. It loads two transparent WebP cut-outs from assets/: hand-human.webp and hand-bionic.webp.

LOOK
- Full-viewport fixed stage, pure white #FFFFFF, no scrolling. Ink #0E0F12, muted #A4A7AE.
- Headline, centred, two lines: "Kinetix Lab" / "Limbs that feel". "Limbs" is in the muted colour at weight 500; the rest is Inter 600 in ink. font-size clamp(42px, min(4.75vw, 7.7vh), 80px), line-height 1.02, letter-spacing -0.042em. JS sets its top (see HOW IT RENDERS) so the hands never cover a letter.
- Top bar (top 3.4%, left/right 3.2%): brand glyph (two 4.2px circles joined by a short stroke, the right one outlined with a dot) + "Kinetix Lab" 17.5px/600. Centre: a black 55px pill "More" with a white 43px circle holding a 4-dot icon, then a #F4F5F7 pill group (1px #E4E6EA border) with "Neural Skins" and "Haptic Loops" (15px/500; hover and active go white with a faint shadow). Right: a #F4F5F7 pill with a black 43px circle (diamond icon) and "Modular Arms".
- Footer (bottom 4.8%): left, the eyebrow "Tactile Engineering" (14px/500, #7A7C84) above "Bridging nerve signals and forged titanium / through responsive pressure feedback and / human-scale precision." (17px/400, line-height 1.38). In the centre a 1px x 46px hairline #D2D5DC. On the right, outline pills "Bionics", "Sensors", "Robotics" (14.5px/500, 16px 34px padding, 1px #D4D7DE border; hover gives a #111 border).
- The hands are photographic: warm natural skin on the left; on the right, matte bead-blasted titanium phalanges, a black satin ceramic shell, joint pins, hex screws and a knurled wrist ring. Both are lit by the same soft key from the upper left. Each casts a very soft cool shadow onto the backdrop, offset down and right.

ASSETS
- hand-human.webp 2314x673 and hand-bionic.webp 2330x636 (alpha). Each forearm is cut flush with the image edge it enters from. The metrics, in image px: human tip (2296,148), wrist pivot (1040,160), index knuckle (1660,118); bionic tip (16,209), wrist (1300,238), knuckle (760,165). The asset prompts are below.

HOW IT RENDERS
- Layout unit u = min(vw/1440, vh/900). Hand scale s (image px to CSS px) = max(0.35u, (vw/2 + 56)/2296), so the forearm always leaves the screen. Device-pixel ratio is capped at 2.
- Ring radius R = min(0.30vh, 0.235vw). Its centre is x 50%, y = nav bottom + 0.034vh + R. Measure the second headline line's text width with a Range, add 54u of clearance and place that line just inside the ring: y2 = ringY - clamp(0.94*sqrt(R^2 - w2^2), 0.06R, 0.42R). The first line sits one line-height above. Fingertip height tipY = max(headline bottom + 0.04vh + 194s, ringY + 0.2R), capped so the lowest finger (508s below the tip) stays 24u above the footer. So the headline fills the ring's upper half and the touch happens in its lower half.
- Pass 1, a full-screen fragment shader on white:
  - Aura: a faint Gaussian band around the ring (sigma = 6 x tube half-width, strength 0.07 + 0.07*proximity + 0.10*pulse), plus a soft warm inner light around the contact point.
  - Glass tube: a face-on torus with half-width 10.5u and 0.85px analytic anti-aliasing. Across the tube, u = (r - R)/w, nz = sqrt(1 - u^2) and normal (radialDir*u, nz). Key light (-0.50, -0.70, 0.62): Blinn specular with power 140, plus a power-18 sheen. Fresnel = (1 - nz)^1.6.
  - Thin-film colour: a 4-stop pastel palette (apricot #FFA77D, rose #F6A3E0, lavender #B3A3FF, ice cyan #8FDBFF) indexed by angle/2pi + 0.045t + 0.10*proximity + 0.42(1 - nz) + 0.06 sin(3 angle + 0.7t). The body is white mixed 0.40 + 0.45*Fresnel toward it. The rims use the palette shifted by 0.22 and slightly saturated (no muddy darkening). Overall strength is 0.80 + 0.20*proximity.
  - Click wave: a 1.1px hairline that leaves the ring.
  - Contact field at the fingertips: a halo (sigma 40px, 66px while flashing) blending warm #FF9E80 on the human side into cool #808FFF on the bionic side. An elongated core and a 0.9px flickering spark arc fill the gap, both fading out once the gap passes 22-70px. Two faint ripples (radius 10 to 94px, period 1.8s) travel outward. Add 1/255 dither only on tinted pixels.
- Pass 2, shadows: the same hand meshes sample a mask made at load (the cut-out drawn at 1/4 size with ctx.filter blur(15px) and 44px padding). They are offset (16u, 62u) and multiplied (blend DST_COLOR, ZERO) toward #BDC2D1 at 0.13.
- Pass 3, hands: a 96x24 grid mesh per cut-out with premultiplied, mipmapped textures (8x anisotropy). The vertex shader does 2D skinning in image px:
  - index flex about the knuckle (blend +-34px);
  - a roll squash of 4.5% perpendicular to the wrist-tip axis;
  - wrist bend about the wrist (blend +-90px).
  It then anchors the deformed fingertip at its screen position and rotates the arm about the tip by ang = 0.9 atan(dy/720u), where dy is the tip's offset from tipY, so the arm aims from an off-screen shoulder. The roll also shades the hand +-5% across its axis.

INTERACTION
- The cursor is the magnet. The meeting point is pulled 0.30 of the cursor offset (clamped to +-56u by +-30u). Reach target = 0.28 + 0.72(1 - smoothstep(90u, 560u, distance to the meeting point)). "near" = 1 - smoothstep(50u, 240u, distance) narrows the gap by 32% and brightens the field.
- A click or tap fires a pulse. The gap closes 72% on a flash envelope (tau/0.11)e^(1 - tau/0.11), the index flicks forward, the ring wave runs out and the reach spring gets a +1.4/s kick.
- Nav pills set a reach for 3.5s: Neural Skins 0.55, Haptic Loops 1, Bionics 0.8, Sensors 0.62, Robotics 1, Modular Arms 1. "More" and the brand return to autoplay.
- With no pointer, or 6s without movement, the page loops the demo timeline below.

MOTION
- All springs run at 240Hz: v += ((target - x) w^2 - 2 zeta w v) dt.
  - Reach c: w 7.2, zeta 0.74.
  - Meeting point: w 5.2, zeta 0.86.
  - near: w 6, critically damped.
  - Wrists: target lerp(-0.055, 0, c) + 0.05*velocity(c), so they droop when apart, level at the touch and lift while reaching. Human wrist w 8.5, zeta 0.36 (soft follow-through); bionic wrist w 12.5, zeta 0.55 at 0.85x the target (tight and mechanical).
- Half-gap = 1.6u + softplus(g/2 + (0.31vw - g/2)(1 - c) - 1.6u, 1.4u) with g = 15u. The overshoot nearly touches but never crosses. At rest the tips sit 34u lower (27u for the bionic).
- Micro-hover, which fades in from c 0.72: tips bob 2.4u at 0.62Hz in opposite phase, the gap breathes 1.7u at 0.9Hz and the index flex drifts 0.45Hz. While the hands are apart they breathe 2u at 0.32Hz.
- Ring radius x(1 - 0.018*proximity) + 5u*flash. The click wave fades e^(-3 tau) and travels (1 - e^(-3.2 tau)) x 110u.

RECORDING MODE
- ?capture=1 adds body.is-capture, which shows a 30px black macOS arrow with a white outline.
- window.__ready() turns true after fonts, both textures and the first frame.
- window.__seek(t), 0 to 7.4s, re-simulates the springs from 0 in fixed 1/240 steps (cached per frame), so every frame is a pure function of t.
- Timeline:
  - Reach target easeInOutCubic((t + 0.15)/1.0), so the hands are already moving on frame 0. Near-touch overshoot comes at about 1.35s.
  - The cursor enters from (88%, 106%) at 0.70s, reaches (56.5%, 71.5%) at 1.85s and (45.2%, 51.2%) at 3.20s, pulling the hands. Click at 3.32s.
  - It drifts to (51.5%, 56.5%) and leaves at 5.25s. Retract 5.25-6.25s, then rest.

QUALITY BAR
- 60fps at DPR 2. The hands are sharp at 1:1 on a 2880x1800 capture, with no halos against the ring.
- The headline is never covered. The ring is a crisp glass tube, not a blur.
- Fingertips never overlap. No pills, badges or neon added; the backdrop stays pure white away from the ring.
```

### Asset prompts

#### hand-human.webp (2314×673, WebP with alpha)
The human forearm reaching in from the left. It was generated at 3840×2160 on white, cut out with edges decontaminated against white, cropped to the arm and scaled to 62%. The page skins it as a mesh and anchors it at the index fingertip.

```text
Photorealistic high-end studio photograph of one adult human forearm and hand, shown in pure side view, reaching horizontally from the LEFT edge of the frame toward the RIGHT. The forearm enters from the left edge and is cut cleanly by the left frame edge (no elbow visible). Pose like a classical fresco reach: palm facing down, wrist relaxed and level, the index finger extended toward the right with a very slight natural bend, the middle, ring and little fingers loosely and gracefully curled underneath, thumb relaxed below the index. The index fingertip sits at about 92% of the frame width, vertically near the middle of the frame. The hand and forearm fill the frame width; generous empty space above and below.
Skin: slender, elegant, well-groomed hand of a young adult, natural light-medium skin tone (#E7B99A mid-tones, #C98F6E shadows), real skin texture with fine creases on the knuckles, short clean natural nails, subtle subsurface scattering, no jewellery, no tattoos, no hair on the hand.
Camera: 100 mm lens at hand height, orthographic-feeling, tack-sharp focus across the whole hand and forearm, no depth-of-field blur, no motion blur.
Lighting: large soft key light from the upper left, gentle fill from the right, faint cool rim light along the top edge; neutral daylight 5600 K; soft natural shading, no harsh shadows.
Background: plain flat pure white (#FFFFFF), no floor, no cast shadow, no gradient.
No text, no labels, no logos, no watermark.
Use: cut out and placed on a white web hero at large size, the forearm extending off the left edge of the screen.
```

#### hand-bionic.webp (2330×636, WebP with alpha)
The bionic forearm reaching in from the right. It was generated at 3840×2160 with a transparent background, cropped to the arm and scaled to 62%. It is skinned and anchored the same way as the human hand.

```text
Photorealistic high-end studio product photograph of one premium bionic prosthetic forearm and hand, shown in pure side view, reaching horizontally from the RIGHT edge of the frame toward the LEFT. The forearm enters from the right edge and is cut cleanly by the right frame edge. Pose mirrors a classical fresco reach: palm facing down, wrist level, the index finger extended toward the left with a very slight natural bend, the middle, ring and little fingers loosely curled underneath, thumb relaxed below the index. The index fingertip sits at about 8% of the frame width, vertically near the middle of the frame. Anatomically human proportions, slim and elegant, like a luxury engineering object.
Materials: matte bead-blasted titanium (#9A9DA3 to #C3C6CB) finger segments and knuckle caps with crisp chamfered machined edges; satin black ceramic (#141518) palm shell, back-of-hand plate and forearm sleeve; tiny precision joint axles at every knuckle with polished titanium pins, hairline panel seams, a few micro hex screws, a finely knurled titanium ring at the wrist, subtle brushed graphite (#3A3D42) tendon linkages visible between segments. No glowing parts, no LEDs, no neon, no wires, no exposed circuit boards, no carbon-fibre weave.
Camera: 100 mm lens at hand height, orthographic-feeling, tack-sharp focus across the whole hand and forearm, no depth-of-field blur, no motion blur.
Lighting: large soft key light from the upper left, gentle fill from the right, faint cool rim light along the top edge; neutral daylight 5600 K; long soft highlights on the titanium, soft sheen on the ceramic.
Background: a real transparent (alpha) background, no backdrop, no floor, no shadow.
No text, no labels, no logos, no watermark.
Use: cut out and placed on a white web hero at large size, the forearm extending off the right edge of the screen.
```
