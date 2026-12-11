# ateez-bad — ATEEZ 'BAD' Official MV (GOLDEN HOUR : Part.5)

- **Source:** https://youtu.be/-q_S27LbNKU
- **Author:** KQ ENTERTAINMENT, posted 2026-06-26
- **Video:** 1440×1080, 23.976fps, 225.0s, 4:3, AV1 + Opus, 39,043,622 bytes
- **Views:** 126.7M, likes 1.5M (at time of analysis, 2026-12-11)
- **Analysis:** rea-video 0.1.0, deterministic decompose, VLM off, frame review by eye. See `VIDEO.md` and `report.html`.
- **Verdict:** 168 detector shots. A live-action filmed MV — no shot can be positively assigned to AI-generated video.
  - Live action: 166 shots (219.2s, 97.4%)
  - Graphic title/end cards: 2 shots (5.8s, 2.6%)
  - Mix by duration: live action 97%, graphic cards 3%
- **Detector note:** the detector labelled 70% of the duration AI video at 30–60% confidence (live action always the runner-up, overall confidence 0.473). Every one of those labels was overturned on direct frame review: the same eight performers reappear with consistent faces, costumes and sets, group choreography is physically coherent, and the props (hand-painted FREE HER! / BAD signs, newspaper, TV set, vintage car) are real objects on real sets. The only VFX on filmed footage is the red-eye effect (shot 118) and the heavy backlight/bloom in the doorway shots.

## What it says

A woman is put on trial for being "so bad"; the group stages a noisy courtroom protest to free her ("FREE HER!", "She is so bad!"), intercut with ballroom and street dance, a wedding, a vintage car, a diner and a blue room. The end card names the release: ATEEZ 14th mini album, GOLDEN HOUR : Part.5.

## How to remake it

- **Live action (166 shots):** reshoot, do not generate. Sets: ornate pink ballroom, street, diner, courtroom, blue room, vintage car. 8 performers in matching white suits and colourful retro outfits, plus extras for the courtroom crowd and the wedding. Keep the 1.34s average cut and the 44.8 cuts/min rhythm; camera is mostly a smooth gimbal move with pull-outs.
- **Graphic cards (shots 162, 168):** rebuild the BAD title card (red gothic type on black) and the ATEEZ end card as vector graphics in the edit, do not generate them.
- **Signs and props:** hand-paint the FREE HER! / BAD / She is so bad! signs on cardboard; the newspaper, TV set and vintage car are real props.
- **Audio:** original song "BAD" (vocals + music). No transcription was performed (ASR not installed). BPM unconfirmed (detector estimate 123).

See `prompts.md` for the sequence-by-sequence generation prompts (AI stand-ins for the live-action shots, for style reference only).
