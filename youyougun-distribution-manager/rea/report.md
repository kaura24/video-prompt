# How this video was made: b69ae526381b2cc6fd0287f1fa43ba7f6ff526ffe803273f092000578a6dd445.mp4

**In one line**: A distribution manager builds tools with AI, then confronts a pile of real parcels.
**How it was made**: Mixed production: 3D render 100%

- 0:44 · vertical 9:16 · 9 shots, 4.9s each on average
- Confidence 94%, based on: tool measurements + AI assistant reviewed 9 shots
- ⚠️ 2 points are uncertain, see “Open questions”

![storyboard](storyboard.jpg)

# Part one · Breakdown: how this video is built

## What makes it work

- **The hook**: A bottle drops onto a desk and introduces itself as the manager.
- 13.5 s: software acquires physical height.
- 26 s: parcels crowd the manager out.
- 42 s: bottle and desk resolve into the logo.

## Production pipeline at a glance

| Stage | What this video uses | Remake approach |
|---|---|---|
| **Base picture** | 3D render 9 shots (100%) | AI in 6 generations |
| **Packaging** | graphic | export `packaging/timeline.json` for timeline alignment |
| **Sound** | voice（TTS voice-over）, music (99 BPM, to confirm), 4 sound effects | voice: TTS voice-over; music: find a track with the same tempo and mood; effects: add from a library at the listed times |

## Content and structure

- The whole video's content was not analysed this time (needs AI image reading); subtitle text is under “Packaging layer”

- No narrative line this time (what each shot is doing in the story needs AI image reading); the “Picture” column of the shot list is a start

## Shot list

