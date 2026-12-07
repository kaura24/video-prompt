---
videomd: 1
name: muds
description: '“muds”. Made with (inferred): AI-generated video 56% (to confirm), 3D render 22%, code / template render 14%, live action 8% (to confirm), still image + pan/zoom 0%'
source:
  file: muds.mp4
  sha256: 27df97850f47e726ec9ce1ce68f5982d7f0eb67aeb14d652a2bd1c8b6e7fac54
  duration: 125.042
  size: 1280x720
  fps: 24.0
  aspect: '16:9'
shots: 26
lang: en
made_mix:
  ai_video: 0.5608
  cg_3d: 0.2203
  code_render: 0.1363
  live_action: 0.08
  still_motion: 0.0027
confidence: 0.458
readers:
- tools
open_questions: 29
generator:
  name: rea-video
  version: 0.1.0
---

# muds.mp4

**Verdict** (inferred): Mixed production: live action or AI, to confirm 64% + 3D render 22% + code / template render 14% + still image + pan/zoom 0%; overlays: static graphics (composited in code / an editor); real material used: live footage (whether it is filmed at all, and own footage or a film / drama clip, confirm by looking) (10.0s); audio: music 149.8BPM (to confirm, leaning stock library music) + 2 possible sound effects (unconfirmed signal candidates)
**Made with** (inferred, by duration): AI-generated video 56% (to confirm), 3D render 22%, code / template render 14%, live action 8% (to confirm), still image + pan/zoom 0%
**Remake**: 7 3D render shots + 13 AI video shots → 13 generation units, 13 MiniMax H3 / H3 Max calls; live action 2 shots → 2 scenes, 2 camera setups; code render / screen capture 3 shots → 1 code project (2 parts); still-image move / static frame 1 shot → rebuilt locally
**Real material to collect**: 2 shots (8% of the duration), list in `video/remake.md`

## Next steps

- No VLM ran: if you can see images, review first: `rea-video review <this dir>` → fill `review_answers.json` → `rea-video apply-review <this dir>`
- Remake: Capsule Cinema does the generation, assembly and checks. `rea-video remake <this dir>` hands over to it, does what can be done automatically and keeps the original elsewhere; `remake/status.md` says per shot what is left. Add incoming clips to `remake/mine.json` and run it again
- Code-rendered shots are best rebuilt in code by a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series), optionally on HyperFrames or Remotion, from the rhythm and key frames in `video/rhythm.md`; `rea-video code-remake <this dir>` only makes a quick draft for particles / data-visualisation pictures
- AI shots: prompts are in the generation units of `video/remake.md`; for automatic generation use Capsule Cinema: `scripts/remake_reference.py prepare <this dir>`, then `run <jobs.json> --dry-run` (paid: ask the user first)

## Open questions

- The VLM did not run (No VLM; live action / AI / 3D are told apart from pixel statistics only, so confidence is limited. An agent that can see images: run rea-vi…
- Shot #1 (0.0–2.4s): 3D render at only 42% confidence, runner-up code / template render
- Shot #2 (2.4–13.2s): AI or live action, to confirm: only a sharpness rhythm, no duplicate frames (re-encodes leave it too) and no AIGC label, needs an image rea…
- Shot #3 (13.2–21.8s): 3D render at only 36% confidence, runner-up AI-generated video
- Shot #4 (21.8–26.8s): 3D render at only 45% confidence, runner-up AI-generated video
- Shot #5 (26.8–28.7s): AI or live action, to confirm: only a sharpness rhythm, no duplicate frames (re-encodes leave it too) and no AIGC label, needs an image re…
- Shot #6 (28.7–32.5s): 3D render at only 46% confidence, runner-up AI-generated video
- Shot #7 (32.5–36.0s): AI or live action, to confirm: only a sharpness rhythm, no duplicate frames (re-encodes leave it too) and no AIGC label, needs an image re…
- 21 more, see the `flag` lines in `video/timeline.md`

## Map

Read this page first; for detail, open only the file you need. Each line is `path | ~tokens | what is in it · when to read it`; paths are relative to this directory.

```videomd-map
video/timeline.md | 1514 | Timeline: one line per shot · what a stretch says, which shots need review, how a shot was made
video/content.md | 87 | Content and structure · what it says, the narrative line, structure, the script
video/cast.md | 49 | Cast, scenes and props · reference images for characters, first-frame prompts
video/sound.md | 548 | Sound · voice, music, sound effects, beats and sources
video/rhythm.md | 1459 | Rhythm and key frames · when cuts and transitions happen, shot lengths, the change curve, key frames of each shot
video/look.md | 644 | Camera, lighting and editing · for filmed shots: framing, camera, lighting, kit
video/remake.md | 7547 | Remake plan · generation units, shoots, code builds, real material to collect, acting and emotion
video/shots/*.md | 562 | Per-shot detail, tokens per file on average · checking one shot: what is seen, the inference and its basis, prompts, frames
breakdown.json | 74886 | Full raw data · for programs; a model rarely needs it
shots/ | - | contact sheet, first and last frame of each shot · checking by eye
storyboard.jpg | - | storyboard of the whole video · the whole video at a glance
stems/ | - | voice, music and effects stems · listening, remaking the sound
sfx/ | - | a clip of each sound effect · finding matching effects
frames/ | - | picture scenes: full-size frames, the drawn layer cut out and sampled, measurements · remaking rendered pictures
audio.png | - | waveform and beat chart · seeing the rhythm
```

## How to read

- One shot per line: `#<n> start-end (s) | key value | …`. A key ending in `~` is the tools' inference; keys without it are visible on screen or measured directly.
- `story` job in the story and the point · `seen` what is on screen · `act` acting (emotion, strength, face) · `camera` camera move · `overlay` overlays · `made~` how it was made (inferred) · `material~` where the material came from (inferred) · `remake` remake route · `flag` needs a second look
- Full detail for a shot is in `video/shots/<n>.md` (e.g. `video/shots/07.md`).
- What is “seen” can be checked against the frames; what is “inferred” is the tools' and image readers' judgement, with the basis in each shot file. When they disagree, trust the frames.
