# SPEC: The Badge

GOAL:    A viewer who has had a pitch cut off at a meetup thinks "I could put my whole ask on my badge," and clicks Get Started for Free.
OUTPUT:  HyperFrames, 1920 x 1080, 30 fps.
TIME:    40.4 s x 30 = 1212 frames (as built). No music (no catalog without a HeyGen sign-in); the only sound is Alex's voice in the payoff, so pacing follows the reads, not a beat grid.

LOOK:
- Brand palette, quoted from src/app/globals.css: ground #faf8f5, ink #191615, card #f2eee9, muted #e7e2da, muted ink #70645c, border #dad3c8, teal #25777e. On the dark jacket, teal is lifted to the brand's dark-mode primary hsl(185 55% 42%) = #30a1ab.
- Teal is rationed to three places: Alex's ask (its words in the meetup reply and the payoff caption), the product's own teal buttons, and the end card.
- Type: Fraunces 600 italic for display, from the app's own files (assets/fonts). Titles are 112–132 px (10–12% of height) with -1% tracking; dialogue is 56 px. DM Sans 400/500 is the body face; UI is rebuilt at 2x its CSS size (text-sm 14 px becomes 28 px, base 16 px becomes 32 px).
- Medium 1, the meetup: Alex's dark jacket, #23201d with a twill weave (2 px diagonal lines of #2b2825 at 45 deg, 6 px apart). A teal #25777e lanyard. The badge is matte card stock #fbfaf7 with an 18 px radius and a contact shadow of 0 24px 48px rgba(0,0,0,.45). The paper business cards are #fbfaf7 at 3.5:2 with a 0 10px 22px rgba(0,0,0,.35) shadow.
- Medium 2, the app: the real FaceCard screens rebuilt at 2x on #faf8f5, with real labels, real Alex data and real states (spinner text, a disabled Next button, "Record Again"). No 3D tilt, no floating window.
- Medium 3, the phone: a #191615 body with a 64 px radius and a 14 px bezel, rising from the bottom edge as if held.
- Depth: shadows only. No grain, no vignette, no glow.

