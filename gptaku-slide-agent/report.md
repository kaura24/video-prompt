# How this video was made: source.mp4

> Frame review found interface panels and animated slide crops in several shots labeled 3D by the classifier. The percentages are estimates. No 3D workflow or AI generation method is confirmed.

**In one line**: A slide generator demo moves from a single request to an editable deck, then repeats the demonstration at larger scale.
**How it was made**: Mixed production: code / template render 39% + 3D render 35% + screen recording / screenshot 13% + AI-generated video 9% + live action 2% + still image + pan/zoom 2%

- 0:38 · vertical 9:16 · 24 shots, 1.6s each on average
- Confidence 64%, based on: tool measurements + AI assistant reviewed 24 shots
- ⚠️ 17 points are uncertain, see “Open questions”

![storyboard](storyboard.jpg)

# Part one · Breakdown: how this video is built

## What makes it work

- **The hook**: A tombstone announces the end of PowerPoint. The demo later opens PowerPoint to prove editability.
- A pair of time-and-count cards makes the scale change easy to follow.
- The cover slide bridges the export and editing views.

## Production pipeline at a glance

| Stage | What this video uses | Remake approach |
|---|---|---|
| **Base picture** | code / template render 7 shots (39%), 3D render 11 shots (35%), screen recording / screenshot 2 shots (13%), AI-generated video 2 shots (9%), to confirm, live action 1 shot (2%), to confirm, still image + pan/zoom 1 shot (2%); includes real material in 3 shots (16%) | filmed in 1 scene; AI in 4 generations; screen recording / motion graphics in code; a single image held or moved |
| **Packaging** | Possible SFX hits (unconfirmed signal candidates) on: cut ×1 | export `packaging/timeline.json` for timeline alignment |
| **Sound** | music (140 BPM, to confirm), 3 sound effects | music: find a track with the same tempo and mood; effects: add from a library at the listed times |

## Content and structure

- The whole video's content was not analysed this time (needs AI image reading); subtitle text is under “Packaging layer”

- No narrative line this time (what each shot is doing in the story needs AI image reading); the “Picture” column of the shot list is a start

## Shot list

