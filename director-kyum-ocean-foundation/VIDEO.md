---
videomd: 1
name: ocean-film
description: 'A Korea Ocean Foundation branding film. Six people answer the same question - what do you wish from the sea? - in surreal ocean-themed rooms, then a young girl''s interview morphs into a sailboat, a gr Made with (inferred): AI-generated video 94%, code / template render 6%'
source:
  file: ocean-film.mp4
  sha256: 0817e8afd318df6374eeae965fab4b12a47d302cf44466ba11888491625121c5
  duration: 30.964
  size: 1280x720
  fps: 29.97
  aspect: '16:9'
shots: 11
lang: en
made_mix:
  ai_video: 0.945
  code_render: 0.055
confidence: 0.785
readers:
- tools
- agent
- human
open_questions: 2
generator:
  name: rea-video
  version: 0.1.0
---

# ocean-film.mp4

**Verdict** (inferred): Mixed production: AI-generated video 95% + code / template render 5% (60% of the duration carries film / TV hints (letterbox layout), possibly a film recap or compilation, to confirm by looking); overlays: static graphics (composited in code / an editor); audio: voice + 9 possible sound effects (unconfirmed signal candidates)
**What it says**: A Korea Ocean Foundation branding film. Six people answer the same question - what do you wish from the sea? - in surreal ocean-themed rooms, then a young girl's interview morphs into a sailboat, a gr
**Made with** (inferred, by duration): AI-generated video 94%, code / template render 6%
**Remake**: 10 AI video shots → 4 generation units, 4 MiniMax H3 / H3 Max calls; code render / screen capture 1 shot → 1 code project

## Next steps

- Remake: Capsule Cinema does the generation, assembly and checks. `rea-video remake <this dir>` hands over to it, does what can be done automatically and keeps the original elsewhere; `remake/status.md` says per shot what is left. Add incoming clips to `remake/mine.json` and run it again
- Code-rendered shots are best rebuilt in code by a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series), optionally on HyperFrames or Remotion, from the rhythm and key frames in `video/rhythm.md`; `rea-video code-remake <this dir>` only makes a quick draft for particles / data-visualisation pictures
- AI shots: prompts are in the generation units of `video/remake.md`; for automatic generation use Capsule Cinema: `scripts/remake_reference.py prepare <this dir>`, then `run <jobs.json> --dry-run` (paid: ask the user first)

## Open questions

- Shot #10 (26.5–29.3s): AI-generated video at only 58% confidence, runner-up code / template render
- No AI listened to the soundtrack (the review covered the picture only): real voice versus TTS is inferred from the waveform; the effects were picked off the mix…

## Map

Read this page first; for detail, open only the file you need. Each line is `path | ~tokens | what is in it · when to read it`; paths are relative to this directory.

```videomd-map
video/timeline.md | 824 | Timeline: one line per shot · what a stretch says, which shots need review, how a shot was made
video/content.md | 87 | Content and structure · what it says, the narrative line, structure, the script
video/cast.md | 526 | Cast, scenes and props · reference images for characters, first-frame prompts
video/sound.md | 387 | Sound · voice, music, sound effects, beats and sources
video/rhythm.md | 419 | Rhythm and key frames · when cuts and transitions happen, shot lengths, the change curve, key frames of each shot
video/remake.md | 4246 | Remake plan · generation units, shoots, code builds, real material to collect, acting and emotion
video/shots/*.md | 633 | Per-shot detail, tokens per file on average · checking one shot: what is seen, the inference and its basis, prompts, frames
breakdown.json | 42692 | Full raw data · for programs; a model rarely needs it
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
