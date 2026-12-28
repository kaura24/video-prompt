---
videomd: 1
name: source
description: 'A slide generator demo moves from a single request to an editable deck, then repeats the demonstration at larger scale. Made with (inferred): code / template render 39%, 3D render 35%, screen recording / screenshot 13%, AI-generated video 9% (to confirm), live action 2% (to confirm), still image + pan/zoom 2%'
source:
  file: source.mp4
  sha256: ccbd34273731abf540fe35ffa3cadf74730d2d08dfd27914ea24af3935a38147
  duration: 38.6
  size: 720x1280
  fps: 30.0
  aspect: '9:16'
shots: 24
lang: en
made_mix:
  code_render: 0.3877
  cg_3d: 0.3506
  screen_capture: 0.1339
  ai_video: 0.0889
  live_action: 0.0216
  still_motion: 0.0173
confidence: 0.642
readers:
- tools
- agent
open_questions: 17
generator:
  name: rea-video
  version: 0.1.0
---

# source.mp4

**Verdict** (inferred): Mixed production: code / template render 39% + 3D render 35% + screen recording / screenshot 13% + AI-generated video 9% + live action 2% + still image + pan/zoom 2%; overlays: static graphics (composited in code / an editor); real material used: screen recording (5.2s), live footage (0.8s); audio: music 139.7BPM (to confirm, leaning stock library music) + 3 possible sound effects (unconfirmed signal candidates)
**What it says**: A slide generator demo moves from a single request to an editable deck, then repeats the demonstration at larger scale.
**Made with** (inferred, by duration): code / template render 39%, 3D render 35%, screen recording / screenshot 13%, AI-generated video 9% (to confirm), live action 2% (to confirm), still image + pan/zoom 2%
**Remake**: 2 AI video shots + 11 3D render shots → 4 generation units, 4 MiniMax H3 / H3 Max calls; live action 1 shot → 1 scene, 1 camera setup; code render / screen capture 9 shots → 1 code project (5 parts); still-image move / static frame 1 shot → rebuilt locally
**Real material to collect**: 3 shots (16% of the duration), list in `video/remake.md`

## Next steps

- Remake: Capsule Cinema does the generation, assembly and checks. `rea-video remake <this dir>` hands over to it, does what can be done automatically and keeps the original elsewhere; `remake/status.md` says per shot what is left. Add incoming clips to `remake/mine.json` and run it again
- Code-rendered shots are best rebuilt in code by a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series), optionally on HyperFrames or Remotion, from the rhythm and key frames in `video/rhythm.md`; `rea-video code-remake <this dir>` only makes a quick draft for particles / data-visualisation pictures
- AI shots: prompts are in the generation units of `video/remake.md`; for automatic generation use Capsule Cinema: `scripts/remake_reference.py prepare <this dir>`, then `run <jobs.json> --dry-run` (paid: ask the user first)

## Open questions

- Shot #1 (0.0–1.3s): Tools say AI-generated video, the image review says static hold; on the AI / live-action axis the fusion follows the tools (eval-calibrated)…
- Shot #2 (1.3–2.1s): Tools say live action, the image review says still image + pan/zoom; on the AI / live-action axis the fusion follows the tools (eval-calibra…
- Shot #6 (5.2–9.3s): code / template render at only 51% confidence, runner-up 3D render
- Shot #7 (9.3–10.6s): 3D render at only 50% confidence, runner-up code / template render
- Shot #8 (10.6–12.7s): 3D render at only 52% confidence, runner-up AI-generated video
- Shot #10 (14.4–15.0s): code / template render at only 60% confidence, runner-up 3D render
- Shot #11 (15.0–15.6s): 3D render at only 51% confidence, runner-up code / template render
- Shot #13 (16.3–17.1s): 3D render at only 58% confidence, runner-up code / template render
- 9 more, see the `flag` lines in `video/timeline.md`

## Map

Read this page first; for detail, open only the file you need. Each line is `path | ~tokens | what is in it · when to read it`; paths are relative to this directory.

```videomd-map
video/timeline.md | 1558 | Timeline: one line per shot · what a stretch says, which shots need review, how a shot was made
video/content.md | 87 | Content and structure · what it says, the narrative line, structure, the script
video/cast.md | 32 | Cast, scenes and props · reference images for characters, first-frame prompts
video/sound.md | 546 | Sound · voice, music, sound effects, beats and sources
video/rhythm.md | 815 | Rhythm and key frames · when cuts and transitions happen, shot lengths, the change curve, key frames of each shot
video/look.md | 697 | Camera, lighting and editing · for filmed shots: framing, camera, lighting, kit
video/remake.md | 7516 | Remake plan · generation units, shoots, code builds, real material to collect, acting and emotion
video/shots/*.md | 462 | Per-shot detail, tokens per file on average · checking one shot: what is seen, the inference and its basis, prompts, frames
breakdown.json | 79160 | Full raw data · for programs; a model rarely needs it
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