| # | Frame | Time | Picture | Camera | Made with |
|---|---|---|---|---|---|
| 1 | ![#1](shots/shot_001_first.jpg) | 0:00.0 · 1.3s | Hold on the PPT tombstone | smooth move | AI-generated video |
| 2 | ![#2](shots/shot_002_first.jpg) | 0:01.3 · 0.8s | Rush into the cracked stone | smooth move | live action |
| 3 | ![#3](shots/shot_003_first.jpg) | 0:02.1 · 0.4s | Wipe to yellow | smooth move | code / template render |
| 4 | ![#4](shots/shot_004_first.jpg) | 0:02.6 · 1.0s | Reveal the slide tool | smooth move | code / template render |
| 5 | ![#5](shots/shot_005_first.jpg) | 0:03.5 · 1.6s | Enter one topic | smooth move | 3D render |
| 6 | ![#6](shots/shot_006_first.jpg) | 0:05.2 · 4.1s | Assign slides to agents | static | code / template render |
| 7 | ![#7](shots/shot_007_first.jpg) | 0:09.3 · 1.4s | Follow individual slide builds | static | 3D render |
| 8 | ![#8](shots/shot_008_first.jpg) | 0:10.6 · 2.1s | Return to the deck overview | static | 3D render |
| 9 | ![#9](shots/shot_009_first.jpg) | 0:12.7 · 1.6s | Show the first speed claim | static | code / template render |
| 10 | ![#10](shots/shot_010_first.jpg) | 0:14.4 · 0.6s | Inspect slides 1–2 | smooth move | code / template render |
| 11 | ![#11](shots/shot_011_first.jpg) | 0:15.0 · 0.6s | Inspect slides 3–4 | smooth move | 3D render |
| 12 | ![#12](shots/shot_012_first.jpg) | 0:15.6 · 0.7s | Inspect slides 5–6 | whole-frame zoom / pan | still image + pan/zoom |
| 13 | ![#13](shots/shot_013_first.jpg) | 0:16.3 · 0.8s | Inspect slides 7–8 | smooth move | 3D render |
| 14 | ![#14](shots/shot_014_first.jpg) | 0:17.1 · 0.7s | Inspect slides 9–10 | smooth move | 3D render |
| 15 | ![#15](shots/shot_015_first.jpg) | 0:17.8 · 1.3s | Select PPT download | smooth move | 3D render |
| 16 | ![#16](shots/shot_016_first.jpg) | 0:19.1 · 1.1s | Open the exported deck | static | 3D render |
| 17 | ![#17](shots/shot_017_first.jpg) | 0:20.2 · 3.0s | Edit the title | static | screen recording / screenshot |
| 18 | ![#18](shots/shot_018_first.jpg) | 0:23.2 · 2.1s | Expand to nine projects | static | AI-generated video |
| 19 | ![#19](shots/shot_019_first.jpg) | 0:25.3 · 2.0s | Inspect concurrent builds | static | 3D render |
| 20 | ![#20](shots/shot_020_first.jpg) | 0:27.3 · 1.3s | Pan across the wall | static | 3D render |
| 21 | ![#21](shots/shot_021_first.jpg) | 0:28.6 · 0.7s | Pull back for the second count | smooth move | 3D render |
| 22 | ![#22](shots/shot_022_first.jpg) | 0:29.2 · 1.7s | Show the second speed claim | static | code / template render |
| 23 | ![#23](shots/shot_023_first.jpg) | 0:30.9 · 2.2s | Show account settings | smooth move | screen recording / screenshot |
| 24 | ![#24](shots/shot_024_first.jpg) | 0:33.1 · 5.5s | Ask for a follow and keyword comment | static | code / template render |

## Cast, scenes and props

- No cast extracted this time (needs AI image reading)

## Camera and lighting

- Framing: shot size medium close-up 100%; subject is the in-focus region (no face; shot size is an estimate)
- Camera: moving camera (gimbal / handheld pan) 100%; typical move push-in
- Lighting: soft frontal light (flat light). Key light frontal (from the camera side; both sides of the subject about equally bright), from above (ceiling light / street lamp / high source); lighting ratio about 1.2:1 (0.3 stops); soft light (wide lit-to-shadow ramp); colour temperature neutral (about 5000K); subject and background differ in colour temperature: mixed sources (e.g. warm lamp + cool window light / screen); background slightly soft
- Grade: natural (close to the original colours); normal saturation, normal contrast, normal blacks, overall warm

<details class="ref"><summary>Per-item measurements and image readings (5)</summary>

| Aspect | Item | Verdict | Sources |
|---|---|---|---|
| Framing | shot size | medium close-up | measured |
| Camera | camera support | moving camera (gimbal / handheld pan) | measured |
| Lighting | soft / hard | soft light (wide lit-to-shadow ramp) | measured |
| Lighting | colour temperature | neutral (about 5000K) | measured |
| Grade | colour grade | natural (close to the original colours) | measured |

- Note: lighting ratio, soft / hard, colour temperature and shot size are measured on the subject's pixels (the face when there is one, otherwise the in-focus region, which is an estimate); platform transcodes crush the shadows, so hardness and fill read conservative; camera angle, light source, catchlight and rim light follow the image readers. Where measurement and readers disagree, both are listed.

</details>

## Sound

**Music**

- Tempo: 140 BPM; C major; ending: ends before the video
- Source: to confirm
- Remake: The original track leans stock library music: search a library by BPM / mood / key for a similar track, or generate a royalty-free track in a similar style with AI

**Sound effects** (3)

| Time | Listen | Type | Description | On screen |
|---|---|---|---|---|
| 12.62s | audio omitted | whoosh | — | cut |
| 22.27s | audio omitted | ding | static sticker / image appears | — |
| 33.62s | audio omitted | ding | static sticker / image appears | — |

- Remake: take a similar effect from your editor's library and place it at that time

<details class="ref"><summary>Sound measurements and evidence</summary>

![audio](audio.png)

- Loudness -14.5 dBFS, peak -2.8 dBFS
- sound runs across cuts, laid in post as one bed (background changes 7.2dB at cuts vs 8.8dB within shots)
- tempo may also be 69.8/279.3 BPM; music on 98% of the duration (0.0–37.94s); section changes at 4.0s, 14.5s, 27.5s, 31.5s; 48% of cuts land on a beat (chance: about 32%)
- Music source: to confirm (stock library music 60%, AI-generated music 20%, well-known song 20%)
  - The music is a bed under the picture: in a regular video the bed usually comes from a stock library (prior)
  - Nothing about this track beyond the format prior and weak cues like the ending (no source heard, no platform music tag): source to confirm; an AI-generated bed cannot be told from a library bed here
  - How to confirm: Check the music tag on the original Douyin / Xiaohongshu / TikTok post: a song title → existing track; "original sound - @creator" → uploaded by the creator (for music videos, usually an AI song)
  - How to confirm: Run it through Shazam / ACRCloud or another song-ID service: a hit means an existing song
- Effects source: added in post from an SFX library / editor (added in post from an SFX library / editor 57%, generated with the picture by the video model (native audio) 29%, location sound 14%)
  - Cartoon SFX in 3D / animated videos are also often procedurally synthesised or added from a library (e.g. the capsule-cinema plush recipe synthesises them)

</details>

## Open questions

- Shot #1 (0.0–1.3s): Tools say AI-generated video, the image review says static hold; on the AI / live-action axis the fusion follows the tools (eval-calibrated): check the frames to see whether the review's evidence is really visible
- Shot #2 (1.3–2.1s): Tools say live action, the image review says still image + pan/zoom; on the AI / live-action axis the fusion follows the tools (eval-calibrated): check the frames to see whether the review's evidence is really visible
- Shot #6 (5.2–9.3s): code / template render at only 51% confidence, runner-up 3D render
- Shot #7 (9.3–10.6s): 3D render at only 50% confidence, runner-up code / template render
- Shot #8 (10.6–12.7s): 3D render at only 52% confidence, runner-up AI-generated video
- Shot #10 (14.4–15.0s): code / template render at only 60% confidence, runner-up 3D render
- Shot #11 (15.0–15.6s): 3D render at only 51% confidence, runner-up code / template render
- Shot #13 (16.3–17.1s): 3D render at only 58% confidence, runner-up code / template render
- Shot #14 (17.1–17.8s): 3D render at only 54% confidence, runner-up code / template render
- Shot #17 (20.2–23.2s): screen recording / screenshot at only 52% confidence, runner-up code / template render
- Shot #18 (23.2–25.3s): Tools say AI-generated video, the image review says screen recording / screenshot; on the AI / live-action axis the fusion follows the tools (eval-calibrated): check the frames to see whether the review's evidence is really visible
- Shot #19 (25.3–27.3s): 3D render at only 45% confidence, runner-up AI-generated video
- Shot #20 (27.3–28.6s): 3D render at only 50% confidence, runner-up AI-generated video
- Shot #21 (28.6–29.2s): 3D render at only 36% confidence, runner-up AI-generated video
- Shot #23 (30.9–33.1s): screen recording / screenshot at only 56% confidence, runner-up code / template render
- No AI listened to the soundtrack (the review covered the picture only): real voice versus TTS is inferred from the waveform; the effects were picked off the mix where the sound jumps, so plosives and drum hits can be counted too. Play the stems and each effect under “Sound” to check
- music source to confirm: most likely stock library music (60%); how to check is under “Sound”

# Part two · Remake plan

Planned for **MiniMax H3 / H3 Max**: ≤15 s per call, several shots per call, takes reference video (3 clips, ≤15 s in all), ≤9 reference images, first / last frame, native sound. Name another model and the split, lengths and prompts are redone for it.

## Remake it yourself: do it in this order

Copy the method and the rhythm, not the pictures: keep what each part does and fill it with your own content and material.

This is a motion-graphics explainer. Do the steps in this order; the detail for each is in the matching subsection below. 35% of the time is a 3D / animation; its steps are included.

1. **Write the content**: one picture of your own for each of the 24 shots in the shot list
2. **Collect material**: the real material in the picture (live footage, screen recording) needs the original files, listed under “What to prepare”
3. **Generate**: 4 calls (17 s), several shots each. Each shot gets one source frame for composition (subtitles erased, in `remake/refs/`), the swapped-in people, animals and products get reference images, and the prompt lists the shots in order
4. **Adapt the prompts to your model**: each unit's draft is already laid out in MiniMax H3 / H3 Max's shot, tag and audio format; refine it against the model's prompt guide before generating, or have the agent rewrite it against the guide
5. **Live shots**: 1 shots to film yourself; camera and light under “Shoot” below
6. **Motion graphics**: have the agent make an editable first version and change the text and pictures on top of it rather than starting from scratch; the first version is only a start, where it differs from the original is under “Code build”
7. **Stills with moves**: swap in your images; the agent moves them the way the original does
8. **Edit**: follow the order and lengths in the shot list; the original has 24 shots at 1.6s each; 7 transitions under “Edit”
9. **Subtitles and styled text**: timing and style under “Packaging layer”
10. **Music**: find a track at the same tempo and mood (source: to confirm, about 140 BPM, C major)
11. **Sound effects**: 3; place similar ones from a library at the times under “Sound”
12. **Put it together and compare**: hand the shots you made to the agent; it places them on the original timeline, keeps the original where yours are missing, and renders a side-by-side comparison with the original

### What to prepare

- Real files shown in the picture (screenshots, photos, recordings; get the originals):
  - **screen recording** (whole frame): shots #17, #23, 5.2s in all

### Shoot

Shoot every shot of one scene before moving to the next; within a scene, shoot the wider sizes first and the close-ups last so the lighting is set only once. Leave about 1s of handle at both ends of every take.

**S1**: shots #2 (0.83s on screen); Rush into the cracked stone
- Lighting: soft frontal light (flat light), key light frontal, neutral (about 5000K)
- Setup medium close-up · moving camera (gimbal / handheld pan) · push-in: shots #2, 0.83s on screen, shoot about 2.8s

Gear (inferred from the measured light):
- one large soft light straight above the desk / behind the camera (or two, symmetrical at 45°)
- white desk or white cards to bounce; shadows go lighter

### AI generation

**4 generations, 17 s in total**

> ⚠️ G1, G2, G3, G4: the prompts are the tool's drafts, already in MiniMax H3 / H3 Max's layout. Check them against the model's conventions and good prompts for similar shots, then put the finals into `remake/prompts.json` and have the agent check the format.

- **How it is generated**: multi-shot from key frames

| Part | Shots | Time | Length | Prepare |
|---|---|---|---|---|
| G1 | #1 | 0.0–1.3s | generate 4s, trim to 1.3s | reference images |
| G2 | #5, #7, #8, #11 | 3.5–5.2s, 9.3–12.7s, 15.0–15.6s | 5.7s | reference images |
| G3 | #13–#16 | 16.3–20.2s | 3.9s | reference images |
| G4 | #18–#21 | 23.2–29.2s | generate 7s, trim to 6.1s | reference images |

<details class="ref"><summary>Why it is split this way</summary>

- Grouping: consecutive shots share a call where they fit, ≤10s per call, ≤4 shots; a long stretch is cut at a scene change first
- Inputs: the model also takes reference video, but key frames are used here: one key frame per shot fixes composition and look, swapped-in things get their own images
- Audio: the model can generate action sound effects and ambience along with the picture

</details>

<details><summary>Frames to make first (13)</summary>

When swapping people or products, or switching to shot-by-shot image-to-video, prepare each shot's first frame as below:

| Shot | Role | How | Reference images | Save as |
|---|---|---|---|---|
| #1 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_001_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot001.png` |
| #5 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_005_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot005.png` |
| #7 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_007_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot007.png` |
| #8 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_008_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot008.png` |
| #11 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_011_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot011.png` |
| #13 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_013_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot013.png` |
| #14 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_014_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot014.png` |
| #15 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_015_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot015.png` |
| #16 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_016_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot016.png` |
| #18 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_018_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot018.png` |
| #19 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_019_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot019.png` |
| #20 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_020_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot020.png` |
| #21 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_021_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot021.png` |

- **#1 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium close-up, subject in the lower middle of the frame. Hold on the PPT tombstone
- **#5 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the lower middle of the frame, camera pan / track. Enter one topic
- **#7 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. full shot, subject in the upper middle of the frame. Follow individual slide builds
- **#8 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium close-up, subject centred in frame. Return to the deck overview
- **#11 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the upper middle of the frame. Inspect slides 3–4
- **#13 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the upper middle of the frame. Inspect slides 7–8
- **#14 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the upper middle of the frame. Inspect slides 9–10
- **#15 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. full shot, subject in the lower right of the frame, camera push-in. Select PPT download
- **#16 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium close-up, subject in the left of the frame. Open the exported deck
- **#18 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the upper middle of the frame. Expand to nine projects
- **#19 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the left of the frame. Inspect concurrent builds
- **#20 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the left of the frame. Pan across the wall
- **#21 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium shot, subject in the upper left of the frame, camera pull-out. Pull back for the second count

</details>

<details><summary>G1 · shots #1 · 1.3s</summary>

- reference images: source frames of shots #1 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; night / low-light ambient, no dedicated fill, soft light, neutral tones, background slightly soft.
[Shot 1] Hold on the PPT tombstone (composition: <Picture 1>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

</details>

<details><summary>G2 · shots #5, #7, #8, #11 · 5.7s</summary>

- reference images: source frames of shots #5, #7, #8, #11 (subtitles erased)

- these shots are separated by inserts in the cut: generate them together and put the inserts back in the edit

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; night / low-light ambient, no dedicated fill, soft light, neutral tones, background slightly soft.
[Shot 1] Enter one topic (composition: <Picture 1>)
[Shot 2] At 00:01.633, the camera cuts to: Follow individual slide builds (composition: <Picture 2>)
[Shot 3] At 00:03.000, the camera cuts to: Return to the deck overview (composition: <Picture 3>)
[Shot 4] At 00:05.100, the camera cuts to: Inspect slides 3–4 (composition: <Picture 4>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

</details>

<details><summary>G3 · shots #13–#16 · 3.9s</summary>

- reference images: source frames of shots #13, #14, #15, #16 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; night / low-light ambient, no dedicated fill, soft light, neutral tones, background slightly soft.
[Shot 1] Inspect slides 7–8 (composition: <Picture 1>)
[Shot 2] At 00:00.833, the camera cuts to: Inspect slides 9–10 (composition: <Picture 2>)
[Shot 3] At 00:01.500, the camera cuts to: Select PPT download (composition: <Picture 3>)
[Shot 4] At 00:02.767, the camera cuts to: Open the exported deck (composition: <Picture 4>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

</details>

<details><summary>G4 · shots #18–#21 · 6.1s</summary>

- reference images: source frames of shots #18, #19, #20, #21 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; night / low-light ambient, no dedicated fill, soft light, neutral tones, background slightly soft.
[Shot 1] Expand to nine projects (composition: <Picture 1>)
[Shot 2] At 00:02.133, the camera cuts to: Inspect concurrent builds (composition: <Picture 2>)
[Shot 3] At 00:04.100, the camera cuts to: Pan across the wall (composition: <Picture 3>)
[Shot 4] At 00:05.400, the camera cuts to: Pull back for the second count (composition: <Picture 4>)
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

### Code build

Have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code as one project, optionally on an HTML video framework such as HyperFrames or Remotion: cuts, transitions and each shot's key frames from "Rhythm and key frames", layout, colours and elements from the scenes below. Text and UI are 100% controllable, changing copy is a data change.

- Part 1: shots #3, #4 (2.1–3.5s)
- Part 2: shots #6 (5.2–9.3s)
- Part 3: shots #9, #10 (12.7–15.0s)
- Part 4: shots #17 (20.2–23.2s); #17 use real screen recordings
- Part 5: shots #22–#24 (29.2–38.6s); #23 use real screen recordings

Remake assets (all in the report folder; hand them over together with the data below to whoever writes the code, or to an LLM):
- `shots/shot_XXX_first.jpg` / `_last.jpg`: first / last frame of each shot at full size, for layout, type size and margins
- `shots/shot_XXX_strip.jpg`: key frames about every 0.5 s, to follow the animation
- `shots/shot_XXX_elements.jpg` and `_el_NN.jpg` / `_st_NN.jpg` / `_ly_NN.jpg`: full-size crop of every element once settled, numbered as in the motion timeline; redraw shapes from them, cut out icons, logos and illustrations that cannot be redrawn
- `packaging/overlays.ass`, `packaging/timeline.json`: timing, position and colour of the text

How to build the pictures (by the measured picture type):
- gradients / colour fields: CSS linear / radial gradients, or a few large circles with filter: blur() drifting slowly; glass cards with backdrop-filter
- vector shapes: SVG shapes + interpolate() / spring() keyframes, positions and timing measured from the frame
- UI / document: HTML / CSS cards and layout matched to the frame (radius, shadow, type sizes), elements enter with spring(); a real UI can be screen-recorded

| Shot | Time | Build | Picture | Camera | Colours | On-screen text |
|---|---|---|---|---|---|---|
| #3 | 2.1–2.6s | gradients / colour fields | Wipe to yellow | push in 11%/s, picture drifts up | ground #fcdf0e · #0b0b0f #2b2412 #4d4316 #dec616 · drawn #0c0a11 #190e03 | — |
| #4 | 2.6–3.5s | gradients / colour fields | Reveal the slide tool | push in 4%/s, picture drifts up | ground #0b0b0f · #f9fbfe #f8dc0e #3c3628 · drawn #fbfbfd #fcde05 #b3b1ab | — |
| #6 | 5.2–9.3s | vector shapes | Assign slides to agents | static | ground #0a0b11 · #151c23 #747981 #2f353f #5a544d · drawn #f6f5f8 #5b6560 #99a6b7 #f2c017 | — |
| #9 | 12.7–14.4s | vector shapes | Show the first speed claim | static | ground #000206 · #343330 #343004 #191915 #fafbfc · drawn #fcfcfd #363113 #f8dd05 | — |
| #10 | 14.4–15.0s | vector shapes | Inspect slides 1–2 | static frame, elements move inside it | ground #0e0d12 · #fbde0a #4b4641 #2e2c26 #ecedef · drawn #fcde03 #f7f5f6 | — |
| #17 | 20.2–23.2s | vector shapes | Edit the title | static | ground #0f1015 · #f1f3f6 #4d4a49 #cac8ca #302e2f · drawn #f4f2f6 #f4dc32 | — |
| #22 | 29.2–30.9s | vector shapes | Show the second speed claim | static | ground #010308 · #353030 #1f211e #25121c #fafbfc · drawn #fbfcfd #2d312b #f8dc05 | — |
| #23 | 30.9–33.1s | UI / document | Show account settings | push in 3%/s, picture drifts left | ground #141e24 · #242736 #0b0b0f #4d4e58 #f7f9fd · drawn #f8f9fb #616165 #9999a0 #f3d90b | — |
| #24 | 33.1–38.6s | vector shapes | Ask for a follow and keyword comment | static | ground #0a060c · #232122 #efd60d #f3f4f6 #bfc0c2 · drawn #fafafb #f8dc05 #a9a59a #544e2c | — |

**Picture scenes** (a new scene whenever what is drawn moves or changes shape as a whole inside a shot. `frames/` holds first / middle / last full-size frames per scene, `scene_XX_layer.png` the drawn layer of the middle frame (background and text removed, alpha by how strongly it stands out), `frames/points/scene_XX.json` samples of that layer, one `x y r g b a` per row with x, y in 0–1. Place particles, trace lines or redraw shapes from these instead of guessing from a description. `track` in `frames/scenes.json` follows the layer's centre and spread over time)

| Scene | Shot | Time | Ground | Background glow | Drawn colours | Pieces | Area (x0 y0 x1 y1) | Motion |
|---|---|---|---|---|---|---|---|---|
| scene_01 | #3 | 2.1–2.6s | #f9ec07 | #2a2710, centre (0.51, 0.49), radius 0.43 | #0c0b0f | 2 | 0.02 0.25 0.98 0.75 | — |
| scene_02 | #4 | 2.6–3.5s | #0c0b10 | #8f9192, centre (0.50, 0.50), radius 0.33 | #f9fcfc #f7eb0c | 27 | 0.09 0.27 0.90 0.62 | zoom in 3%/s, pans (+1.0%, +0.9%)/s |
| scene_03 | #6 | 5.2–7.4s | #0c0b10 | #5f5f53, centre (0.47, 0.14), radius 0.21 | #f4f5f6 #6d6e6a #f0e815 | 70 | 0.07 0.07 0.86 0.65 | near still |
| scene_04 | #6 | 7.4–9.3s | #0c0b10 | #606060, centre (0.52, 0.24), radius 0.28 | #e6eaeb #588183 #e6aa27 | 142 | 0.07 0.07 0.96 0.81 | morphs in from the last scene |
| scene_05 | #10 | 14.4–15.0s | #0c0b10 | #efe208, centre (0.51, 0.74), radius 0.41 | #f6eb0b #f7f7f7 | 102 | 0.04 0.08 0.96 0.89 | zoom out 1%/s, turns anticlockwise 0.6°/s |
| scene_06 | #23 | 30.9–33.1s | #171f22 | #83888c, centre (0.49, 0.77), radius 0.28 | #f7fafa #7d8183 #f1e912 | 260 | 0.07 0.07 0.92 0.91 | zoom in 2%/s |
| scene_07 | #24 | 33.1–34.6s | #050608 | #6a683d, centre (0.31, 0.25), radius 0.31 | #f5f6f5 #29342b #f0e814 | 92 | 0.10 0.10 0.83 0.95 | near still |
| scene_08 | #24 | 34.6–38.6s | #090a0a | #837b1b, centre (0.39, 0.45), radius 0.46 | #f6f7f7 #f3eb0f #5a5f47 | 123 | 0.10 0.10 0.83 0.92 | morphs in from the last scene |

Per-shot motion timeline (measured: positions in % of frame width / height, colours sampled once the element settles; read together with the key-frame strip)

<details class="ref"><summary>Motion #3 2.1–2.6s (flash cut: the picture opens bright and settles in 0.1s) · 1 events</summary>

![#3 2.1–2.6s (flash cut: the picture opens bright and settles in 0.1s)](shots/shot_003_strip.jpg)

- Ground #fcdf0e; other main colours #0b0b0f #2b2412 #4d4316 #dec616; drawn layer #0c0a11 #190e03
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#3 2.1–2.6s (flash cut: the picture opens bright and settles in 0.1s)](shots/shot_003_elements.jpg)

- [crop L1](shots/shot_003_ly_01.jpg) [crop L2](shots/shot_003_ly_02.jpg) · Continuous layer: 16% of the frame moves through the whole shot (x 0%–100%, y 21%–79%), e.g. drifting gradients, particle flow, breathing glow
1. 2.20–2.27s · middle (x 0%–100%, y 0%–100%) · appears, instant · #fedf00 · [crop](shots/shot_003_el_01.jpg)

</details>

<details class="ref"><summary>Motion #4 2.6–3.5s · 1 events</summary>

![#4 2.6–3.5s](shots/shot_004_strip.jpg)

- Ground #0b0b0f; other main colours #f9fbfe #f8dc0e #3c3628; drawn layer #fbfbfd #fcde05 #b3b1ab
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#4 2.6–3.5s](shots/shot_004_elements.jpg)

- [crop L1](shots/shot_004_ly_01.jpg) [crop L2](shots/shot_004_ly_02.jpg) · Continuous layer: 7% of the frame moves through the whole shot (x 4%–96%, y 25%–64%), e.g. drifting gradients, particle flow, breathing glow
1. 2.63–3.10s · middle (x 13%–93%, y 35%–61%) · changes, moves rightward, ease-out · #0c0a11 · [crop](shots/shot_004_el_01.jpg)

</details>

<details class="ref"><summary>Motion #6 5.2–9.3s · 1 events</summary>

![#6 5.2–9.3s](shots/shot_006_strip.jpg)

- Ground #0a0b11; other main colours #151c23 #747981 #2f353f #5a544d; drawn layer #f6f5f8 #5b6560 #99a6b7 #f2c017
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#6 5.2–9.3s](shots/shot_006_elements.jpg)

- [crop L1](shots/shot_006_ly_01.jpg) [crop L2](shots/shot_006_ly_02.jpg) · Continuous layer: 7% of the frame moves through the whole shot (x 2%–98%, y 24%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 6.43–6.70s · bottom (x 11%–89%, y 62%–98%) · changes, moves rightward, ease-out · #0e0c14 · [crop](shots/shot_006_el_01.jpg)

</details>

<details class="ref"><summary>Motion #9 12.7–14.4s (flash cut: the picture opens bright and settles in 0.0s) · 3 events</summary>

![#9 12.7–14.4s (flash cut: the picture opens bright and settles in 0.0s)](shots/shot_009_strip.jpg)

- Ground #000206; other main colours #343330 #343004 #191915 #fafbfc; drawn layer #fcfcfd #363113 #f8dd05
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#9 12.7–14.4s (flash cut: the picture opens bright and settles in 0.0s)](shots/shot_009_elements.jpg)

- S1. never moves: shape / text block · x 51%–62%, y 39%–44% · #fefeff · [crop](shots/shot_009_st_01.jpg)
- S2. never moves: shape / text block · x 82%–84%, y 39%–49% · #fefeff · [crop](shots/shot_009_st_02.jpg)
- S3. never moves: shape / text block · x 87%–89%, y 39%–49% · #fefeff · [crop](shots/shot_009_st_03.jpg)
- S4. never moves: shape / text block · x 53%–69%, y 46%–49% · #fefeff · [crop](shots/shot_009_st_04.jpg)
- S5. never moves: shape / text block · x 29%–40%, y 55%–64% · #fefeff · [crop](shots/shot_009_st_05.jpg)
- S6. never moves: shape / text block · x 16%–24%, y 56%–64% · #fefeff · [crop](shots/shot_009_st_06.jpg)
- S7. never moves: shape / text block · x 71%–84%, y 59%–64% · #fefeff · [crop](shots/shot_009_st_07.jpg)
- S8. never moves: shape / text block · x 44%–58%, y 60%–64% · #fefeff · [crop](shots/shot_009_st_08.jpg)
- [crop L1](shots/shot_009_ly_01.jpg) [crop L2](shots/shot_009_ly_02.jpg) · Continuous layer: 21% of the frame moves through the whole shot (x 4%–96%, y 22%–99%), e.g. drifting gradients, particle flow, breathing glow
1. 12.80–12.93s · middle (x 9%–91%, y 29%–85%) · changes, moves upward, instant · #373225 · [crop](shots/shot_009_el_01.jpg)
2. 12.80–12.87s · bottom (x 38%–89%, y 86%–97%) · changes, instant · #383100 · [crop](shots/shot_009_el_02.jpg)
3. 13.93–14.00s · bottom right (x 51%–91%, y 99%–100%) · appears, instant · #2b2408 · [crop](shots/shot_009_el_03.jpg)

</details>

<details class="ref"><summary>Motion #10 14.4–15.0s · 0 events</summary>

![#10 14.4–15.0s](shots/shot_010_strip.jpg)

- Ground #0e0d12; other main colours #fbde0a #4b4641 #2e2c26 #ecedef; drawn layer #fcde03 #f7f5f6
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#10 14.4–15.0s](shots/shot_010_elements.jpg)

- [crop L1](shots/shot_010_ly_01.jpg) [crop L2](shots/shot_010_ly_02.jpg) · Continuous layer: 6% of the frame moves through the whole shot (x 0%–100%, y 28%–91%), e.g. drifting gradients, particle flow, breathing glow

</details>

<details class="ref"><summary>Motion #17 20.2–23.2s (wipe in) · 3 events</summary>

![#17 20.2–23.2s (wipe in)](shots/shot_017_strip.jpg)

- Ground #0f1015; other main colours #f1f3f6 #4d4a49 #cac8ca #302e2f; drawn layer #f4f2f6 #f4dc32
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#17 20.2–23.2s (wipe in)](shots/shot_017_elements.jpg)

- S1. never moves: shape / text block · x 56%–96%, y 26%–32% · #fdfdff · [crop](shots/shot_017_st_01.jpg)
- S2. never moves: shape / text block · x 47%–51%, y 28%–29% · #fdfdff · [crop](shots/shot_017_st_02.jpg)
- S3. never moves: shape / text block · x 9%–100%, y 35%–45% · #f5f3f8 · [crop](shots/shot_017_st_03.jpg)
- S4. never moves: shape / text block · x 71%–76%, y 51%–57% · #302e33 · [crop](shots/shot_017_st_04.jpg)
- S5. never moves: shape / text block · x 84%–91%, y 51%–57% · #302e33 · [crop](shots/shot_017_st_05.jpg)
- S6. never moves: shape / text block · x 82%–96%, y 60%–68% · #444247 · [crop](shots/shot_017_st_06.jpg)
- S7. never moves: shape / text block · x 71%–78%, y 68%–69% · #f9de4b · [crop](shots/shot_017_st_07.jpg)
- S8. never moves: shape / text block · x 4%–100%, y 78%–91% · #f5f3f8 · [crop](shots/shot_017_st_08.jpg)
- [crop L1](shots/shot_017_ly_01.jpg) [crop L2](shots/shot_017_ly_02.jpg) · Continuous layer: 9% of the frame moves through the whole shot (x 0%–100%, y 21%–97%), e.g. drifting gradients, particle flow, breathing glow
1. 20.23–20.43s · bottom (x 0%–100%, y 90%–98%) · changes, moves leftward, linear · #f5f3f8 · [crop](shots/shot_017_el_01.jpg)
2. 20.63–20.77s · top (x 11%–89%, y 6%–19%) · changes, instant · #6a6311 · [crop](shots/shot_017_el_02.jpg)
3. 21.17–21.23s · middle (x 0%–87%, y 21%–60%) · changes, instant · #4b4950 · [crop](shots/shot_017_el_03.jpg)

</details>

<details class="ref"><summary>Motion #22 29.2–30.9s (flash cut: the picture opens bright and settles in 0.0s) · 2 events</summary>

![#22 29.2–30.9s (flash cut: the picture opens bright and settles in 0.0s)](shots/shot_022_strip.jpg)

- Ground #010308; other main colours #353030 #1f211e #25121c #fafbfc; drawn layer #fbfcfd #2d312b #f8dc05
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#22 29.2–30.9s (flash cut: the picture opens bright and settles in 0.0s)](shots/shot_022_elements.jpg)

- S1. never moves: shape / text block · x 40%–47%, y 39%–44% · #fee100 · [crop](shots/shot_022_st_01.jpg)
- S2. never moves: shape / text block · x 60%–67%, y 39%–44% · #fefeff · [crop](shots/shot_022_st_02.jpg)
- S3. never moves: shape / text block · x 78%–89%, y 39%–48% · #fefeff · [crop](shots/shot_022_st_03.jpg)
- S4. never moves: shape / text block · x 20%–29%, y 41%–47% · #fee100 · [crop](shots/shot_022_st_04.jpg)
- S5. never moves: shape / text block · x 33%–49%, y 45%–48% · #fee100 · [crop](shots/shot_022_st_05.jpg)
- S6. never moves: shape / text block · x 20%–27%, y 55%–62% · #fefeff · [crop](shots/shot_022_st_06.jpg)
- S7. never moves: shape / text block · x 29%–40%, y 55%–62% · #fefeff · [crop](shots/shot_022_st_07.jpg)
- S8. never moves: shape / text block · x 44%–58%, y 59%–61% · #fefeff · [crop](shots/shot_022_st_08.jpg)
- [crop L1](shots/shot_022_ly_01.jpg) [crop L2](shots/shot_022_ly_02.jpg) · Continuous layer: 30% of the frame moves through the whole shot (x 0%–98%, y 21%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 29.30–29.37s · middle (x 2%–100%, y 24%–74%) · changes, instant · #332b25 · [crop](shots/shot_022_el_01.jpg)
2. 29.30–29.43s · bottom (x 36%–96%, y 91%–95%) · changes, moves leftward, instant · #353036 · [crop](shots/shot_022_el_02.jpg)

</details>

<details class="ref"><summary>Motion #23 30.9–33.1s · 3 events</summary>

![#23 30.9–33.1s](shots/shot_023_strip.jpg)

- Ground #141e24; other main colours #242736 #0b0b0f #4d4e58 #f7f9fd; drawn layer #f8f9fb #616165 #9999a0 #f3d90b
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#23 30.9–33.1s](shots/shot_023_elements.jpg)

- [crop L1](shots/shot_023_ly_01.jpg) [crop L2](shots/shot_023_ly_02.jpg) · Continuous layer: 34% of the frame moves through the whole shot (x 0%–100%, y 22%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 33.03–33.10s · middle (x 0%–100%, y 0%–100%) · disappears, instant · #222427 · [crop](shots/shot_023_el_01.jpg)
2. 33.03–33.10s · middle (x 27%–69%, y 39%–43%) · changes, instant · #645860 · [crop](shots/shot_023_el_02.jpg)
3. 33.03–33.10s · bottom (x 40%–69%, y 86%–87%) · appears, instant · #645d71 · [crop](shots/shot_023_el_03.jpg)

</details>

<details class="ref"><summary>Motion #24 33.1–38.6s · 4 events</summary>

![#24 33.1–38.6s](shots/shot_024_strip.jpg)

- Ground #0a060c; other main colours #232122 #efd60d #f3f4f6 #bfc0c2; drawn layer #fafafb #f8dc05 #a9a59a #544e2c
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

![#24 33.1–38.6s](shots/shot_024_elements.jpg)

- S1. never moves: shape / text block · x 47%–51%, y 10%–12% · #fefcfe · [crop](shots/shot_024_st_01.jpg)
- S2. never moves: shape / text block · x 27%–31%, y 11%–12% · #fcfcfe · [crop](shots/shot_024_st_02.jpg)
- S3. never moves: shape / text block · x 51%–53%, y 25%–30% · #fefeff · [crop](shots/shot_024_st_03.jpg)
- S4. never moves: shape / text block · x 11%–16%, y 26%–27% · #fde100 · [crop](shots/shot_024_st_04.jpg)
- [crop L1](shots/shot_024_ly_01.jpg) [crop L2](shots/shot_024_ly_02.jpg) · Continuous layer: 5% of the frame moves through the whole shot (x 0%–100%, y 0%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 33.67–33.80s · middle left (x 9%–44%, y 34%–41%) · appears, slides rightward, instant · #fdfcfe · [crop](shots/shot_024_el_01.jpg)
2. 34.33–34.53s · middle (x 9%–100%, y 41%–54%) · appears, slides leftward, linear · #fcdf00 · [crop](shots/shot_024_el_02.jpg)
3. 34.93–35.13s · middle (x 9%–82%, y 10%–62%) · changes, moves rightward, linear · #fcfbfe · [crop](shots/shot_024_el_03.jpg)
4. 36.47–36.60s · middle (x 9%–76%, y 20%–77%) · changes, moves rightward, instant · #dad4a1 · [crop](shots/shot_024_el_04.jpg)

</details>

### Local rebuild

- #12 still image + pan/zoom 0.7s: one image + the measured zoom / pan parameters, rendered straight from ffmpeg

### Edit

- Cut in the order and lengths of the shot list
- Rhythm: 35.8 cuts per minute, 0.83s average live-action shot; 1 camera set-up(s) / location(s); 0 jump cut(s) and 0 punch-in(s) within the same set-up; inserts (screenshots / screen recordings / cards / stock) take 98%; transitions cut×16, flash cut×6, wipe×1

**Transitions**

| Time | Into shot | Transition |
|---|---|---|
| 2.1–2.2s | #3 | flash cut, a few frames |
| 3.4–3.6s | #5 | flash cut, 0.2s |
| 12.6–12.8s | #9 | flash cut, 0.2s |
| 17.8–18.3s | #15 | flash cut, 0.5s |
| 19.1–19.1s | #16 | flash cut, a few frames |
| 19.9–20.3s | #17 | wipe, downwards, 0.4s |
| 29.1–29.4s | #22 | flash cut, 0.2s |

## Appendix

### Shot by shot

Each shot has two parts: what is visible on screen, and how the tools infer it was made (with the basis); remake prompts last. Folded by default.

<details class="ref"><summary>#1 00:00.000–00:01.300 · AI-generated video</summary>

![shot_001](shots/shot_001.jpg)

**Visible on screen** (check against the frames)
- Picture: Hold on the PPT tombstone
- Framing / light: medium close-up; centred; key light frame right, three-quarter front; soft light (wide lit-to-shadow ramp); warm tone
- [AI assistant review] The headline, cursor arrows and grave remain aligned across the hold.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: AI-generated video 67%, live action 14%, 3D render 9% (fused_agent)
- ⚠️ To confirm: AI or live action, to confirm: only a sharpness rhythm, no duplicate frames (re-encodes leave it too) and no AIGC label, needs an image reader
- ⚠️ Disputed: Tools say AI-generated video, the image review says static hold; on the AI / live-action axis the fusion follows the tools (eval-calibrated): check the frames to see whether the review's evidence is really visible
- Material: AI-generated
- Basis (tool measurements, not necessarily visible to the eye):
  - Photographic texture: noise σ=0.80, 375 colours, 12% flat blocks
  - Per-frame sharpness oscillates periodically (period 4 frames, correlation 0.94) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: Source is AI-generated: remake it with a video model; which shots share a call and what it is fed (the source clip, keyframes or first / last frames) depend on the chosen model, see the generation units in the remake plan

</details>

<details class="ref"><summary>#2 00:01.300–00:02.133 · live action; brings in real material (live footage)</summary>

![shot_002](shots/shot_002.jpg)

**Visible on screen** (check against the frames)
- Picture: Rush into the cracked stone
- Camera / lighting: medium close-up; moving camera (gimbal / handheld pan); soft frontal light (flat light); key light frontal (from the camera side; both sides of the subject about equally bright); lighting ratio about 1.2:1 (0.3 stops); soft light (wide lit-to-shadow ramp)
- [AI assistant review] The same cover art expands into radial blur around the crack.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: live action 66%, AI-generated video 23%, 3D render 2% (fused_agent)
- ⚠️ To confirm: Tools say live action, the image review says still image + pan/zoom; on the AI / live-action axis the fusion follows the tools (eval-calibrated): check the frames to see whether the review's evidence is really visible
- ⚠️ Disputed: Tools say live action, the image review says still image + pan/zoom; on the AI / live-action axis the fusion follows the tools (eval-calibrated): check the frames to see whether the review's evidence is really visible
- Material: the user's real material: live footage
- Basis (tool measurements, not necessarily visible to the eye):
  - Photographic texture: noise σ=1.33, 424 colours, 3% flat blocks
  - Temporal noise 2.24, 4% of pixels unchanged frame to frame: sensor noise is present, consistent with live action

- Remake: Source is live action: reshoot per the shooting plan (shot size / camera setup / lighting); it can also be remade with AI instead; real material the user must supply: live footage (whole frame)

</details>

<details class="ref"><summary>#3 00:02.133–00:02.567 · code / template render</summary>

![shot_003](shots/shot_003.jpg)

**Visible on screen** (check against the frames)
- Picture: Wipe to yellow
- [AI assistant review] Jagged black brush shapes stretch across a flat yellow field.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 78%, 2D animation 7%, 3D render 4% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - The picture is large saturated colour fields with almost no material texture (4% fine-texture pixels; footage, AI and 3D renders keep fabric / skin / noise texture): vector / gradient graphics drawn by code
  - Rendered texture: 83% flat colour blocks, 95% of pixels use only 5 colours, 7% axis-aligned edges

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#4 00:02.567–00:03.533 · code / template render</summary>

![shot_004](shots/shot_004.jpg)

**Visible on screen** (check against the frames)
- Picture: Reveal the slide tool
- [AI assistant review] A centered logo gives way to the input panel through a white flash.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 83%, 2D animation 6%, 3D render 3% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - The picture is smooth colour gradients with almost no material texture (3% fine-texture pixels; footage, AI and 3D renders keep fabric / skin / noise texture): vector / gradient graphics drawn by code
  - Rendered texture: 87% flat colour blocks, 95% of pixels use only 3 colours, 23% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 4 frames, correlation 0.69) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#5 00:03.533–00:05.167 · 3D render + code / editor overlays (static graphics)</summary>

![shot_005](shots/shot_005.jpg)

**Visible on screen** (check against the frames)
- Picture: Enter one topic
- Framing / light: medium shot; centred; camera pan / track; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (almost no lit / shadow edge); neutral tone
- [AI assistant review] Korean characters accumulate inside a white field while the controls stay fixed.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 69%, code / template render 24%, AI-generated video 2% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 69% flat colour blocks, 95% of pixels use only 21 colours, 47% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 4 frames, correlation 0.76) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#6 00:05.167–00:09.267 · code / template render</summary>

![shot_006](shots/shot_006.jpg)

**Visible on screen** (check against the frames)
- Picture: Assign slides to agents
- [AI assistant review] Colored pointer labels spread over the empty grid as the outline fills in.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 51%, 3D render 42%, screen recording / screenshot 2% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 74% flat colour blocks, 95% of pixels use only 6 colours, 44% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period None frames, correlation 0.00) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#7 00:09.267–00:10.633 · 3D render + code / editor overlays (static graphics)</summary>

![shot_007](shots/shot_007.jpg)

**Visible on screen** (check against the frames)
- Picture: Follow individual slide builds
- Framing / light: full shot; centred; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (almost no lit / shadow edge); neutral tone
- [AI assistant review] A tight crop tracks the same card edges and changing preview contents.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 50%, code / template render 23%, AI-generated video 19% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 57% flat colour blocks, 95% of pixels use only 95 colours, 56% axis-aligned edges

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#8 00:10.633–00:12.733 · 3D render + code / editor overlays (static graphics)</summary>

![shot_008](shots/shot_008.jpg)

**Visible on screen** (check against the frames)
- Picture: Return to the deck overview
- Framing / light: medium close-up; centred; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (wide lit-to-shadow ramp); warm tone
- [AI assistant review] The tile grid pulls back under a bright flash and a number overlay.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 52%, AI-generated video 23%, code / template render 19% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 49% flat colour blocks, 95% of pixels use only 175 colours, 50% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 2 frames, correlation 0.03) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#9 00:12.733–00:14.367 · code / template render</summary>

![shot_009](shots/shot_009.jpg)

**Visible on screen** (check against the frames)
- Picture: Show the first speed claim
- [AI assistant review] Large white and yellow type reads 10 slides in 7 seconds over a darkened grid.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 73%, 2D animation 12%, 3D render 10% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 56% flat colour blocks, 95% of pixels use only 13 colours, 57% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 4 frames, correlation 0.97) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#10 00:14.367–00:15.000 · code / template render</summary>

![shot_010](shots/shot_010.jpg)

**Visible on screen** (check against the frames)
- Picture: Inspect slides 1–2
- [AI assistant review] A black cover and yellow coin diagram settle into two stacked panels.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 60%, 3D render 32%, screen recording / screenshot 3% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 69% flat colour blocks, 95% of pixels use only 21 colours, 60% axis-aligned edges

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#11 00:15.000–00:15.633 · 3D render + code / editor overlays (static graphics)</summary>

![shot_011](shots/shot_011.jpg)

**Visible on screen** (check against the frames)
- Picture: Inspect slides 3–4
- Framing / light: medium shot; centred; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (almost no lit / shadow edge); warm tone
- [AI assistant review] Two light slides show a conversation and a money bag diagram.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 51%, code / template render 41%, AI-generated video 2% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 65% flat colour blocks, 95% of pixels use only 26 colours, 59% axis-aligned edges

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#12 00:15.633–00:16.300 · still image + pan/zoom (designed / rendered graphic) + code / editor overlays (static graphics)</summary>

![shot_012](shots/shot_012.jpg)

**Visible on screen** (check against the frames)
- Picture: Inspect slides 5–6
- [AI assistant review] The upper dark bar chart and lower checklist move together into place.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: still image + pan/zoom 70%, screen recording / screenshot 20%, AI-generated video 3% (fused_agent)
- Still source: graphic
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Whole frame moves as one rigid transform (100% inliers, 0.07px residual, no local motion) → pan/zoom on a still image: zoom +0.7%/s, pan 4px/s
  - Rendered texture: 63% flat colour blocks, 95% of pixels use only 30 colours, 53% axis-aligned edges

- Remake: Still-image move: one image + the measured zoom / pan parameters, reproduced exactly with local ffmpeg

</details>

<details class="ref"><summary>#13 00:16.300–00:17.133 · 3D render + code / editor overlays (static graphics)</summary>

![shot_013](shots/shot_013.jpg)

**Visible on screen** (check against the frames)
- Picture: Inspect slides 7–8
- Framing / light: medium shot; centred; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (almost no lit / shadow edge); warm tone
- [AI assistant review] A three-column layout sits above three large numeric callouts.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 58%, code / template render 34%, AI-generated video 2% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 62% flat colour blocks, 95% of pixels use only 30 colours, 56% axis-aligned edges

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#14 00:17.133–00:17.800 · 3D render + code / editor overlays (static graphics)</summary>

![shot_014](shots/shot_014.jpg)

**Visible on screen** (check against the frames)
- Picture: Inspect slides 9–10
- Framing / light: medium shot; centred; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (almost no lit / shadow edge); warm tone
- [AI assistant review] Four milestones appear above a yellow closing slide.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 54%, code / template render 38%, AI-generated video 2% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 66% flat colour blocks, 95% of pixels use only 22 colours, 52% axis-aligned edges

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#15 00:17.800–00:19.067 · 3D render + code / editor overlays (static graphics)</summary>

![shot_015](shots/shot_015.jpg)

**Visible on screen** (check against the frames)
- Picture: Select PPT download
- Framing / light: full shot; right of centre; camera push-in; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (almost no lit / shadow edge); warm tone
- [AI assistant review] A circular highlight targets the export control above the grid.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 66%, code / template render 23%, AI-generated video 5% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 54% flat colour blocks, 95% of pixels use only 51 colours, 49% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 4 frames, correlation 0.61) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#16 00:19.067–00:20.167 · 3D render + code / editor overlays (static graphics)</summary>

![shot_016](shots/shot_016.jpg)

**Visible on screen** (check against the frames)
- Picture: Open the exported deck
- Framing / light: medium close-up; left of centre; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (wide lit-to-shadow ramp); cool tone
- [AI assistant review] PowerPoint shows a thumbnail rail and the same cover in its editing canvas.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 66%, code / template render 26%, AI-generated video 2% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 62% flat colour blocks, 95% of pixels use only 30 colours, 59% axis-aligned edges

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#17 00:20.167–00:23.167 · screen recording / screenshot; brings in real material (screen recording)</summary>

![shot_017](shots/shot_017.jpg)

**Visible on screen** (check against the frames)
- Picture: Edit the title
- [AI assistant review] The text selection changes inside the cover while the ribbon stays fixed.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: screen recording / screenshot 52%, code / template render 27%, 3D render 9% (fused_agent)
- Material: the user's real material: screen recording
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 64% flat colour blocks, 95% of pixels use only 18 colours, 60% axis-aligned edges

- Remake: Screen recording / screenshot: rebuild from a real screen recording or web screenshot; real material the user must supply: screen recording (whole frame)

</details>

<details class="ref"><summary>#18 00:23.167–00:25.300 · AI-generated video + code / editor overlays (static graphics)</summary>

![shot_018](shots/shot_018.jpg)

**Visible on screen** (check against the frames)
- Picture: Expand to nine projects
- Framing / light: medium shot; centred; key light frontal (from the camera side; both sides of the subject about equally bright); soft light (wide lit-to-shadow ramp); cool tone
- [AI assistant review] A single workspace pulls back to reveal a wall of nine differently colored decks.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: AI-generated video 42%, 3D render 30%, code / template render 21% (fused_agent)
- ⚠️ To confirm: AI or live action, to confirm: only a sharpness rhythm, no duplicate frames (re-encodes leave it too) and no AIGC label, needs an image reader
- ⚠️ Disputed: Tools say AI-generated video, the image review says screen recording / screenshot; on the AI / live-action axis the fusion follows the tools (eval-calibrated): check the frames to see whether the review's evidence is really visible
- Material: AI-generated
- Basis (tool measurements, not necessarily visible to the eye):
  - Per-frame sharpness oscillates periodically (period 2 frames, correlation 0.09) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: Source is AI-generated: remake it with a video model; which shots share a call and what it is fed (the source clip, keyframes or first / last frames) depend on the chosen model, see the generation units in the remake plan

</details>

<details class="ref"><summary>#19 00:25.300–00:27.267 · 3D render + code / editor overlays (static graphics)</summary>

![shot_019](shots/shot_019.jpg)

**Visible on screen** (check against the frames)
- Picture: Inspect concurrent builds
- Framing / light: medium shot; left of centre; key light frame right, three-quarter front; soft light (wide lit-to-shadow ramp); neutral tone
- [AI assistant review] The crop moves across separate panels with individual timers.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 45%, AI-generated video 28%, code / template render 17% (fused_agent)
- Material: rendered by the creator

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#20 00:27.267–00:28.567 · 3D render + code / editor overlays (static graphics)</summary>

![shot_020](shots/shot_020.jpg)

**Visible on screen** (check against the frames)
- Picture: Pan across the wall
- Framing / light: medium shot; left of centre; key light frontal (from the camera side; both sides of the subject about equally bright); hard light (sharp shadow edge); cool tone
- [AI assistant review] The neighboring decks slide past the crop with directional blur.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 50%, AI-generated video 28%, code / template render 15% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Per-frame sharpness oscillates periodically (period 6 frames, correlation 0.73) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#21 00:28.567–00:29.233 · 3D render</summary>

![shot_021](shots/shot_021.jpg)

**Visible on screen** (check against the frames)
- Picture: Pull back for the second count
- Framing / light: medium shot; left of centre; camera pull-out; key light frame right, three-quarter front; soft light (wide lit-to-shadow ramp); cool tone
- [AI assistant review] Multiple deck panels shrink beneath a bright transition.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: 3D render 36%, AI-generated video 34%, code / template render 14% (fused_agent)
- Material: rendered by the creator

- Remake: 3D render: a video model gives an approximation (see the generation units); for precise multiple angles, model in 3D and render in Blender

</details>

<details class="ref"><summary>#22 00:29.233–00:30.900 · code / template render</summary>

![shot_022](shots/shot_022.jpg)

**Visible on screen** (check against the frames)
- Picture: Show the second speed claim
- [AI assistant review] Large type reads 90 slides in 11 seconds over the darkened wall.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 72%, 2D animation 12%, 3D render 10% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 34% flat colour blocks, 95% of pixels use only 30 colours, 65% axis-aligned edges
  - Per-frame sharpness oscillates periodically (period 4 frames, correlation 0.63) with no duplicate frames: frame interpolation / rate conversion, or just the rhythm of a re-encode (transcodes whose platform tags were stripped show it too); not enough on its own to call AI

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

<details class="ref"><summary>#23 00:30.900–00:33.067 · screen recording / screenshot; brings in real material (screen recording)</summary>

![shot_023](shots/shot_023.jpg)

**Visible on screen** (check against the frames)
- Picture: Show account settings
- [AI assistant review] The dark settings panel contains a ChatGPT connection control.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: screen recording / screenshot 56%, code / template render 28%, 3D render 6% (fused_agent)
- Material: the user's real material: screen recording
- Basis (tool measurements, not necessarily visible to the eye):
  - Rendered texture: 63% flat colour blocks, 95% of pixels use only 16 colours, 42% axis-aligned edges
  - Dense fine high-frequency detail on a flat background (small text / UI), looks like a screenshot or document

- Remake: Screen recording / screenshot: rebuild from a real screen recording or web screenshot; real material the user must supply: screen recording (whole frame)

</details>

<details class="ref"><summary>#24 00:33.067–00:38.600 · code / template render</summary>

![shot_024](shots/shot_024.jpg)

**Visible on screen** (check against the frames)
- Picture: Ask for a follow and keyword comment
- [AI assistant review] Successive lines appear over a dim grid with 슬라이드 emphasized in yellow.

**How it was made, as inferred by the tools** (inferred, not seen)
- Inference: code / template render 79%, 2D animation 7%, 3D render 4% (fused_agent)
- Material: rendered by the creator
- Basis (tool measurements, not necessarily visible to the eye):
  - 83% of adjacent frames are exact duplicates, only local elements move (typical of template / motion-graphics animation, or a hold with local motion)
  - Rendered texture: 16% flat colour blocks, 95% of pixels use only 22 colours, 65% axis-aligned edges

- Remake: Code render: have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code from the rhythm, key frames and layout, optionally on an HTML video framework such as HyperFrames or Remotion; 100% controllable, no video model needed

</details>

### Metadata clues

- Encoder: `AVC Coding`

### Notes

- Deterministic forensics is reliable on motion, whole-frame pan/zoom, rendered texture and 24→30 fps conversion; telling live action from AI from 3D needs image reading (a VLM or an AI assistant's review), and a look at the frames yourself.
- Platform transcoding usually strips metadata; missing metadata proves nothing.
- The full data is in `breakdown.json`; the package for models starts at `VIDEO.md`.

---

Made with [REA-VIDEO](https://github.com/JuneYaooo/rea-video) · https://github.com/JuneYaooo/rea-video
