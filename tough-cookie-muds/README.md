# tough-cookie-muds — 국립중앙박물관 뮷즈(MU:DS) 홍보 영상

- **Source:** https://www.threads.com/@tough_cookie_art/post/Dgon0EJDd3X
- **Author:** 채원남 (@tough_cookie_art, AI Artist & Editor), posted 2026-12-06 21:00
- **Caption:** "국립중앙박물관 뮷즈(MU:DS) 홍보 영상 작업했어 🏛 유물의 형태와 빛깔이 일상의 물건이 되는 순간을 AI로 담았어. 너희는 뮷즈 중에 뭐 갖고 있어? 아니면 제일 갖고 싶은 거 있어?"
- **Video:** 1280×720, 24fps, 125.04s, 16:9, H.264 + AAC
- **Views:** 2.7k, likes 53 (at time of analysis, 2026-12-07)
- **Analysis:** rea-video 0.1.0, deterministic decompose + frame review by eye, VLM off. See `VIDEO.md` and `report.html`.
- **Verdict:** 26 shots. No shot can be positively assigned to live-action capture.
  - AI video: 13 shots (56% of duration, tool) — the tool's top label on most artifact close-ups; frames look like AI-generated or AI-animated artifact photos
  - 3D render: 7 shots (22% of duration, tool) — the tool's label on several artifact shots; by eye these read as AI video / animated photos, so the 3D share is likely overstated
  - Code / template render: 3 shots (14% of duration) — particle morphs (#22, #23, #25)
  - Live action: 2 shots (8% of duration, tool, to confirm) — #18 gold brushstroke on black paper, #20 printed fabric in sunlight; both are plausibly real filmed material
  - Still image + pan/zoom: 1 shot (0.3s) — #14 sun flare through branches
  - Tool confidence is low overall (0.458); every label above is an inference, not a fact. The creator says the film was "AI로 담았어" (made with AI).

## What it says

The film's structure is a repeated pair: a museum artifact, then the everyday MU:DS product its shape and colour became.

1. Misty mountain dawn → the Sacred Bell of King Seongdeok (선덕대왕신종, 국립경주박물관)
2. Silver ewer with stand (받침 있는 은잔) → bronze seven-knobbed ornament (가지방울, 국립광주박물관) → its crown motif on a white fabric pouch → gilt-bronze crown (금동관, 국립나주박물관)
3. Animal-head vessel and carved stone (국립김해박물관) → a white fabric placemat printed with artifact line drawings
4. Small round vessel in a white room → red silk robe with lotus-and-crane embroidery → sun flare → a woman in golden-hour light → a brush painting ink on paper
5. Gold calligraphy on black paper (석봉진적첩, 국립전주박물관) → the same calligraphy on a black folding fan → a printed cloth of Jeju stone statues (동자석)
6. Stone child-monk close-up → the full rough stone arhat (청령사 터 오백나한상, 국립춘천박물관) → particles → gilt-bronze reliquary (금동사리함) close-up → particles → a glowing sword in a starry night sky (사인참사검, 국립청주박물관) → MU:DS logo on black

On-screen captions name each artifact and its home museum (bottom right, small serif type). They are composited in the edit, not generated.

## Sound

No voice or narration. Music bed ~150 BPM, C major, runs 98% of the duration (stock library leaning, to confirm). Two sound effects: a ding at 103.7s and a pop at 119.8s.

## How to remake it

- **Artifact shots:** one short AI clip per artifact — a single slow camera move (push-in or pull-out) over a photographic-looking artifact, warm sunlight, shallow depth of field. Keep the camera fixed otherwise and the action to one movement.
- **Product shots (#7, #11, #19, #20):** the same treatment on the everyday object — fabric pouch, placemat, folding fan, printed cloth — with the artifact's motif visible.
- **Particle shots (#22, #23, #25):** rebuild in code (Three.js particle system / Remotion), not video generation. Gold-brown particles morph between the statue, the reliquary surface and the sword.
- **Captions, logo:** composite in the edit, do not generate them. The final MU:DS logo card is a black frame with the logo — an edit element.
- **Audio:** a calm ~150 BPM bed under the whole film, no voice.

See `prompts.md` for the shot-by-shot generation prompts.
