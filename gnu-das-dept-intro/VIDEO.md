---
videomd: 1
name: dept-intro
description: 'A day in Seongnam through one woman''s eyes: robot coffee, autonomous shuttle, AI road management, semiconductor research, the traditional market, a drone light show. Made with (inferred): AI-generated video 77%, code / template render 22%, 3D render 1%'
source:
  file: dept-intro.mp4
  sha256: fbfcdc357b906581394dddca7061bce8a67b5aa245b3a57f9f257ef95ffef40e
  duration: 171.38
  size: 1276x720
  fps: 30.0
  aspect: '16:9'
shots: 63
lang: en
made_mix:
  ai_video: 0.769
  code_render: 0.223
  cg_3d: 0.008
confidence: 0.81
readers:
- tools
- agent
open_questions: 4
generator:
  name: rea-video
  version: 0.1.0
---

# dept-intro.mp4

## Frame-reviewed production breakdown

The 63 intervals are detector units. The detector split on graphic pops, not only on real cuts: shots 004–012 are one continuous walking clip with animated overlays, 023–025 one continuous swoop transition, 040–041 one study-hall clip, and 062–063 one end-card dissolve. Distinct generation units are about 51. By principal visual treatment, 54 are AI video, 8 are code / motion-graphics renders, and 1 is a probable 3D render. No interval can be positively assigned to live-action capture. The two intervals the detector called live action (056, 057) show the same AI look as the rest — wet-street stylisation, the same character language, no camera or lighting evidence of a real shoot. Rendering software, code use and model identity are unknown; the author only says "마기2" is a good choice when characters do not speak lines directly. Frames were reviewed directly after deterministic decomposition with the VLM disabled. No speech transcription was performed (ASR not installed in the rea-video environment).

Evidence includes first and last frames from every interval. The on-screen captions are direct evidence where legible. Rebuild steps are proposals.

