# How this video was made: richmedia.mp4

**In one line**: A winter village on a turntable cycles through one train lap.
**How it was made**: Mixed production: live action or AI, to confirm 100%

- 0:19 · horizontal 16:9 · 1 shots, 20.0s each on average
- Confidence 52%, based on: tool measurements + AI assistant reviewed 1 shots
- ⚠️ 4 points are uncertain, see “Open questions”

![storyboard](storyboard.jpg)

# Part one · Breakdown: how this video is built

## What makes it work

- **The hook**: The record grooves double as a railway around a miniature town.
- At 2 s the train passes the left cottages as their windows glow.
- Near 10 s the train is at the back and the foreground cottages glow together.
- By 19.9 s the train has returned to the front and the village is dim again.

## Production pipeline at a glance

| Stage | What this video uses | Remake approach |
|---|---|---|
| **Base picture** | AI-generated video 1 shot (100%), to confirm | AI in 2 generations |
| **Packaging** | graphic | export `packaging/timeline.json` for timeline alignment |
| **Sound** | voice, music (172 BPM, AI-generated music), 3 sound effects | music: find a track with the same tempo and mood; effects: add from a library at the listed times |

## Content and structure

- The narrative line below comes from reading each shot; the lines were not transcribed separately, subtitle text is under “Packaging layer”

**Narrative line**

Keep this line in a remake: same order, same job at each step, with the point refilled from your own cases, numbers and material, so it is more than a change of subject.

| Time | Shots | Job | What it says |
|---|---|---|---|
| 0.0–20.0s | #1 | set the mood | The passing train turns a quiet winter night into a wave of warm light and back. |

## Shot list

