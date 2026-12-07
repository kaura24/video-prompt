# gnu-das-dept-intro — generation prompts

Prompts rebuilt from the rea-video breakdown (`VIDEO.md`) and direct frame review. English prompts for Veo / Flow / MiniMax style generators. Korean on-screen text is composited in the edit, never generated. One action per AI shot, camera mostly fixed.

**Character lock (use for every shot with the woman):** the same Korean woman in her 30s, short black bob hair, light grey blazer, white shirt, black trousers, brown shoulder bag. Same face in every clip — use one character reference image for all of them.

**Over-segmentation:** the detector split on graphic pops. Merge before generating: shots 004–012 are one clip, 023–025 one sequence, 040–041 one clip, 062–063 one clip with the end card. That leaves about 51 generation units.

## AI video shots — one action each, fixed camera

**Shot 1 (0.00–3.00s) — Woman in hallway**
> A Korean woman in her 30s with short black bob hair, light grey blazer, white shirt, walking toward the camera down a bright modern office hallway, gentle smile, soft morning light, static camera.

**Shot 2 (3.00–6.57s) — Steps, delivery robot**
> The same woman standing on the stone steps of a modern office building, looking down at a small white six-wheeled delivery robot waiting on the pavement below, golden-hour sunlight, trees behind, static camera.

**Shot 3 (6.57–9.27s) — Robot compartment**
> Top-down view into an open white delivery robot's compartment holding three lidded paper coffee cups; a hand lifts one cup out, paved ground around the robot.

**Shots 4–12 (9.27–13.47s) — Walking with coffee (one clip)**
> The same woman walks left to right past a modern building entrance, drinking from a paper coffee cup, a small white delivery robot parked behind her, late-afternoon sun and long shadows, static camera, smooth natural walk.

**Shot 13 (13.47–15.17s) — Robot wheels**
> Low close-up of a small white delivery robot's wheels rolling over grey paving stones, shallow depth of field.

**Shot 14 (15.17–17.47s) — Shuttle wheel**
> Close-up of a white shuttle van's front wheel turning while driving on a city street, motion in the wheel, daylight.

**Shot 15 (17.47–18.97s) — Shuttle interior**
> Interior of a driverless shuttle van, empty light-grey driver seat and steering wheel, daylight through the windows, static camera.

**Shot 16 (18.97–22.73s) — Woman in shuttle**
> The same woman sits by the window of a moving shuttle holding a paper coffee cup, gazing out at passing city streets, soft daylight, static camera.

**Shot 17 (22.73–24.57s) — Shuttle sensor**
> Low close-up of a white van's front bumper with a small round camera sensor in the centre, daylight, static camera.

**Shot 18 (24.57–30.00s) — Empty road POV**
> Forward driving view down an empty city road lined with yellow autumn trees, morning light, smooth steady motion.

**Shot 19 (30.00–31.30s) — Shuttle driving away**
> Rear three-quarter view of a white shuttle van driving away down a city road lined with autumn trees, daylight.

**Shot 20 (31.30–33.07s) — Woman at monitor**
> The same woman at an office desk in profile, looking at a curved monitor displaying a 3D city model, city view through the window behind her, daylight.

**Shot 21 (33.07–37.27s) — Aerial city**
> Slow aerial push over a riverside city of apartment blocks and a bridge in daylight, hazy mountains in the distance.

**Shot 23–25 (38.67–52.47s) — Swoop transition (one sequence)**
> One fast continuous swoop: motion-blurred streaks of city buildings, then a dark tunnel drive with lights streaking past, ending on a blurred roadside, heavy motion blur throughout, no clean cut.

**Shot 26 (52.47–55.90s) — Desk, tunnel monitor**
> Office desk with two monitors, a small plant and a coffee cup; the main monitor shows a dark tunnel scan. Generate the desk scene only — the scan graphic is composited on the screen in the edit.

**Shot 28 (59.67–62.73s) — Office wide**
> Wide office interior at golden hour, rows of desks with staff working, large windows with a city view, warm light, static camera.

**Shot 29 (62.73–63.77s) — Desk close-up**
> Close-up of a sunlit office desk corner with a small potted plant, a paper coffee cup and a bag strap, warm afternoon light.

**Shot 30 (63.77–67.10s) — Woman at window**
> The same woman from behind at a tall office window, looking out over a city with an empty lot below, still, daylight.

**Shot 31 (67.10–71.73s) — Aerial empty lot**
> Aerial view of a large empty city lot surrounded by roads, slow push-in ending in a fast zoom blur toward the lot centre, daylight.

**Shot 32 (71.73–74.43s) — Glass office building**
> Modern glass office building exterior with trees and a lawn in front, blue sky, static camera.

**Shot 33 (74.43–77.60s) — Lab dollhouse**
> Cross-section view of a modern lab building with its floors cut open like a dollhouse, tiny workers visible on each floor, warm interior light against a daylight exterior.

**Shot 34 (77.60–79.40s) — Server room**
> Slow push-in down an aisle between dark server racks in a data centre, cool light, ceiling panels glowing.

**Shot 35 (79.40–81.30s) — Chip close-up**
> Extreme close-up of fingers placing a square silver chip onto a green circuit board, shallow depth of field.