| Shot | Seconds | Scene | Visual verdict | Evidence | How to rebuild |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.00–3.00 | Woman in hallway | AI video | Same grey-suited woman as the whole film, smiling at camera, soft AI skin and light. | Generate one clip: woman in grey suit walks toward camera down a bright office hallway, smiles. Fixed camera. |
| 2 | 3.00–6.57 | Steps, delivery robot | AI video | Woman stands on building steps, white delivery robot waits below, golden-hour light, caption "모닝 커피를". | Generate: woman on steps looking down at a small white delivery robot on the pavement, warm morning light. |
| 3 | 6.57–9.27 | Robot compartment | AI video | Top-down into the robot's open compartment, three coffee cups, one is taken during the shot. | Generate: top-down view into a delivery robot's compartment with three lidded coffee cups; one cup lifts out. |
| 4–12 | 9.27–13.47 | Walking with coffee | AI video (one clip) | One continuous walk past the building entrance; the detector split on overlay pops: a yellow arrow (005), caption fragments (006), a white outline around the woman (007), a frame graphic (009), a halftone frame effect (011). The walk, light and robot never change. | Generate one 4-second clip: woman in grey suit walks left to right past a building entrance drinking coffee, delivery robot parked behind her, late-afternoon sun. Add the arrow, outline, halftone frame and caption "당차게 시작하는 하루의 발걸음" in the edit. |
| 13 | 13.47–15.17 | Robot wheels | AI video | Low close-up of the robot's wheels rolling, caption "그 발걸음 위에,". | Generate: low close-up of a small white delivery robot's wheels rolling over paving stones. |
| 14 | 15.17–17.47 | Shuttle wheel | AI video | Front wheel of a white shuttle van in motion, caption "성남형 자율주행 셔틀". | Generate: close-up of a white van's front wheel turning while driving, city street behind. |
| 15 | 17.47–18.97 | Shuttle interior | AI video | Empty driver seat and steering wheel of the shuttle, caption "출퇴근 메이트가". | Generate: interior of a driverless shuttle, empty grey driver seat and steering wheel, daylight through windows. |
| 16 | 18.97–22.73 | Woman in shuttle | AI video | The same woman seated by the window holding a coffee cup, looking out at passing streets. | Generate: woman in grey suit sits by the window of a moving shuttle holding a paper coffee cup, gazing out, city passing by. |
| 17 | 22.73–24.57 | Shuttle sensor | AI video | Low close-up of the shuttle's front bumper and small camera sensor. | Generate: low close-up of a white van's front bumper with a small round camera sensor. |
| 18 | 24.57–30.00 | Empty road POV | AI video | Forward view down an empty tree-lined city road, caption "AI 도로관리 / Road Anomaly Detection". | Generate: forward driving view down an empty city road lined with yellow autumn trees, morning light. |
| 19 | 30.00–31.30 | Shuttle driving away | AI video | Rear three-quarter of the white shuttle driving away down the road. | Generate: white shuttle van driving away down a city road, rear three-quarter view. |
| 20 | 31.30–33.07 | Woman at monitor | AI video | Woman at a desk looking at a curved monitor showing a 3D city, caption "언제나 아주 높은 곳에서,". | Generate: woman at an office desk in profile, looking at a curved monitor displaying a 3D city model, city view through the window. |
| 21 | 33.07–37.27 | Aerial city | AI video | Aerial view of a city with river and apartment blocks — the monitor's 3D city shown full screen. | Generate: slow aerial push over a riverside city of apartment blocks in daylight. |
| 22 | 37.27–38.67 | 3D city model | 3D render — tentative | Clean geometric white building blocks on a grey base, a digital-twin look with no photographic texture. | Build a simple 3D city model: white extruded blocks on a grey plane, top-down angled view, slow push-in. |
| 23–25 | 38.67–52.47 | Swoop transition | AI video (one sequence) | One continuous fast blurred swoop: streaked buildings (023), a dark tunnel drive (024), a blurred roadside with a "D 2.1 m" measurement label (025). No clean cut between them. | Generate one fast swoop: motion-blurred drive through city and tunnel, ending on a blurred roadside. Add the measurement label in the edit. |
| 26 | 52.47–55.90 | Desk, tunnel monitor | AI video | Desk with monitors; the main monitor shows a tunnel cross-section with a crack and point cloud. The desk scene is AI video, the screen content is a data graphic. | Generate: office desk with two monitors and a plant, main monitor showing a dark tunnel scan. Composite the scan graphic on the screen in the edit. |
| 27 | 55.90–59.67 | Tunnel scan monitor | Code render / motion graphics | The monitor fills the frame: tunnel cross-section, crack, point cloud, readouts "GL -1.8 m", "Ø 1,800 mm", "835 × 608 mm". A vector data visualisation, not a filmed scene. | Build in code: dark panel, dotted point cloud, tunnel cross-section with a crack, measurement readouts in a corner. |
| 28 | 59.67–62.73 | Office wide | AI video | Wide office in warm evening light, staff at desks, the woman at her desk. | Generate: wide office interior at golden hour, rows of desks, staff working, large windows. |
| 29 | 62.73–63.77 | Desk close-up | AI video | Close-up of a desk corner: small plant, sunlight, coffee cup, bag strap. | Generate: close-up of a sunlit office desk corner with a small potted plant and a coffee cup. |
| 30 | 63.77–67.10 | Woman at window | AI video | The woman from behind at a tall window looking over the city, caption "우리의". | Generate: woman in grey suit from behind at a tall office window, city view beyond, still. |
| 31 | 67.10–71.73 | Aerial empty lot | AI video | Aerial view of a large empty lot with a red arrow drawn on it, caption "상상을", ending in a zoom-blur. | Generate: aerial view of a large empty city lot, slow push-in ending in a fast zoom blur. Add the red arrow in the edit. |
| 32 | 71.73–74.43 | Glass office building | AI video | Modern glass office building exterior with trees and lawn. | Generate: modern glass office building exterior, trees in front, blue sky, static camera. |
| 33 | 74.43–77.60 | Lab dollhouse | AI video (3D-cutaway style) | A building cut open like a dollhouse showing lab floors with tiny workers, caption "손끝만 한 아이디어에, 세상의". | Generate: cross-section view of a lab building with visible floors and tiny workers, warm interior light. |
| 34 | 77.60–79.40 | Server room | AI video | Aisle between server racks, caption "세상의 심장을". | Generate: aisle between dark server racks in a data centre, cool light, slow push-in. |
| 35 | 79.40–81.30 | Chip close-up | AI video | Fingers placing a chip on a green circuit board, caption "심장을 엮는". | Generate: extreme close-up of fingers placing a square chip on a green circuit board. |
| 36 | 81.30–83.50 | Lab fist bump | AI video | Two lab workers in navy uniforms fist-bumping and smiling at a bench. | Generate: two lab workers in navy uniforms fist-bump and smile at each other, lab bench behind. |
| 37 | 83.50–86.77 | KAIST building | AI video | Wide exterior of a modern white university building, caption "KAIST 김재철AI대학원 성남". | Generate: wide exterior of a modern white university building, lawn and trees, blue sky. |
| 38 | 86.77–88.97 | Building facade | AI video | Close-up of a white building facade with vertical fins, people on a balcony. | Generate: close-up of a white modern building facade with vertical fins, two people on a balcony. |
| 39 | 88.97–90.10 | Study hall wide | AI video | Bright study hall, students at long wooden tables, glass staircase behind. | Generate: wide bright study hall, students at long tables, glass staircase in the background. |
| 40–41 | 90.10–91.17 | Study hall, pillar | AI video (one clip) | One continuous shot past a pillar, students studying; the detector split when the caption "질문 하나가" faded in. | Generate one clip: study hall seen past a white pillar, students at tables, warm evening light. Add the caption in the edit. |
| 42 | 91.17–92.90 | Writing hands | AI video | Close-up of hands writing in a notebook beside a mug, caption "질문 하나가 미래가". | Generate: close-up of hands writing in a notebook with a pen, white mug beside, warm light. |
| 43 | 92.90–95.33 | Park at sunset | AI video | The woman walking away down a park path into the sunset. | Generate: woman in grey suit walking away down a tree-lined park path at sunset. |
| 44 | 95.33–99.30 | Woman in market | AI video | The woman turns and smiles in a traditional market aisle. | Generate: woman in grey suit turning to smile in a traditional market aisle, stalls on both sides. |
| 45 | 99.30–103.30 | Market, caption | AI video | The woman standing in the market, caption "슬쩍 나눠 드는" and a "모란민속5일장 / Moran Traditional Market" label. | Generate: woman in grey suit standing in a traditional market aisle at golden hour, stalls with produce. Add captions in the edit. |
| 46 | 103.30–109.17 | Elderly vendor | AI video | Close-up of an elderly market vendor smiling. | Generate: close-up of a smiling elderly woman market vendor in a vest, market stalls blurred behind. |
| 47 | 109.17–113.83 | Robot in market | AI video | The woman and the white delivery robot in the market aisle. | Generate: woman in grey suit and a small white delivery robot in a traditional market aisle, golden hour. |
| 48 | 113.83–116.50 | Looking at night sky | AI video | The woman looking up at the night sky, a crowd behind her, caption "해가 지면, 밤하늘까지". | Generate: woman in grey suit looking up at the night sky, blurred crowd behind, purple evening light. |
| 49 | 116.50–119.40 | Eye close-up | AI video | Extreme close-up of an eye with the drone-show mascot reflected in the iris, caption "해가 지면, 밤하늘까지 무대가 되고,". | Generate: extreme close-up of a woman's eye, a glowing cartoon mascot reflected in the iris. |
| 50 | 119.40–124.37 | Drone mascot | Code render / motion graphics | A cute mascot character drawn in drone lights over a river at night. A programmed light formation, not a filmed scene. | Build in code: a mascot shape made of glowing dots on a dark night sky over a river. |
| 51 | 124.37–128.80 | Drone butterfly | Code render / motion graphics | A butterfly drawn in blue-green drone lights over the river. | Build in code: a butterfly shape made of glowing dots, blue and green, over a dark river. |
| 52 | 128.80–136.30 | Drone text | Code render / motion graphics | Drone lights spelling "대한민국 기술, 성남" with fireworks. | Build in code: glowing dotted Korean text in the night sky with firework bursts. |
| 53 | 136.30–137.83 | Robot factory | AI video | Factory floor with robot arms on a line, caption "제조 AX / Manufacturing AX". | Generate: factory floor with white robot arms on an assembly line, bright clean light. |
| 54 | 137.83–139.63 | Quantum computer | AI video | A golden quantum-computer chandelier, caption "차원을 여는 빛까지". | Generate: golden layered quantum computer chandelier in a dark room, slow push-in. |
| 55 | 139.63–142.40 | Auditorium | AI video | A speaker on stage in a wood-panelled auditorium full of seated people. | Generate: wide auditorium, speaker on stage, rows of seated audience, warm wood panels. |
| 56 | 142.40–144.17 | Rainy street | AI video — tentative | A person in a yellow raincoat with an umbrella crossing a wet street, car headlights, caption "빗속의 작은 걸음까지,". The detector called this live action; the wet-street stylisation and the film's otherwise all-AI look say AI video. | Generate: rainy city street at dusk, a person in a yellow raincoat with an umbrella at a crosswalk, car headlights reflecting on wet asphalt. |
| 57 | 144.17–146.93 | Drone under bridge | AI video — tentative | A quadcopter drone hovering under a bridge over reeds, caption "내일을 먼저 커 두는". Same reasoning as 056: the detector's live-action call is not supported by any real-shoot evidence. | Generate: quadcopter drone hovering under a concrete bridge over a reed field at golden hour. |
| 58 | 146.93–149.27 | Robot arm lab | AI video | A robot arm over a lab table with coloured blocks. | Generate: white robot arm over a lab table with coloured hexagonal blocks, bright lab. |
| 59 | 149.27–151.63 | Seongnam outline, dark | Code render / motion graphics | A glowing outline of Seongnam on a dark blue field with a single dot. | Build in code: a glowing city-boundary outline on dark blue, one dot marking the centre. |
| 60 | 151.63–162.27 | Seongnam outline, light | Code render / motion graphics | The same outline on a light map, arcs spreading out, OpenStreetMap attribution in the corner. | Build in code: city outline on a light map, animated arcs spreading from the centre dot. |
| 61 | 162.27–166.20 | World map arcs | Code render / motion graphics | A world map with arcs fanning out from Seongnam, caption "기술이". | Build in code: world map, arcs fanning out from one point in East Asia. |
| 62–63 | 166.20–171.27 | End card | AI video + code render (mixed transition) | The woman at night with city bokeh, then a dissolve to the dark-blue end card: logo and "성남시 AI반도체과 / AI SEMICONDUCTOR DIVISION, SEONGNAM CITY". | Generate one clip: woman in grey suit at night with city bokeh behind, smiling. Dissolve to a dark-blue end card with the agency logo and name in the edit. |


