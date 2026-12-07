# director-kyum-ocean-foundation — generation prompts

Prompts rebuilt from the rea-video breakdown (`VIDEO.md`) after frame-by-frame eye review. The author made the original with **Seedance 2.5, Draft mode** — the prompts below are written model-neutral (Seedance / Veo / Flow style). English prompts; Korean on-screen text ("Q. 바다에 바라는 것이 있나요?", subtitles, "바다를") is composited in the edit, never generated. One action per AI shot, camera mostly static. Letterbox bars are added in the edit.

## Interviews — one AI clip each, first-frame image-to-video

**Shot 1 (0.00–3.87s) — Diver in the laundry room**
> A scuba diver in full gear sits on a wooden stool in a bright pastel laundry room, arched doorway opening onto the sea behind him, blue tiled sinks on the left, hanging towels and coral decor, wicker baskets and a pink cabinet on the right, soft daylight, static camera. The diver raises one gloved hand to his chin thoughtfully.

**Shot 2 (3.87–6.17s) — Woman in the wood hall**
> A woman in a dark suit and tie sits in a wood-panelled hall, window blinds behind her, speaking to camera, cool soft light, static medium close-up. She nods slightly as she speaks.

**Shot 3 (6.17–8.04s) — Man at the porthole desk**
> A middle-aged man in a dark suit and blue tie sits at a long wooden desk, a large round window behind him showing the sea and sky, tall bookshelves on both sides, speaking to camera, static camera. He gestures once with his open hand.

**Shot 4 (8.04–9.51s) — Young man with the flag**
> A young man in a white T-shirt, bucket hat and staff lanyard stands on a boat deck holding a tall flagpole, a cream flag waving in the wind, bright blue sky with soft clouds, low angle, slow push-in. He looks up at the flag and smiles.

**Shot 5 (9.51–10.48s) — Woman in the shell-education room**
> A middle-aged woman in a dark cardigan stands in a bright marine-education room, round blue wall niches holding giant shells behind her, a curved touch pool in front, orange-framed windows showing the sea, static camera. She speaks with her hands lightly clasped.

**Shot 6 (10.48–11.45s) — Young man with the camera**
> A young man in a yellow jacket over a blue shirt, a film camera on a strap around his neck, sits outdoors beside a yellow wall, a row of freestanding colourful door frames behind him opening onto the sea and rocky shore, bright daylight, static camera. He turns his head toward the sea as he speaks.

## The long take — one continuous morph, no hard cuts (11.45–19.12s)

**Shot 7 (11.45–19.12s) — Girl interview → sailboat → deck group → underwater**
> Generate as one continuous multi-shot AI take, smooth morph transitions, no hard cuts. Start: a young girl with braided hair and yellow ribbons, pink cardigan over a blue dress, interviewed in a teal room with a framed ocean picture and bamboo panelling, slow push-in. The room melts into a sailboat on open blue sea. Then a group of adults and the girl stand together on the sailboat deck, looking out at the sea. Finally the scene dissolves into a blurred underwater view with sun rays breaking through the surface. One slow push-in throughout, soft daylight turning into cool underwater blue.

If the model cannot hold a 7.7-second morph in one call, generate three clips (girl interview / sailboat + deck group / underwater) and join them with morph or dissolve transitions in the edit — never a hard cut.

## Underwater and seascape

**Shot 8 (19.12–21.82s) — Two divers underwater**
> Two scuba divers swim over a rocky seabed underwater, one holding a net bag, bubbles rising, dark teal water, faint sun rays from above, slow push-in. The divers reach toward the seabed together.

**Shot 9 (21.82–26.53s) — Girl at the shell table**
> A young girl with braided hair and a pink cardigan stands at a curved table in a marine-education room, giant shells in round blue wall niches behind her, looking through a blue magnifying glass at shells, starfish and red coral on the table, slow push-in. She lowers the magnifying glass and smiles.

**Shot 10 (26.53–29.26s) — Sailboat on a glittering sea**
> A small sailboat crosses a glittering blue sea seen through tall vertical window frames, sun glare sparkling on the water, pale blue sky with soft clouds, slow pull-out. The boat drifts gently from right to left.

## End card — rebuild in code, do not generate

**Shot 11 (29.26–30.96s) — Foundation logo card**
> Static white end card. Centred: the Korea Ocean Foundation logo (blue wave mark + "한국해양재단 / KOREA OCEAN FOUNDATION"). Small grey disclosure line at the bottom: "*해당 광고는 생성형 AI를 활용하여 제작되었습니다". Build in HTML / Remotion, hold 1.7 seconds.
