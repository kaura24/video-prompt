# changil-intro — generation prompts

Prompts rebuilt from the rea-video breakdown (`VIDEO.md`). English prompts for Veo / Flow / MiniMax style generators. Korean text on screen is composited in the edit, never generated. One action per AI shot, camera mostly fixed.

## 3D render shots — build as simple 3D sets

**Shot 1 (0.00–1.27s) — Ceremonial gate**
> A grand traditional Korean ceremonial gate, symmetrical stone arch, two large wooden doors slightly ajar, warm golden light glowing through the narrow central seam, morning haze, cinematic wide shot, static camera.

**Shot 2 (1.27–3.00s) — Gate to white**
> Same ceremonial gate, the two doors slowly swing open, the central slit of light widens and blooms until the whole frame fades to white, slow push-in.

**Shot 4 (7.40–8.60s) — Historical port wide**
> Wide shot of a historical Korean port, rows of tiled-roof warehouses, wooden sailboats on calm reflective water, hazy mountains behind, low camera near the shoreline, muted morning light.

**Shot 9 (15.00–16.00s) — 1608 courtyard**
> A Joseon-era government courtyard, tiled roofs in repeating bays, low stone wall in the foreground, a few simplified trees, geometric composition, late afternoon light, static camera.

**Shot 12 (21.40–23.00s) — 1934 brick office**
> A 1930s brick office building at dusk, repeated window bays, one bare tree silhouette, a single lit window, simplified architectural model look, static wide shot.

**Shot 14 (26.63–31.03s) — 1966 office facade to interior**
> A modest 1960s office facade reconstructed from a historical photograph, repeating window bands, then a slow dissolve into a monochrome staffed office interior.

**Shot 18 (37.13–39.53s) — 1969 stacks of paper**
> Endless stacks of paper forming a perspective aisle, dark uniform background, camera slowly moving down the aisle between the piles, low-key lighting.

**Shot 26 (61.63–67.77s) — 2007 office exterior**
> A modern glass office block at dusk, map light dissolving over the facade, a historical timeline graphic fading in along the bottom, static camera.

## AI reconstruction shots — one action each, fixed camera

**Shot 5 (8.60–11.00s) — Goryeo dock workers**
> Goryeo-era dock workers in period costume passing heavy sacks hand to hand beside a wooden sailboat, one single handoff motion, muted historical color grade, static camera.

**Shot 10 (16.00–18.00s) — 1608 tax collection**
> Joseon officials in period dress collecting grain sacks at a wooden table in a courtyard, one sack exchange, warm afternoon light, static camera.

**Shot 11 (18.00–21.40s) — 1894 coin close-up**
> Extreme close-up of fingers threading old coins on a string beside an open ledger, shallow depth of field, warm candle-like light, fingers in continuous contact with the coins.

**Shot 13 (23.00–26.63s) — 1934 public counter**
> Black-and-white scene, a clerk handing a document across a wooden public counter to a citizen, 1930s office, restrained film grain, static camera.

**Shot 15 (31.03–32.50s) — Office floor, street-level view**
> Black-and-white 1960s office, rows of desks, clerks working independently, tall windows, street-level wide shot, static camera.

**Shot 16 (32.50–34.93s) — Elevated office wide**
> Black-and-white 1960s office seen from a raised corner, orderly desk rows by tall windows, clerks moving between desks, film grain, static camera.

**Shot 17 (34.93–37.13s) — Abacus and ledger**
> Close-up of a clerk's hand moving beads on an abacus beside an open ledger, black-and-white, one hand movement only, static camera.

**Shot 19 (39.53–41.73s) — 1971 computing room**
> Warm faded 1970s computer room, reel-to-reel tape cabinets, seated operators at consoles, largely fixed camera, period color grade.

**Shot 20 (41.73–44.17s) — 1987 desktop computer**
> A typist at a 1980s desktop computer, CRT monitor and continuous-feed printer in the same office, typing motion, green screen glow composited in the edit, static camera.