**Verdict** (inferred): Mixed production: AI-generated video 77% + code / template render 22% + 3D render 1% (by duration); overlays: animated outlines, arrows, halftone frames, captions (composited in the edit); audio: voice + music (no transcription performed; BPM not measured); packaging: Korean captions throughout, small English sub-captions on the tech labels, end card with agency logo.
**What it says**: A day in Seongnam through one woman's eyes — robot coffee, autonomous shuttle, AI road management, semiconductor research, the traditional market, a drone light show — closing on the client, 성남시 AI반도체과.
**Made with** (inferred, by duration): AI-generated video 77%, code / template render 22%, 3D render 1%
**Remake**: 54 AI video shots → about 51 generation units (after merging the over-segmented detector units); code render / screen capture 8 shots → 1 code project (maps, drone show, tunnel scan, end card); 1 tentative 3D shot → a simple city model.

## Next steps

- Remake: generate the AI units from `prompts.md` with a consistent character reference (grey suit, short black hair, same face) and fixed cameras; build the code units in HyperFrames / Remotion; composite all Korean captions and the end card in the edit.
- The detector over-segments on graphic pops: merge 004–012, 023–025, 040–041 and 062–063 before planning generation calls.

## Open questions

- Shot #22 (37.27–38.67s): 3D render or AI video of a 3D model — the clean geometric look suggests a real 3D model, but an AI generator could produce the same frame. Tentative.
- Shots #56–57 (142.40–146.93s): the detector called these live action. No real-shoot evidence supports that; the film is otherwise entirely AI. Tentative AI video.
- Shot #26 (52.47–55.90s): the desk scene is AI video, but the monitor content is a code-rendered data graphic. The principal treatment is the desk scene.
- "마기2" in the author's caption: the author names it as the tool used when characters do not speak lines directly. The exact product behind the name was not identified here.

