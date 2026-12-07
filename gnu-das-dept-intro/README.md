# gnu-das-dept-intro — 성남시 AI반도체과 소개영상 (과 소개영상)

- **Source:** https://www.threads.com/@g.nu.das/post/DgoKIXzknuI
- **Author:** GnuDaS (@g.nu.das, 프로필 소개 "영상만드는 토목공무원"), posted 2026-12-06 16:42
- **Caption:** "홍보부서 아닌 공무원도 할 수 있다! 과장님 요청으로 만들어본 우리 과 소개영상! 뭔가 잘 되면 내년에 국제행사에서도 써 줄 수도 있대서 나름 주말 동안 힘주고 만들어봤다 확실히 캐릭터들이 직접 대사 뱉는 게 아니면 이제는 마기2는 완전 괜찮은 선택지인 것 같다ㅎㅎㅎ"
- **Video:** 1276×720, 30fps, 171.38s, 16:9, H.264 + AAC, 30,098,622 bytes
- **Analysis:** rea-video 0.1.0, deterministic decompose, VLM off, frame review by eye. See `VIDEO.md`.
- **Verdict:** 63 detector shots. No shot can be positively assigned to live-action capture.
  - AI video: 54 shots (131.8s, 76.9%)
  - Code render / motion graphics: 8 shots (38.1s, 22.3%)
  - 3D render (tentative): 1 shot (1.4s, 0.8%)
  - Mix by duration: AI video 77%, code render 22%, 3D render 1%
- **Over-segmentation note:** the detector split on graphic pops, not real cuts. Shots 004–012 are one continuous walking clip, 023–025 one continuous swoop transition, 040–041 one study-hall clip, 062–063 one end-card dissolve. Distinct generation units ≈ 51.

## What it says

A day in Seongnam through one woman's eyes: morning coffee delivered by robot, the autonomous shuttle to work, AI road management, the city's semiconductor and AI research (KAIST, labs, chip, quantum computer, robot factory), the traditional market, and a drone light show at night. The end card names the client: 성남시 AI반도체과 (AI Semiconductor Division, Seongnam City).

## How to remake it

- **AI shots (people, places, vehicles):** one short AI clip per action, same character reference throughout (grey suit, short black hair, same face). Keep the camera fixed or on a slow move; one action per clip.
- **Map / drone-show / monitor shots:** rebuild in code (HyperFrames / Remotion). The Seongnam outline map, the world-map arcs, the drone-show shapes and the tunnel-scan monitor are all vector/data graphics, not video.
- **Years, numbers, captions, end card:** composite in the edit, do not generate them.
- **Audio:** voice + music 132.5 BPM (measured; leaning stock library music, to confirm). No transcription was performed (ASR not installed).

See `prompts.md` for the shot-by-shot generation prompts.
