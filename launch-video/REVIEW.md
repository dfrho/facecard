# REVIEW: The Badge

40.4 s, 1920×1080, 30 fps. The only sound is Alex's voice in the payoff (26.9–34.2 s). Rendered to `renders/facecard-the-badge.mp4` (H.264, 30 fps, AAC stereo, 7.5 MB, delivery quality). Measured in the render: 40.4 s and 1212 frames; voice present from 27.02 to 34.14 s and silent elsewhere; −13.6 LUFS integrated (the mono voice played on both channels), peak −2.3 dBFS. Frames pulled from the MP4 at 14 points match the preview.

## Creative calls
- **Storyline:** The Badge (A), as chosen. Not built: Rewind (B) and The Card That Talks (C). Both are in STORYLINES.md.
- **Product screens:** every screen is FaceCard's real UI, rebuilt at 2–2.6× from the app's own Tailwind values, labels and states.
  - **Real states shown:** the spinner text, Next disabled until there's a video, "Record Again", and the QR Code card's copy.
  - **Checked against:** real screenshots of Steps 3, 4 and 5 taken with Alex's data. Step 1 needs a sign-in, so it was rebuilt from `expanded-profile-form.tsx` without a screenshot. The header shows the signed-in state without an avatar.
- **Skipped:**
  - Step 2 (Interests): the Step 1 → Step 3 jump is honest about it, because the step label changes.
  - Loom's recorder panel: the film cuts from "Record Video" to the finished take.
- **The QR code** is made with the app's own `qrcode` library and settings (margin 4, level M, #181513 on white). It encodes **https://facecard-amber.vercel.app/**, so a viewer who scans the screen lands on the live site.
- **The link field** shows an illustrative Loom link (`video-link` variable). When the real take arrives:
  1. Put its Loom link in `video-link`.
  2. Regenerate `assets/images/qr.svg` from that link, so the film shows exactly what FaceCard would produce.
- **Fonts:** Fraunces and DM Sans, copied from the app's own built font files (Latin subsets).
- **Alex is gender-neutral on screen.** The home page photo is not used anywhere, so whoever records the take can be Alex.
- **Alex's take is voice only.** The person who recorded it didn't want their face in the film. The take shows Alex's initials (AR), name and title, and the recording's own waveform, which fills teal as the voice plays. Step 4's recorder box shows the same card.
  - **The audio:** `source/alex-take-full-read.m4a` is the full 62-second read of the script. `assets/audio/alex-take.wav` (7.3 s) is cut from it: "Hi, I'm Alex Rivera, a product designer." (0.40–3.00 s), the ask (41.72–45.36 s) and "I'd love to connect." (54.70–55.85 s), joined with 40 ms crossfades in room tone, high-passed at 70 Hz, +6 dB through a limiter. Measured: −16.6 LUFS, peak −2.3 dBFS.
  - **Noise reduction:** the read had a steady room hum (fan or air-conditioner, mostly under 1 kHz, peaks near 300 and 900 Hz) about 26 dB under the voice. ffmpeg's FFT denoiser learned it from 1 s of silence at the end of the read (60.45–61.45 s) and removed it from the whole read before the cut (`afftdn=nr=24:nf=-44:rf=-70:gs=8`). Pauses dropped 14–20 dB; the speech level moved by 0.1 dB or less. The version without noise reduction is kept in `source/alex-take-before-denoise.wav`.
  - **The cut points** came from the pauses in the read matched against the script, not from a transcript: no speech-to-text model is installed on this Mac. Listen to confirm the words match the captions.
  - **The trade-off:** FaceCard records video, and the film's take has no face. A camera-on take from someone willing to appear would be stronger.

## What was measured
- `check`: 0 errors (re-run after the voice went in).
- `snapshot --review`: beat sheet, 7 seams and phone sheet, plus spot frames at 5.75, 6.45, 9.4–12.3, 14.4–17.65, 25.6–26.7, 35.6, 36.65 and 38.6–39.75 s.
- Fixed after the first look:
  - Alex's card was showing over her badge in the hook; the table now clips it.
  - Step 4 button labels were 25 px; that scene is now at 2×.
  - Step 1's typed ask was unreadable at phone width; it is now pushed to 2.6×.
  - Step 3's box was taller than its text and the push was off-centre.
  - The empty-recorder text overlapped the take's label.
  - The captions and the Step 5 hold were too short to read.
  - The end-card button was small.
- **Not checked by anyone:** the sound and the motion at full speed. The voice was measured (loudness, peak, where the speech sits), not heard, and I looked at stills and seam strips, not a playback.

## Warnings kept on purpose
- **No music:** there's no music source without a HeyGen sign-in, so the film is silent apart from Alex's voice. Send a track you have rights to and I'll lay a bed under it (warm, about 100 bpm, dropping out when the reply is cut off and ducking under the voice), with clicks on the real button presses.
- **`nested_media_start_basis_ambiguous`:** the voice's `data-start="2.3"` is local to the payoff scene, as intended.
- **`line_unread` (26):** all of these are the product's own interface text (headings, help text, script paragraphs) seen in passing while the flow runs fast. The story lines are held long enough: the dialogue, the title, the typed ask, the ask paragraph, the captions and the claim.
- **`data-hold`** on the ask caption: it holds still for 3.7 s while the voice says it.

## Weakest shots, and what I'd change with more time
1. **The payoff's take has no face.** It's the film's biggest moment, and it's a voice over initials. If someone agrees to appear, swap a camera-on take into `payoff.html` and `step4.html` as `<video data-has-audio="true">` and retime the three captions.
2. **The phone is a plain dark slab rising from the bottom.** It reads as a phone, but a hand or a slight tilt would sell "someone scanning".
3. **The badge carries no event detail.** It reads as a badge through the lanyard and clip alone.
4. **The reveal title sits in the upper half** with the lower half empty.
