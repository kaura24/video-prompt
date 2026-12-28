---
videomd: 1
part: timeline
shots: 24
tokens: 1543
---

# Timeline

One shot per line: `#<n> start-end (s) | key value | …`. A key ending in `~` is the tools' inference; keys without it are visible on screen or measured directly.
`story` job in the story and the point · `seen` what is on screen · `act` acting (emotion, strength, face) · `camera` camera move · `overlay` overlays · `made~` how it was made (inferred) · `material~` where the material came from (inferred) · `remake` remake route · `flag` needs a second look
Full detail for a shot is in `video/shots/<n>.md` (e.g. `video/shots/07.md`).

```videomd-timeline
#01 0.0-1.3 | seen Hold on the PPT tombstone | camera smooth move | made~ AI-generated video 67% · runner-up live action 14% | material~ AI-generated | remake AI generation · G1 | flag to confirm,disputed
#02 1.3-2.1 | seen Rush into the cracked stone | camera smooth move | made~ live action 66% · runner-up AI-generated video 23% | material~ the user's real material: live footage | remake reshoot · S1 | flag to confirm,disputed
#03 2.1-2.6 | seen Wipe to yellow | camera smooth move | transition flash | made~ code / template render 90% · runner-up 2D animation 7% | material~ rendered by the creator | remake code render · Part 1
#04 2.6-3.5 | seen Reveal the slide tool | camera smooth move | made~ code / template render 92% · runner-up 2D animation 6% | material~ rendered by the creator | remake code render · Part 1
#05 3.5-5.2 | seen Enter one topic | camera smooth move | transition flash 0.2s | overlay graphic | made~ 3D render 69% · runner-up code / template render 24% | material~ rendered by the creator | remake AI generation / 3D render · G2
#06 5.2-9.3 | seen Assign slides to agents | camera static | made~ code / template render 51% · runner-up 3D render 42% | material~ rendered by the creator | remake code render · Part 2 | flag low confidence
#07 9.3-10.6 | seen Follow individual slide builds | camera static | overlay graphic | made~ 3D render 50% · runner-up code / template render 23% | material~ rendered by the creator | remake AI generation / 3D render · G2 | flag low confidence
#08 10.6-12.7 | seen Return to the deck overview | camera static | overlay graphic | made~ 3D render 52% · runner-up AI-generated video 23% | material~ rendered by the creator | remake AI generation / 3D render · G2 | flag low confidence
#09 12.7-14.4 | seen Show the first speed claim | camera static | transition flash 0.2s | made~ code / template render 94% · runner-up 2D animation 12% | material~ rendered by the creator | remake code render · Part 3
#10 14.4-15.0 | seen Inspect slides 1–2 | camera smooth move | made~ code / template render 60% · runner-up 3D render 32% | material~ rendered by the creator | remake code render · Part 3 | flag low confidence
#11 15.0-15.6 | seen Inspect slides 3–4 | camera smooth move | overlay graphic | made~ 3D render 51% · runner-up code / template render 41% | material~ rendered by the creator | remake AI generation / 3D render · G2 | flag low confidence
#12 15.6-16.3 | seen Inspect slides 5–6 | camera whole-frame zoom / pan | overlay graphic | made~ still image + pan/zoom 70% · runner-up screen recording / screenshot 20% | material~ rendered by the creator | remake local ffmpeg move
#13 16.3-17.1 | seen Inspect slides 7–8 | camera smooth move | overlay graphic | made~ 3D render 58% · runner-up code / template render 34% | material~ rendered by the creator | remake AI generation / 3D render · G3 | flag low confidence
#14 17.1-17.8 | seen Inspect slides 9–10 | camera smooth move | overlay graphic | made~ 3D render 54% · runner-up code / template render 38% | material~ rendered by the creator | remake AI generation / 3D render · G3 | flag low confidence
#15 17.8-19.1 | seen Select PPT download | camera smooth move | transition flash 0.5s | overlay graphic | made~ 3D render 66% · runner-up code / template render 23% | material~ rendered by the creator | remake AI generation / 3D render · G3
#16 19.1-20.2 | seen Open the exported deck | camera static | transition flash | overlay graphic | made~ 3D render 66% · runner-up code / template render 26% | material~ rendered by the creator | remake AI generation / 3D render · G3
#17 20.2-23.2 | seen Edit the title | camera static | transition wipe 0.4s | made~ screen recording / screenshot 52% · runner-up code / template render 27% | material~ the user's real material: screen recordi… | remake screen recording · Part 4 | flag low confidence
#18 23.2-25.3 | seen Expand to nine projects | camera static | overlay graphic | made~ AI-generated video 42% · runner-up 3D render 30% | material~ AI-generated | remake AI generation · G4 | flag low confidence,to confirm,disputed
#19 25.3-27.3 | seen Inspect concurrent builds | camera static | overlay graphic | made~ 3D render 45% · runner-up AI-generated video 28% | material~ rendered by the creator | remake AI generation / 3D render · G4 | flag low confidence
#20 27.3-28.6 | seen Pan across the wall | camera static | overlay graphic | made~ 3D render 50% · runner-up AI-generated video 28% | material~ rendered by the creator | remake AI generation / 3D render · G4 | flag low confidence
#21 28.6-29.2 | seen Pull back for the second count | camera smooth move | made~ 3D render 36% · runner-up AI-generated video 34% | material~ rendered by the creator | remake AI generation / 3D render · G4 | flag low confidence
#22 29.2-30.9 | seen Show the second speed claim | camera static | transition flash 0.2s | made~ code / template render 94% · runner-up 2D animation 12% | material~ rendered by the creator | remake code render · Part 5
#23 30.9-33.1 | seen Show account settings | camera smooth move | made~ screen recording / screenshot 56% · runner-up code / template render 28% | material~ the user's real material: screen recordi… | remake screen recording · Part 5 | flag low confidence
#24 33.1-38.6 | seen Ask for a follow and keyword comment | camera static | made~ code / template render 90% · runner-up 2D animation 7% | material~ rendered by the creator | remake code render · Part 5
```
