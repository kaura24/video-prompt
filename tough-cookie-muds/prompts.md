# tough-cookie-muds — generation prompts

Prompts rebuilt from the rea-video breakdown (`VIDEO.md`) and a frame-by-frame eye review. English prompts for Veo / Flow / MiniMax style generators. One action per AI shot, camera mostly fixed, one slow move at most.

**Rules that apply to every shot**

- Horizontal 16:9, warm soft sunlight, muted neutral tones, shallow depth of field.
- No Korean text in the generated picture. Artifact captions ("유물명 - 국립○○박물관", small serif type, bottom right) and the final MU:DS logo are composited in the edit, never generated.
- The film has no voice or narration — only a calm ~150 BPM music bed. Sound effects: a ding at 103.7s, a pop at 119.8s.
- Verdicts are inferences (tool confidence 0.458, no VLM). Where the tool and the eye disagree, the prompt says how to rebuild the shot either way.

## AI video shots — one slow move each

**Shot 1 (0.00–2.40s) — Fade in from black**
> Fade in from pure black over two seconds. No picture content — the next shot's misty dawn is already fading in underneath. Do this in the edit, do not generate it.

**Shot 2 (2.40–13.20s) — Misty mountain dawn, zoom into the bell**
> Wide shot of layered mountains in golden morning mist, a dark tiled hanok roof in the lower right foreground, soft dawn light, painterly and calm. The camera pushes in very slowly for ten seconds, then a fast radial zoom-blur dives toward the centre, where the bronze bell begins to emerge. Static otherwise; no people, no text.

**Shot 3 (13.20–21.80s) — Bell surface, radial zoom**
> Extreme close-up of an ancient bronze bell's engraved surface, fine concentric lines and weathered patina, warm golden light. A continuous radial zoom-blur pulls outward from the centre of the bell, the metal streaking softly. Caption "선덕대왕신종 - 국립경주박물관" is composited in the edit.

**Shot 4 (21.80–26.80s) — Silver ewer lid, top-down**
> Top-down view of a round silver ewer lid with fine engraved floral patterns and a small gold flower-shaped knob in the centre, resting on white cloth. Long soft stripes of window sunlight fall across it. Slow push-in, static otherwise. Caption "받침 있는 은잔 - 국립공주박물관" is composited in the edit.

**Shot 5 (26.80–28.70s) — Bronze ornament, extreme close-up**
> Extreme close-up of an ancient bronze ornament with green patina, round knobs and fine engraved rings, shallow depth of field, warm soft light. Slow pull-back. Caption "가지방울 - 국립광주박물관" is composited in the edit.

**Shot 6 (28.70–32.50s) — Bronze ornament, full top-down view**
> Top-down view of the same seven-knobbed bronze ornament, a star-shaped bronze plate with seven round knobs, green patina and engraved rings, lying on white paper with soft shadows. Slow pull-out. Same caption as shot 5, composited in the edit.

**Shot 7 (32.50–36.00s) — Crown motif on a fabric pouch**
> Close-up of a gold crown motif printed on a white fabric pouch, the crown's branching silhouette in soft gold with small green dots, stitched edges, shallow depth of field, warm sunlight. Slow pull-out. No text.

**Shot 8 (36.00–38.20s) — Gilt-bronze crown on a table**
> A gilt-bronze crown with branching tree-like ornaments and green patina stands on a plain table in warm sunlight, long soft shadows, beige background. Slow push-in. Caption "금동관 - 국립나주박물관" is composited in the edit.

**Shot 9 (38.20–40.00s) — Animal-head vessel**
> A dark bronze animal-head ritual vessel, a stylised horned head with spiral ears, on a wooden table, shallow depth of field, warm muted light, blurred background. Slow push-in. Caption (국립김해박물관) is composited in the edit.

**Shot 10 (40.00–44.30s) — Carved stone close-up**
> Extreme close-up of weathered carved stone with spiral and curved-line patterns, warm brown tones, raking light across the carving. Slow lateral move across the surface. Same museum caption as shot 9, composited in the edit.

**Shot 11 (44.30–49.20s) — Placemat with artifact line drawings**
> A white fabric placemat printed with fine grey line drawings of museum artifacts lies on a rustic white wooden table, a small amber glass at the edge, warm sunlight across the wood. Slow push-in. No text.

**Shot 12 (49.20–54.30s) — Small vessel in a white room**
> A small round vessel stands alone in the centre of a bright white empty room, soft window light and long shadows on the walls, hazy and quiet, as if the object is appearing out of light. Slow fade/flash in, then a very slow push-in. Caption (국립청주박물관) is composited in the edit.