| # | Frame | Time | What it says | Picture | Camera |
|---|---|---|---|---|---|
| 1 | ![#1](shots/shot_001_first.jpg) | 0:00.0 · 20.0s | set the mood: The passing train turns a quiet winter night i… | Locked oblique view of a snowy miniature village at the cent… | static |

## Cast, scenes and props

- No cast extracted this time (needs AI image reading)

## Sound

**Voice**

- male-leaning; sung
- Source: to confirm
- Remake: capsule-cinema DoubaoTTSTool / UniversalTTSTool (or a MiniMax cloned voice); use duration-controlled TTS when it must fit the original time window; follow each line's delivery in the script, add tone tags only on the lines where the emotion turns, and write lines the way they are spoken (pauses, fillers), not as written copy

**Music**

- Tempo: 172 BPM; F major; ending: ends before the video
- Source: AI-generated music
- Remake: The original track leans AI-generated: regenerate with Suno or similar (capsule-cinema UniversalMusicGenerationTool) matching style / BPM / key; for an MV, rewrite the lyrics for the new content too

**Sound effects** (3)

| Time | Listen | Type | Description | On screen |
|---|---|---|---|---|
| 14.13s | local only | pop | — | — |
| 14.84s | local only | pop | — | — |
| 19.78s | local only | pop | — | — |

- Remake: take a similar effect from your editor's library and place it at that time

<details class="ref"><summary>Sound measurements and evidence</summary>

![audio](audio.png)

- Loudness -17.0 dBFS, peak -3.8 dBFS
- Voice on 20% of the duration, pitch about 148.0Hz
- Voice source: to confirm (TTS voice-over 43%, human recording 43%, native dialogue from the AI video model 14%)
- tempo may also be 86.1/344.5 BPM; music on 95% of the duration (0.0–18.97s); section changes at 12.0s
- Music source: AI-generated music (AI-generated music 45%, well-known song 30%, stock library music 25%)
  - Music runs wall-to-wall and the voice is sung (sustained-pitch ratio 0.79): looks like a song with vocals / music video, so an AI song is likely (no VLM; music-video prior, down-weighted)
  - How to confirm: Check the music tag on the original Douyin / Xiaohongshu / TikTok post: a song title → existing track; "original sound - @creator" → uploaded by the creator (for music videos, usually an AI song)
  - How to confirm: Run it through Shazam / ACRCloud or another song-ID service: a hit means an existing song
- Effects source: added in post from an SFX library / editor (added in post from an SFX library / editor 57%, generated with the picture by the video model (native audio) 29%, location sound 14%)

</details>

## Open questions

- Shot #1 (0.0–20.0s): Tools say AI-generated video, the image review says 3D render; on the AI / live-action axis the fusion follows the tools (eval-calibrated): check the frames to see whether the review's evidence is really visible
- No AI listened to the soundtrack (the review covered the picture only): real voice versus TTS is inferred from the waveform; the effects were picked off the mix where the sound jumps, so plosives and drum hits can be counted too. Play the stems and each effect under “Sound” to check
- music source to confirm: most likely AI-generated music (45%); how to check is under “Sound”
- voice source to confirm: most likely TTS voice-over (43%); how to check is under “Sound”

# Part two · Remake plan

Planned for **MiniMax H3 / H3 Max**: ≤15 s per call, several shots per call, takes reference video (3 clips, ≤15 s in all), ≤9 reference images, first / last frame, native sound. Name another model and the split, lengths and prompts are redone for it.

## Remake it yourself: do it in this order

Copy the method and the rhythm, not the pictures: keep what each part does and fill it with your own content and material.

This is a AI music video. Do the steps in this order; the detail for each is in the matching subsection below.

1. **Music**: find a track at the same tempo and mood (source: AI-generated music (leaning, to confirm), about 172 BPM, F major)
2. **Write the content**: write yours in the same 1 steps as the original (narrative line under “Content and structure”)
3. **Generate**: 2 calls (20 s), several shots each. Each shot gets one source frame for composition (subtitles erased, in `remake/refs/`), the swapped-in people, animals and products get reference images, and the prompt lists the shots in order
4. **Adapt the prompts to your model**: each unit's draft is already laid out in MiniMax H3 / H3 Max's shot, tag and audio format; refine it against the model's prompt guide before generating, or have the agent rewrite it against the guide
5. **Edit**: follow the order and lengths in the shot list; the original is a single 20 s take
6. **Sound effects**: 3; place similar ones from a library at the times under “Sound”
7. **Put it together and compare**: hand the shots you made to the agent; it places them on the original timeline, keeps the original where yours are missing, and renders a side-by-side comparison with the original

### AI generation

**2 generations, 20 s in total**

> ⚠️ G1: the prompts are the tool's drafts, already in MiniMax H3 / H3 Max's layout. Check them against the model's conventions and good prompts for similar shots, then put the finals into `remake/prompts.json` and have the agent check the format.

- **How it is generated**: multi-shot from key frames

| Part | Shots | Time | Length | Prepare |
|---|---|---|---|---|
| G1 | #1 | 0.0–20.0s | 20.0s (2 calls) | reference images |

<details class="ref"><summary>Why it is split this way</summary>

- Grouping: consecutive shots share a call where they fit, ≤10s per call, ≤4 shots; a long stretch is cut at a scene change first
- Inputs: the model also takes reference video, but key frames are used here: one key frame per shot fixes composition and look, swapped-in things get their own images
- Audio: the model can generate action sound effects and ambience along with the picture; the voice was recorded by a person: record it separately and mix it in rather than having the video model speak, so copy and timing stay editable

</details>

<details><summary>Frames to make first (1)</summary>

When swapping people or products, or switching to shot-by-shot image-to-video, prepare each shot's first frame as below:

| Shot | Role | How | Reference images | Save as |
|---|---|---|---|---|
| #1 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_001_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot001.png` |

- **#1 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Horizontal 16:9. medium close-up, subject centred in frame. Locked oblique view of a snowy miniature village at the center of a vinyl record. A lit train circles clockwise and the windows light up, then dim

</details>

<details><summary>G1 · shots #1 · 20.0s</summary>

- reference images: source frames of shots #1 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; night / low-light ambient, no dedicated fill, soft light, cool tones, background slightly soft.
[Shot 1] Locked oblique view of a snowy miniature village at the center of a vinyl record. A lit train circles clockwise and the windows light up, then dim. (composition: <Picture 1>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

</details>

<details><summary>Prompt guides for MiniMax H3 / H3 Max</summary>

- https://huggingface.co/MiniMaxAI/MiniMax-H3/raw/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md
- https://huggingface.co/MiniMaxAI/MiniMax-H3/raw/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md
- https://platform.minimax.io/docs/api-reference/video-generation-v2-create
- https://docs.comfy.org/tutorials/video/minimax/minimax-h3-prompt-guide.md
- https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/h3-prompt-writing/SKILL.md
- https://fuser.studio/articles/minimax-h3-prompt-guide
- https://fal.ai/learn/devs/minimax-h3-prompting-guide

</details>

### Edit

- Cut in the order and lengths of the shot list
- Rhythm: 20.0s per shot

## Appendix

### Shot by shot

Each shot has two parts: what is visible on screen, and how the tools infer it was made (with the basis); remake prompts last. Folded by default.

<details class="ref"><summary>#1 00:00.000–00:19.967 · AI-generated video + code / editor overlays (static graphics)</summary>

![shot_001](shots/shot_001.jpg)

**Visible on screen** (check against the frames)
- Picture: Locked oblique view of a snowy miniature village at the center of a vinyl record. A lit train circles clockwise and the windows light up, then dim.
- Framing / light: medium close-up; centred; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (wide lit-to-shadow ramp); cool tone
- [AI assistant review] The tonearm, rooftops and clock tower stay registered while the train follows a tight ellipse and individual windows change brightness.
- [AI assistant review] The regular motion suggests animation, but the frames alone do not establish the production method.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: AI-generated video 52%, live action 35%, AI avatar (talking head) 3% (fused_agent)
- ⚠️ To confirm: AI or live action, to confirm: only a sharpness rhythm, no duplicate frames (re-encodes leave it too) and no AIGC label, needs an image reader
- ⚠️ Disputed: Tools say AI-generated video, the image review says 3D render; on the AI / live-action axis the fusion follows the tools (eval-calibrated): check the frames to see whether the review's evidence is really visible
- Material: AI-generated
- Basis (tool measurements, not necessarily visible to the eye):
  - Photographic texture: noise σ=3.13, 229 colours, 0% flat blocks
  - Per-frame sharpness oscillates periodically (period 4 frames, correlation 0.50) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: Source is AI-generated: remake it with a video model; which shots share a call and what it is fed (the source clip, keyframes or first / last frames) depend on the chosen model, see the generation units in the remake plan

</details>

### Metadata clues

- Encoder: `AVC Coding`

### Notes

- Deterministic forensics is reliable on motion, whole-frame pan/zoom, rendered texture and 24→30 fps conversion; telling live action from AI from 3D needs image reading (a VLM or an AI assistant's review), and a look at the frames yourself.
- Platform transcoding usually strips metadata; missing metadata proves nothing.
- The full data is in `breakdown.json`; the package for models starts at `VIDEO.md`.

---

Made with [REA-VIDEO](https://github.com/JuneYaooo/rea-video) · https://github.com/JuneYaooo/rea-video