**Shot 23 (52.90–56.90s) — 1999 office**
> Wide 1990s office, staff at CRT monitors, stacks of paper forms, a long printout running, room layout fixed, slow camera move.

**Shot 24 (56.90–58.30s) — Home filing at a desktop**
> Rear view of a person typing at a desktop computer in a warm evening apartment, CRT glow, filing paperwork on the desk, static camera.

**Shot 29 (99.43–104.70s) — AI consultation operator**
> A headset operator at a desk beside a screen, restrained speaking gesture, modern office, interface composited on the screen in the edit.

**Shot 31 (115.13–121.70s) — Filing validation**
> An office worker pointing between two monitors, charts and a validation table composited on the screens in the edit, static camera.

**Shot 32 (121.70–128.23s) — Evasion detection**
> Three staff members facing one large illuminated network display, gazes consistent, animated network nodes composited on the display in the edit.

**Shot 34 (130.53–133.87s) — Phone assistance**
> Over-the-shoulder shot of a seated person holding a smartphone, chat screen tracked onto the phone in the edit, warm indoor light.

**Shot 35 (133.87–137.87s) — In-person assistance**
> Warm service-counter exchange, an older visitor handing a document to a staff member, one handoff motion, negative space left for a Korean headline.

## Motion graphics / compositing — rebuild in code, not video generation

**Shot 3 (3.00–7.40s) — First historical map**
> Parchment map, ink terrain and place markers on one moving map plane, camera pushing toward the mountains. Build in code: terrain silhouette + ink wash + route strokes over parchment.

**Shot 6 (11.00–13.37s) — Return to old map**
> Old paper map resolving into a vertically oriented peninsula. Reveal a scanned period map through a soft ink mask.

**Shot 7 (13.37–14.13s) — Route reveal**
> Red nodes and dark paths registered to a tilting map. Place nodes in map coordinates, draw connecting paths, tilt the parent layer.

**Shot 8 (14.13–15.00s) — Map to mountains**
> Route lines enlarge and disappear into a misty ink landscape. Push the map camera through the route, blend into a mountain matte.

**Shot 21 (44.17–52.33s) — 1997 national network**
> Dark Korean peninsula, animated gold nodes and connecting lines lighting up in sequence. Relief map + sequenced office nodes + light travelling along curved paths.

**Shot 22 (52.33–52.90s) — Network to office**
> Glowing network routes crossfading onto a fluorescent-lit office. Crossfade and reduce the glow.

**Shot 25 (58.30–61.63s) — 2002 home network**
> White focus lighting the peninsula, fine lines spreading outward. Reuse the relief map, change node weights, animate an outward signal.

**Shot 27 (67.77–89.07s) — Timeline tunnel to AI transformation to caller**
> Year markers and historical panels receding to a central vanishing point, then a title card, then a person on the phone. Animate cards along a perspective grid, land on the title, expand the caller plate.

**Shot 28 (89.07–99.43s) — Call-response comparison**
> A 100-item light grid, highlighted count animating from 24 to 98, denominator kept visible. Build the grid in code.

**Shot 30 (104.70–115.13s) — Service menu to AI filing**
> Three bordered cards in a perspective tunnel; the filing card expands to a full monitor view. Reuse the menu camera, enlarge the card, transition to an over-the-shoulder screen.

**Shot 33 (128.23–130.53s) — Return to the light tunnel**
> Staff scene receding into framed cards, vertical light bars converging on a bright horizon. Reverse the menu camera, reduce card scale, lift the central glow.

**Shot 36 (137.87–138.87s) — Service desk to regional map**
> Dissolve from the service desk to a regional relief map, radial paths drawn from the office hub.

**Shot 37 (138.87–145.30s) — Regional offices to globe**
> Map with 25 office locations, camera pulling out to a luminous globe. Plot nodes, animate outward arcs, match the map to an Earth sphere.

**Shot 38 (145.30–156.50s) — Globe and agency end card**
> Slow globe move, horizon flare, agency lockup and closing copy fading in. Hold the flare, fade in approved artwork and vector text.