OBJECTS:
- **Name badge:** portrait 560 x 760, a punched slot at the top, "Alex Rivera" in Fraunces 600 at 84 px, "Product Designer" in DM Sans 500 at 38 px, and a blank lower half where the QR code lands later.
- **Lanyard:** a 72 px teal ribbon from the top edge into a metal clip (#b9b4ac with a 2 px darker edge).
- **Stack of cards:** 7 cards with fictional names, rotated -9 to +11 deg, plus Alex's card on top.
- **Cursor:** macOS-style arrow, 56 px tall (5% of the height), #191615 fill with a 3 px #ffffff stroke.
- **Phone:** 520 x 1040 (it fills most of the frame height when raised).
- **Alex's take (voice only):** #191615 frame, a teal "AR" initials circle with "Alex Rivera" (Fraunces 600) and "Product Designer", and the recording's own waveform (100 bars) that fills teal as the voice plays. No face on camera, at the recorder's request.

MOTION:
- **Eases:** arrivals expo.out 0.5–0.7 s; camera moves power2.inOut 0.45–0.6 s; exits and zoom-throughs power3.in at 0.6x of their entrance; a UI page arriving after a click scales 1.06 → 1 over 0.45 s with expo.out.
- **Springs:** for objects landing (a card, the QR code, the badge) only, back.out(1.4), roughly damping 0.6. Never on UI or text.
- **Typing:** 36 characters a second, one span per character.
- **Titles:** per word, blur 6 px → 0 and opacity 0 → 1 in 0.13 s, 0.07 s apart, with no translate. Exits blur out over 0.2 s.
- **Cursor:** enters from off-screen; moves 0.45 s on power2.inOut; a click is scale 1 → 0.86 → 1 over 0.16 s, and the thing it clicks changes on the same frame.

SHOTS (global seconds):
| Shot | Frames | Hero move | What the viewer reads | Hand-off |
| --- | --- | --- | --- | --- |
| 1 Hook | 0–84 (0–2.8 s) | Badge and lanyard already in place at frame 0, left third. Stranger's line types in on the right 0.25–1.05; Alex's reply types 1.30–2.70 and breaks off. | "So what are you looking for?" then "Right now I'm looking for a design lead ro—" (ask words in #30a1ab) | The reply is cut off. |
| 2 Tension | 84–210 (2.8–7.0 s) | 2.8: the stranger's second line blurs in whole. 4.5–5.1: the camera tilts down 1080 px to a table. 5.1–5.7: Alex's card drops onto the stack and lands with a spring. 6.3–7.0: the camera pushes into the card's blank right half, which grows past the frame (object becomes the world). | "Sorry, the talk's starting. Got a card?" (held 2.8–4.9) | The card's cream becomes the ground of shot 3. |
| 3 Reveal | 210–288 (7.0–9.6 s) | Title per word at 7.05, subline at 7.6. | "AI video business cards" / "for professionals who network" (held to 9.25) | Blur-out 9.25–9.45, then a cut. |
| 4 Answer | 288–420 (9.6–14.0 s) | Step 1 page arrives (Step 1 of 5, Create Your Profile, the Your Ask section). 10.0–10.5: camera pans to the primaryAsk field while the cursor enters. 10.65: click (teal focus ring). 10.75–12.45: types "I'm looking for a design lead role at a climate tech startup." 13.0–13.4: pan to "Next: Interests & Skills"; click at 13.75. | The question label and Alex's answer | Click rebound: cut to Step 3. |
| 5 Write | 420–564 (14.0–18.8 s) | Step 3 arrives showing the real spinner and "Generating your personalized script..." 15.0: script paragraphs blur in 0.1 s apart. 15.6–16.2: push 1 → 1.3 onto the last two paragraphs. 17.9–18.3: pull to the button row; click "Next: Generate Video" at 18.55. | "Right now, I'm looking for a design lead role at a climate tech startup." (16.2–17.9) | Click rebound: cut. |
| 6 Record | 564–651 (18.8–21.7 s) | Step 4 arrives (script left, recorder right). Click "Record Video" at 19.55; the recorder box opens on the take with an iris from the button; the label becomes "Record Again" and "Next: Share Your Card" turns from #92b8bb to #25777e. Click Next at 21.45. | "Record Your Video" | Click rebound: cut. |
| 7 Share | 651–768 (21.7–25.6 s) | Step 5 arrives: link field and Copy, then the QR Code card; the QR wipes top to bottom 22.1–22.6. 22.8–23.3: push to the QR card. 24.6–25.2: everything but the QR code blurs out, leaving the QR alone on #faf8f5. | "Scanning it opens your video. Add it to slides, name badges or a printed card." (23.3–24.6) | The QR code alone on cream is the seam. |
| 8 Payoff | 768–1068 (25.6–35.6 s) | 25.6–26.5: the jacket and badge build around the QR (colour flood) and the QR lands on the badge's blank half (carry across, spring). 26.8–27.4: phone rises from bottom right, its screen a camera view of the QR. 27.6–28.0: zoom through the phone screen into the full-frame take. 28.0–33.4: the take plays. 33.4–33.9: the take shrinks back into the phone. Claim title lands at 33.95 on the right. | Captions: "Hi, I'm Alex Rivera, a product designer." (28.1–29.5); "Right now, I'm looking for a design lead role at a climate tech startup." (29.6–32.3, ask words teal); "…I'd love to connect." (32.3–33.4); then "Make your introduction unforgettable" with "unforgettable" in teal (33.95–35.6) | — |
| 9 End card | 1068–1170 (35.6–39.0 s) | Colour flood to teal #25777e in 0.4 s; the "FaceCard" wordmark wipes in left to right over 0.5 s (Fraunces 600 italic, #faf8f5, 150 px, about 26% of the frame width); the "Get Started for Free" button rises 0.3 s later (#faf8f5 fill, teal text, the home page's CTA); cursor enters and clicks it at 37.4; "facecard-amber.vercel.app" below. Held to 39.0. | "FaceCard", "Get Started for Free", the address | — |

AS BUILT (global seconds; the shot table above was the plan):
| Scene | Time | Notes |
| --- | --- | --- |
| meetup | 0–6.7 | Card lands at 5.7; push into the card 6.0–6.7. |
| reveal | 6.7–8.9 | |
| step1 | 8.9–13.3 | Ask field at 2.6x so the typing reads on a phone. Click Next at 13.05. |
| step3 | 13.3–17.7 | Script at 14.0; ask paragraph held 14.85–16.7 at 2.4x. |
| step4 | 17.7–20.6 | At 2x. |
| step5 | 20.6–24.6 | QR card held 22.2–23.9. |
| payoff | 24.6–37.2 | Voice 26.9–34.21 (lines at 27.04, 29.64, 33.24); captions 27.02 / 29.5 / 33.18; claim at 35.3; flood into teal 36.8. |
| endcard | 37.2–40.4 | Click at 39.15. |

TRANSITIONS (5 kinds):
- Object becomes the world (card → reveal).
- Click-rebound cut (between steps, 1.06 → 1).
- Carry across (QR → badge).
- Zoom through (phone → take).
- Colour flood (claim → end card).

BANNED:
- The FaceCard wordmark before the end card, except inside the product's own header.
- Mono caps labels and "01/02" numbering outside the product's own "Step N of 5".
- Pill chips.
- A dark void with small things floating in it: the jacket is a fabric, and the badge fills 70% of the height.
- Glow, particles and gradients.
- A highlight drawn inside product UI, which would imply a feature.
- Loom's own recorder panel and the share page's placeholder social and embed buttons.
- The "15–30 second" claim.
- Every element fading up.
- Text that moves while it is being read.
- A slow creeping scale on held frames.
- The home page photo of Alex, if the take is someone else.

QA frames:
| Frame | Must show |
| --- | --- |
| 0.0 | The badge and lanyard, readable. |
| 2.6 | The reply mid-type, with the ask words teal. |
| 5.8 | The card landed on the stack. |
| 8.5 | The reveal title. |
| 12.6 | The full ask typed into the real field. |
| 17.0 | The ask paragraph in the script. |
| 20.5 | The take in the recorder and "Record Again". |
| 23.8 | The QR card and its text. |
| 26.6 | The QR code on the badge. |
| 30.5 | The ask caption, with the waveform part-filled. |
| 35.5 | The claim. |
| 38.9 | The end card. |