**Shot 13 (54.30–63.60s) — Red silk robe, lotus embroidery**
> Extreme close-up of a deep red silk robe embroidered with a large lotus flower in burgundy and white thread, green leaves and gold stems around it, the fabric's sheen catching warm light. The camera drifts slowly across the embroidery for nine seconds, then the frame flares to white. No text.

**Shot 15 (63.90–67.50s) — Woman in golden-hour light**
> Golden-hour sun shining through bare winter tree branches, strong lens flare, the dark silhouette of a woman's head and long hair at the left edge of the frame, warm amber tones. Slow push-in. No text.

**Shot 16 (67.50–68.20s) — Brush tip on paper (0.7s)**
> Extreme close-up of warm textured paper in soft light, the dark tip of a calligraphy brush entering from the top right corner. Static. A single held moment — generate a still-like 1s clip.

**Shot 17 (68.20–70.50s) — Brush painting an ink stroke**
> Close-up of a calligraphy brush painting one long black ink stroke across textured paper, the wet ink glistening, warm side light, shallow depth of field. The brush moves diagonally across the frame in one continuous stroke. No text.

**Shot 19 (74.50–77.90s) — Black folding fan with gold calligraphy**
> A black folding fan with elegant gold calligraphy characters stands centred against a warm beige background, the fan's pleats and the gold brushstrokes catching soft light. Slow pull-out. Do not generate the characters — composite the calligraphy in the edit, or leave the fan blank.

**Shot 21 (83.90–91.40s) — Stone child-monk, pull-back to full statue**
> Close-up of a weathered stone child-monk statue's face, eyes closed, serene, warm amber light against a dark brown background. The camera pulls back very slowly for seven seconds until the whole rough stone statue is in frame. Caption "청령사 터 오백나한상 - 국립춘천박물관" is composited in the edit.

**Shot 24 (105.10–108.00s) — Engraved gold surface**
> Extreme close-up of a gilt-bronze surface covered in engraved scroll patterns and dotted lines, warm gold tones, light sweeping slowly across the metal so the engraving catches and releases the light. Slow lateral move. No text.

**Shot 26 (111.30–125.00s) — Glowing sword in a starry night sky**
> A long ornate sword floats diagonally across a dark starry night sky, a crescent moon in the upper left, thin constellation lines joining the stars, golden particles and light trailing from the glowing blade, a bright flare at the centre of the blade, dark mountain silhouettes below. The sword drifts very slowly; the particles shimmer. Static camera. Caption "사인참사검 - 국립청주박물관" is composited in the edit. The film ends on black with the MU:DS logo — composite that in the edit.

## Live action shots (tool label, to confirm) — film them, do not generate

**Shot 18 (70.50–74.50s) — Gold brushstroke on black paper**
> A calligraphy brush paints one gold stroke on black fibrous paper, the gold pigment catching the light. Film it for real: a brush, gold paint, black hanji, top-down, static camera. Caption "석봉진적첩 - 국립전주박물관" is composited in the edit. If filming is not possible, generate it as an AI shot with the same framing and one brush movement.

**Shot 20 (77.90–83.90s) — Printed cloth of Jeju stone statues**
> A printed cloth showing a line drawing of Jeju stone statues (동자석) in a landscape with pine trees and mountains, sunlight falling across the fabric so the print glows. Film the real cloth: lay it flat, let the light move across it, slow pan. If filming is not possible, generate it as an AI shot with the same framing.

## Code render shots — rebuild in code, not video generation

**Shot 22 (91.40–100.70s) — Statue dissolves into particles**
> The rough stone statue from shot 21 dissolves into glowing gold-brown particles against a dark brown background. Rebuild in code: Three.js particle system, points sampled on the statue's silhouette, morphing into a drifting particle cloud, warm brown palette (#09060a ground, #876751 / #ab866c drawn), slow pull-out, 9.3s.

**Shot 23 (100.70–105.10s) — Gold surface emerges from darkness**
> A gilt-bronze engraved surface emerges out of darkness as golden particles coalesce, the scroll pattern resolving in warm light. Rebuild in code: same particle system, points converging into the engraved pattern, palette #4b2d1d ground, #c29761 / #eacc9d drawn, slow push-in, 4.4s.

**Shot 25 (108.00–111.30s) — Particles rise into the sword**
> Near-black frame, a single bright star flare at the top, golden particles rising from below and gathering into the shape of a sword hilt. Rebuild in code: same particle system, points rising and converging, palette #01040f ground, #865948 / #b88a70 drawn, whip-pan in, 3.3s. It leads directly into shot 26.

## Still image + pan/zoom — rebuild locally

**Shot 14 (63.60–63.90s) — Sun flare through branches (0.3s)**
> One still image of sunlight flaring through bare tree branches, almost white. A 0.3s zoom/pan in ffmpeg between shots 13 and 15. No generation needed.
