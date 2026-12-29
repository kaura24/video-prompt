---
videomd: 1
part: timeline
shots: 2
tokens: 250
---

# Timeline

One shot per line: `#<n> start-end (s) | key value | …`. A key ending in `~` is the tools' inference; keys without it are visible on screen or measured directly.
`story` job in the story and the point · `seen` what is on screen · `act` acting (emotion, strength, face) · `camera` camera move · `overlay` overlays · `made~` how it was made (inferred) · `material~` where the material came from (inferred) · `remake` remake route · `flag` needs a second look
Full detail for a shot is in `video/shots/<n>.md` (e.g. `video/shots/07.md`).

```videomd-timeline
#01 0.0-29.2 | camera smooth move | made~ AI-generated video 57% · runner-up live action 28% | material~ AI-generated | remake AI generation · G1 | flag low confidence,to confirm
#02 29.2-30.0 | camera static | transition zoom 0.3s | made~ live action 53% · runner-up AI-generated video 36% | material~ the user's real material (whether it is … | remake reshoot · S1 | flag low confidence,to confirm
```