**Shot 36 (81.30–83.50s) — Lab fist bump**
> Two lab workers in navy uniforms fist-bump and smile at each other at a lab bench, bright lab behind them.

**Shot 37 (83.50–86.77s) — KAIST building**
> Wide exterior of a modern white university building with horizontal fins, lawn and trees, blue sky, static camera.

**Shot 38 (86.77–88.97s) — Building facade**
> Close-up of a white modern building facade with vertical fins, two people standing on a glass balcony, daylight.

**Shot 39 (88.97–90.10s) — Study hall wide**
> Wide bright study hall, students at long wooden tables, a glass staircase in the background, daylight.

**Shots 40–41 (90.10–91.17s) — Study hall, pillar (one clip)**
> Study hall seen past a white pillar, students studying at long tables, warm evening light through the windows, static camera.

**Shot 42 (91.17–92.90s) — Writing hands**
> Close-up of hands writing in a notebook with a pen, a white mug beside the notebook, warm light, static camera.

**Shot 43 (92.90–95.33s) — Park at sunset**
> The same woman walking away down a tree-lined park path into the sunset, long shadows, golden light.

**Shot 44 (95.33–99.30s) — Woman in market**
> The same woman turning to smile in a traditional market aisle, stalls with produce on both sides, golden-hour light.

**Shot 45 (99.30–103.30s) — Market, standing**
> The same woman standing in a traditional market aisle at golden hour, stalls with bowls of produce around her, static camera.

**Shot 46 (103.30–109.17s) — Elderly vendor**
> Close-up of a smiling elderly woman market vendor in a burgundy vest, market stalls softly blurred behind her, golden-hour light.

**Shot 47 (109.17–113.83s) — Robot in market**
> The same woman and a small white delivery robot in a traditional market aisle, golden hour, static camera.

**Shot 48 (113.83–116.50s) — Looking at night sky**
> The same woman looking up at the night sky, a blurred crowd behind her, purple evening light, static camera.

**Shot 49 (116.50–119.40s) — Eye close-up**
> Extreme close-up of a woman's eye, a small glowing cartoon mascot reflected in the iris, dark background.

**Shot 53 (136.30–137.83s) — Robot factory**
> Factory floor with white robot arms on an assembly line, bright clean industrial light, slow push-in.

**Shot 54 (137.83–139.63s) — Quantum computer**
> A golden layered quantum-computer chandelier in a dark room, slow push-in, warm metallic glow.

**Shot 55 (139.63–142.40s) — Auditorium**
> Wide wood-panelled auditorium, a speaker on stage, rows of seated audience, warm light, static camera.

**Shot 56 (142.40–144.17s) — Rainy street**
> Rainy city street at dusk, a person in a yellow raincoat holding an umbrella at a crosswalk, car headlights reflecting on wet asphalt, static camera.

**Shot 57 (144.17–146.93s) — Drone under bridge**
> A quadcopter drone hovering under a concrete bridge over a reed field at golden hour, city skyline in the distance, static camera.

**Shot 58 (146.93–149.27s) — Robot arm lab**
> A white robot arm over a bright lab table with coloured hexagonal blocks, clean lab, static camera.

**Shots 62–63 (166.20–171.27s) — Woman at night, end card (one clip)**
> The same woman at night with blurred city lights behind her, smiling softly, static camera. The clip dissolves to a dark-blue end card in the edit — do not generate the card.

## 3D render shot — build as a simple 3D model

**Shot 22 (37.27–38.67s) — 3D city model**
> A clean geometric 3D city model: white extruded building blocks on a grey base plane, roads as dark lines, top-down angled view, slow push-in. Build in a 3D tool, not a video generator.

## Motion graphics / code render — rebuild in code, not video generation

**Shot 27 (55.90–59.67s) — Tunnel scan monitor**
> Dark panel, dotted point cloud, a tunnel cross-section with a crack, measurement readouts ("GL -1.8 m", "Ø 1,800 mm", "835 × 608 mm") in a corner. Build as a vector graphic in code.

**Shot 50 (119.40–124.37s) — Drone mascot**
> A cute mascot character drawn in glowing dots on a dark night sky over a river. Build in code: a dot-matrix mascot shape, warm yellow dots.

**Shot 51 (124.37–128.80s) — Drone butterfly**
> A butterfly drawn in blue-green glowing dots over a dark river at night. Build in code: a dot-matrix butterfly, blue and green.

**Shot 52 (128.80–136.30s) — Drone text**
> Glowing dotted Korean text in the night sky with firework bursts. Build in code: dot-matrix text, pink and cyan, with firework particles.

**Shot 59 (149.27–151.63s) — Seongnam outline, dark**
> A glowing city-boundary outline on a dark blue field with a single dot marking the centre. Build in code from the real Seongnam boundary.

**Shot 60 (151.63–162.27s) — Seongnam outline, light**
> The same city outline on a light map, animated arcs spreading from the centre dot. Build in code.

**Shot 61 (162.27–166.20s) — World map arcs**
> A world map with arcs fanning out from one point in East Asia. Build in code.