## How to read

- One shot per line: `#<n> start-end (s) | key value | …`. A key ending in `~` is the tools' inference; keys without it are visible on screen or measured directly.
- `story` job in the story and the point · `seen` what is on screen · `act` acting (emotion, strength, face) · `camera` camera move · `overlay` overlays · `made~` how it was made (inferred) · `material~` where the material came from (inferred) · `remake` remake route · `flag` needs a second look
- Full detail for a shot is in the table above; frames were reviewed directly (first and last frame of every interval).
- What is "seen" can be checked against the frames; what is "inferred" is the reviewers' judgement, with the basis in each shot row. When they disagree, trust the frames.

## Run notes

- First run: `rea-video decompose dept-intro.mp4 -o rea --no-vlm --lang en --ocr-lang ko` (full defaults). It detected 63 shots and classified all of them, but stalled for 30+ minutes in the silent post-classification step (past the stems separation) and was killed; no `breakdown.json` / `VIDEO.md` / `report.html` was produced from it. The shot list, detector verdicts and frames in `rea/` are from that run.
- Second run: same command with `--no-stems --no-asr --no-speakers --no-moments` (`-o rea2`). It re-detected the same 63 shots, then was killed when the VM/runtime restarted.
- Third run: same light command (`-o rea3`) was started after the restart and was still running when this entry was pushed. Detector verdicts in this file are from the first run; the frame review is the author's own. If the third run completes, `report.html` will be added in a follow-up commit.
