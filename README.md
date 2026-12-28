# video-prompt

Reference videos, torn apart with [rea-video](https://github.com/JuneYaooo/rea-video) and rebuilt as reusable video-generation prompts.

## How it works

1. Share a reference video (Threads link is fine).
2. Download the video, run `rea-video decompose` on it.
3. Read the frames, judge each shot: live action / AI video / 3D render / motion graphics / code render.
4. Write a generation prompt per shot (or per generation unit) in `prompts.md`.
5. Push. One folder per video.

## Entries

| Folder | Source | Shots | Mix |
| --- | --- | --- | --- |
| `changil-intro/` | Threads @changil.k — 중부지방국세청 인트로 영상 (2026-12-05) | 38 | code/template 53%, AI video 34%, 3D render 13% |
| `director-kyum-ocean-foundation/` | Threads @director_kyum — 한국해양재단 브랜딩필름 (2026-12-06) | 11 | AI video 95%, code render 5% (Seedance 2.5) |
| `gnu-das-dept-intro/` | Threads @g.nu.das — 성남시 AI반도체과 소개영상 (2026-12-06) | 63 | AI video 77%, code render 22%, 3D render 1% |
| `tough-cookie-muds/` | Threads @tough_cookie_art — 국립중앙박물관 뮷즈(MU:DS) 홍보 영상 (2026-12-06) | 26 | AI video 56%, 3D render 22%, code render 14%, live action 8% (to confirm) |
| `ateez-bad/` | YouTube KQ ENTERTAINMENT — ATEEZ 'BAD' Official MV (2026-06-26) | 168 | live action 97%, graphic cards 3% |
| `changil-gyeonggi-intro/` | Threads @changil.k — 일자리정책 발전 프로그램 강의 인트로 (2026-12-15) | 24 | AI video 92%, code render 8% (end-card AI disclosure) |
| `wonderstory-jagae-newyear/` | Threads @wonderstory_art — 디지털 자개 아트 2027 새해 축전 (2026-12-20) | 1 | AI illustration animation 100% |
| [gptaku-slide-agent](gptaku-slide-agent/) | Threads @gptaku_ai — Insane Slide demo (2026-12-28) | 24 | UI demo, slide montage and motion graphics |

## Folder layout

```
<slug>/
  README.md     # source, stats, verdict
  VIDEO.md      # full rea-video breakdown
  prompts.md    # shot-by-shot generation prompts
```

## Notes

- Prompts are in English (Veo / Flow / MiniMax style). Korean on-screen text is composited in the edit, not generated.
- Where the original labels a shot "AI 재현", the prompt rebuilds it as an AI shot. Where it is a map / card / tunnel, rebuild it in code (HyperFrames / Remotion) rather than generating video.
- No original video files are committed. Only analysis and prompts.