| # | Frame | Time | Picture | Camera |
|---|---|---|---|---|
| 1 | ![#1](shots/shot_001_first.jpg) | 0:00.0 · 3.0s | A bottle lands beside the title. | smooth move |
| 2 | ![#2](shots/shot_002_first.jpg) | 0:03.0 · 3.0s | The manager admits a knowledge gap. | static |
| 3 | ![#3](shots/shot_003_first.jpg) | 0:06.0 · 7.5s | AI questions turn into three tools. | handheld shake |
| 4 | ![#4](shots/shot_004_first.jpg) | 0:13.5 · 3.5s | The tools stack higher than their creator. | smooth move |
| 5 | ![#5](shots/shot_005_first.jpg) | 0:17.0 · 5.0s | Five tools get switched off. | static (subject moves) |
| 6 | ![#6](shots/shot_006_first.jpg) | 0:22.0 · 6.5s | Parcels compete with software for space. | static (subject moves) |
| 7 | ![#7](shots/shot_007_first.jpg) | 0:28.5 · 1.4s | A notebook lands and starts opening. | static (subject moves) |
| 8 | ![#8](shots/shot_008_first.jpg) | 0:29.9 · 3.9s | The manager wonders what to master. | static |
| 9 | ![#9](shots/shot_009_first.jpg) | 0:33.8 · 10.5s | A jump leads into the brand signature. | handheld shake |

## Cast, scenes and props

- **Visual style**: Cobalt and ivory miniature office with soft shadows and flat typography.

| Id | Name | Kind | Look | Role | Voice | Shots |
|---|---|---|---|---|---|---|
| A | Bottle manager | other | Ribbed white water bottle, blue band, two oval eyes | Narrator | — | — |

## Sound

**Voice**

- Source: TTS voice-over
- Remake: TTS voice-over: CapCut text-to-speech or another TTS tool, with a similar voice and pace

**Music**

- Tempo: 99 BPM; F major; ending: ends_with_video
- Source: to confirm
- Remake: The original track leans stock library music: search a library by BPM / mood / key for a similar track, or generate a royalty-free track in a similar style with AI

**Sound effects** (4)

| Time | Listen | Type | Description | On screen |
|---|---|---|---|---|
| 7.21s | audio omitted | pop | — | — |
| 9.45s | audio omitted | pop | — | — |
| 15.06s | audio omitted | pop | — | — |
| 15.43s | audio omitted | pop | — | — |

- Remake: take a similar effect from your editor's library and place it at that time

<details class="ref"><summary>Sound measurements and evidence</summary>

![audio](audio.png)

- Loudness -18.8 dBFS, peak -1.5 dBFS
- sound runs across cuts, laid in post as one bed (background changes 6.5dB at cuts vs 5.0dB within shots)
- Voice on 61% of the duration, pitch about 150.5Hz
- Voice source: TTS voice-over (TTS voice-over 64%, human recording 27%, native dialogue from the AI video model 9%)
  - Voice and background sound run across cuts: the voice-over was laid on separately in post (TTS or a human voice-over)
- tempo may also be 49.7/198.8 BPM; music on 77% of the duration (1.0–43.43s); section changes at 6.0s, 10.0s, 24.5s; 12% of cuts land on a beat (chance: about 18%)
- Music source: to confirm (stock library music 52%, AI-generated music 30%, well-known song 17%)
  - The music is a bed under the picture: in a regular video the bed usually comes from a stock library (prior)
  - The voice is speech / narration, not singing (sustained-pitch ratio 0.07): a regular "voice-over + music bed" video
  - Music and video end together: edited to length or custom-made (either source possible, weak evidence)
  - Nothing about this track beyond the format prior and weak cues like the ending (no source heard, no platform music tag): source to confirm; an AI-generated bed cannot be told from a library bed here
  - How to confirm: Check the music tag on the original Douyin / Xiaohongshu / TikTok post: a song title → existing track; "original sound - @creator" → uploaded by the creator (for music videos, usually an AI song)
  - How to confirm: Run it through Shazam / ACRCloud or another song-ID service: a hit means an existing song
- Effects source: added in post from an SFX library / editor (added in post from an SFX library / editor 57%, generated with the picture by the video model (native audio) 29%, location sound 14%)
  - Cartoon SFX in 3D / animated videos are also often procedurally synthesised or added from a library (e.g. the capsule-cinema plush recipe synthesises them)

</details>

## Open questions

- No AI listened to the soundtrack (the review covered the picture only): real voice versus TTS is inferred from the waveform; the effects were picked off the mix where the sound jumps, so plosives and drum hits can be counted too. Play the stems and each effect under “Sound” to check
- music source to confirm: most likely stock library music (52%); how to check is under “Sound”

# Part two · Remake plan

Planned for **MiniMax H3 / H3 Max**: ≤15 s per call, several shots per call, takes reference video (3 clips, ≤15 s in all), ≤9 reference images, first / last frame, native sound. Name another model and the split, lengths and prompts are redone for it.

## Remake it yourself: do it in this order

Copy the method and the rhythm, not the pictures: keep what each part does and fill it with your own content and material.

This is a 3D / animation. Do the steps in this order; the detail for each is in the matching subsection below.

1. **Write the content**: one picture of your own for each of the 9 shots in the shot list
2. **Generate**: 6 calls (44 s), several shots each. Each shot gets one source frame for composition (subtitles erased, in `remake/refs/`), the swapped-in people, animals and products get reference images, and the prompt lists the shots in order
3. **Adapt the prompts to your model**: each unit's draft is already laid out in MiniMax H3 / H3 Max's shot, tag and audio format; refine it against the model's prompt guide before generating, or have the agent rewrite it against the guide
4. **Voice**: the original is TTS voice-over; record it yourself or use TTS
5. **Edit**: follow the order and lengths in the shot list; the original has 9 shots at 4.9s each; 7 transitions under “Edit”
6. **Music**: find a track at the same tempo and mood (source: to confirm, about 99 BPM, F major)
7. **Sound effects**: 4; place similar ones from a library at the times under “Sound”
8. **Put it together and compare**: hand the shots you made to the agent; it places them on the original timeline, keeps the original where yours are missing, and renders a side-by-side comparison with the original

### AI generation

**6 generations, 44 s in total**

> ⚠️ G1, G2, G3, G4, G5, G6: the prompts are the tool's drafts, already in MiniMax H3 / H3 Max's layout. Check them against the model's conventions and good prompts for similar shots, then put the finals into `remake/prompts.json` and have the agent check the format.

- **How it is generated**: multi-shot from key frames

| Part | Shots | Time | Length | Prepare |
|---|---|---|---|---|
| G1 | #1, #2 | 0.0–6.0s | 6.0s | reference images |
| G2 | #3 | 6.0–13.5s | generate 8s, trim to 7.5s | reference images |
| G3 | #4, #5 | 13.5–22.0s | generate 9s, trim to 8.5s | reference images |
| G4 | #6, #7 | 22.0–29.9s | 7.9s | reference images |
| G5 | #8 | 29.9–33.8s | 3.9s | reference images |
| G6 | #9 | 33.8–44.2s | generate 11s, trim to 10.5s | reference images |

<details class="ref"><summary>Why it is split this way</summary>

- Grouping: consecutive shots share a call where they fit, ≤10s per call, ≤4 shots; a long stretch is cut at a scene change first
- Inputs: the model also takes reference video, but key frames are used here: one key frame per shot fixes composition and look, swapped-in things get their own images
- Audio: the model can generate action sound effects and ambience along with the picture; voice-over is better done as separate TTS and mixed in, so copy and timing stay editable

</details>

<details><summary>Frames to make first (9)</summary>

When swapping people or products, or switching to shot-by-shot image-to-video, prepare each shot's first frame as below:

| Shot | Role | How | Reference images | Save as |
|---|---|---|---|---|
| #1 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_001_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot001.png` |
| #2 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_002_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot002.png` |
| #3 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_003_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot003.png` |
| #4 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_004_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot004.png` |
| #5 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_005_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot005.png` |
| #6 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_006_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot006.png` |
| #7 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_007_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot007.png` |
| #8 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_008_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot008.png` |
| #9 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_009_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot009.png` |

- **#1 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the lower middle of the frame. A bottle lands beside the title
- **#2 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium close-up, subject in the lower middle of the frame. The manager admits a knowledge gap
- **#3 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject centred in frame, camera push-in. AI questions turn into three tools
- **#4 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium close-up, subject centred in frame, camera pan / track. The tools stack higher than their creator
- **#5 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium close-up, subject centred in frame. Five tools get switched off
- **#6 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium close-up, subject centred in frame, camera push-in. Parcels compete with software for space
- **#7 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the upper right of the frame. A notebook lands and starts opening
- **#8 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium close-up, subject centred in frame. The manager wonders what to master
- **#9 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium close-up, subject centred in frame, camera pan / track. A jump leads into the brand signature

</details>

<details><summary>G1 · shots #1, #2 · 6.0s</summary>

- reference images: source frames of shots #1, #2 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; soft frontal light, cool tones, background clearly blurred.
[Shot 1] A bottle lands beside the title. (composition: <Picture 1>)
[Shot 2] At 00:03.000, the camera cuts to: The manager admits a knowledge gap. (composition: <Picture 2>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

</details>

<details><summary>G2 · shots #3 · 7.5s</summary>

- reference images: source frames of shots #3 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; soft frontal light, cool tones, background clearly blurred.
[Shot 1] AI questions turn into three tools. (composition: <Picture 1>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

</details>

<details><summary>G3 · shots #4, #5 · 8.5s</summary>

- reference images: source frames of shots #4, #5 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; soft frontal light, cool tones, background clearly blurred.
[Shot 1] The tools stack higher than their creator. (composition: <Picture 1>)
[Shot 2] At 00:03.500, the camera cuts to: Five tools get switched off. (composition: <Picture 2>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

</details>

<details><summary>G4 · shots #6, #7 · 7.9s</summary>

- reference images: source frames of shots #6, #7 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; soft frontal light, cool tones, background clearly blurred.
[Shot 1] Parcels compete with software for space. (composition: <Picture 1>)
[Shot 2] At 00:06.500, the camera cuts to: A notebook lands and starts opening. (composition: <Picture 2>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

</details>

<details><summary>G5 · shots #8 · 3.9s</summary>

- reference images: source frames of shots #8 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; soft frontal light, cool tones, background clearly blurred.
[Shot 1] The manager wonders what to master. (composition: <Picture 1>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

</details>

<details><summary>G6 · shots #9 · 10.5s</summary>

- reference images: source frames of shots #9 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; soft frontal light, cool tones, background clearly blurred.
[Shot 1] A jump leads into the brand signature. (composition: <Picture 1>)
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
- Rhythm: 4.9s per shot; transitions cut×1, jump cut×6, slide×1

**Transitions**

| Time | Into shot | Transition |
|---|---|---|
| 29.6–30.3s | #8 | slide, rightwards, the new picture slides in over the old one, 0.8s |

## Appendix

### Shot by shot

Each shot has two parts: what is visible on screen, and how the tools infer it was made (with the basis); remake prompts last. Folded by default.

<details class="ref"><summary>#1 00:00.000–00:03.000 · 3D render + code / editor overlays (static graphics)</summary>

![shot_001](shots/shot_001.jpg)

**Visible on screen** (check against the frames)
- Picture: A bottle lands beside the title.
- Framing / light: medium shot; centred; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (almost no lit / shadow edge); cool tone
- [AI assistant review] The ribbed base holds its shape and the shadow closes on the desk.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 73%, code / template render 18%, 2D animation 3% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - The picture is large saturated colour fields with almost no material texture (7% fine-texture pixels; footage, AI and 3D renders keep fabric / skin / noise texture): vector / gradient graphics drawn by code
  - Rendered texture: 76% flat colour blocks, 95% of pixels use only 17 colours, 46% axis-aligned edges

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#2 00:03.000–00:06.000 · 3D render</summary>

![shot_002](shots/shot_002.jpg)

**Visible on screen** (check against the frames)
- Picture: The manager admits a knowledge gap.
- Framing / light: medium close-up; centred; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (wide lit-to-shadow ramp); cool tone
- [AI assistant review] The cap tilts with the body and the oval eyes flatten independently.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 66%, code / template render 24%, 2D animation 4% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - The picture is large saturated colour fields with almost no material texture (7% fine-texture pixels; footage, AI and 3D renders keep fabric / skin / noise texture): vector / gradient graphics drawn by code
  - Rendered texture: 80% flat colour blocks, 95% of pixels use only 15 colours, 38% axis-aligned edges
  - 96% of background pixels never change frame to frame while local elements move: 2D compositing / code-driven motion graphics

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#3 00:06.000–00:13.500 · 3D render</summary>

![shot_003](shots/shot_003.jpg)

**Visible on screen** (check against the frames)
- Picture: AI questions turn into three tools.
- Framing / light: medium shot; centred; camera push-in; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (wide lit-to-shadow ramp); cool tone
- [AI assistant review] Parallax along the desk reveals a second bottle. The monitor keeps its depth while flat graphics change.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 80%, code / template render 11%, 2D animation 3% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 70% flat colour blocks, 95% of pixels use only 21 colours, 70% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 6 frames, correlation 0.03) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#4 00:13.500–00:17.000 · 3D render</summary>

![shot_004](shots/shot_004.jpg)

**Visible on screen** (check against the frames)
- Picture: The tools stack higher than their creator.
- Framing / light: medium close-up; centred; camera pan / track; key light frame left, three-quarter front; soft light (wide lit-to-shadow ramp); cool tone
- [AI assistant review] Rotating trays reveal distinct top and side faces before making contact.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 81%, code / template render 10%, 2D animation 3% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 63% flat colour blocks, 95% of pixels use only 32 colours, 66% axis-aligned edges

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#5 00:17.000–00:22.000 · 3D render + code / editor overlays (static graphics)</summary>

![shot_005](shots/shot_005.jpg)

**Visible on screen** (check against the frames)
- Picture: Five tools get switched off.
- Framing / light: medium close-up; centred; key light frame left, three-quarter front; medium-soft; cool tone
- [AI assistant review] The same beveled trays persist across the angle change. Black tags sit on selected gray layers.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 77%, code / template render 14%, 2D animation 3% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 64% flat colour blocks, 95% of pixels use only 34 colours, 64% axis-aligned edges

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#6 00:22.000–00:28.500 · 3D render</summary>

![shot_006](shots/shot_006.jpg)

**Visible on screen** (check against the frames)
- Picture: Parcels compete with software for space.
- Framing / light: medium close-up; centred; camera push-in; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (wide lit-to-shadow ramp); cool tone
- [AI assistant review] Taped boxes occlude one another at multiple depths and the bottle leans away.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 79%, code / template render 12%, 2D animation 3% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 65% flat colour blocks, 95% of pixels use only 37 colours, 61% axis-aligned edges

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#7 00:28.500–00:29.875 · 3D render</summary>

![shot_007](shots/shot_007.jpg)

**Visible on screen** (check against the frames)
- Picture: A notebook lands and starts opening.
- Framing / light: medium shot; right of centre; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (almost no lit / shadow edge); cool tone
- [AI assistant review] A rigid cover casts a changing shadow as it pivots about the spine.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 83%, code / template render 8%, 2D animation 2% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 68% flat colour blocks, 95% of pixels use only 27 colours, 35% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 6 frames, correlation 0.82) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#8 00:29.875–00:33.750 · 3D render</summary>

![shot_008](shots/shot_008.jpg)

**Visible on screen** (check against the frames)
- Picture: The manager wonders what to master.
- Framing / light: medium close-up; centred; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (almost no lit / shadow edge); cool tone
- [AI assistant review] The hinge motion continues across 29.875 s with uninterrupted page and bottle positions.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 70%, code / template render 19%, 2D animation 4% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 71% flat colour blocks, 95% of pixels use only 26 colours, 34% axis-aligned edges
  - 97% of background pixels never change frame to frame while local elements move: 2D compositing / code-driven motion graphics

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#9 00:33.750–00:44.250 · 3D render</summary>

![shot_009](shots/shot_009.jpg)

**Visible on screen** (check against the frames)
- Picture: A jump leads into the brand signature.
- Framing / light: medium close-up; centred; camera pan / track; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (almost no lit / shadow edge); cool tone
- Motion beats within the shot: 41.17s
- [AI assistant review] The cap separates and returns intact. Depth and shading disappear as the bottle top and desk become a graphic mark.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 83%, code / template render 8%, 2D animation 2% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 62% flat colour blocks, 95% of pixels use only 41 colours, 42% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 2 frames, correlation 0.05) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

### Notes

- Deterministic forensics is reliable on motion, whole-frame pan/zoom, rendered texture and 24→30 fps conversion; telling live action from AI from 3D needs image reading (a VLM or an AI assistant's review), and a look at the frames yourself.
- Platform transcoding usually strips metadata; missing metadata proves nothing.
- The full data is in `breakdown.json`; the package for models starts at `VIDEO.md`.

---

Made with [REA-VIDEO](https://github.com/JuneYaooo/rea-video) · https://github.com/JuneYaooo/rea-video
