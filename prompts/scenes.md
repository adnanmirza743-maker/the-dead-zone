# Scene prompts (image keyframes → video clips)

All clips: **vertical 9:16**, **1080×1920**, **sound ON**, realistic cinematic horror. Character reference images are passed as `references` so faces/outfits stay consistent.

## Scene 1 — THE WARNING (0–4 s)
**Keyframe 1a (cold open, 0–1.2 s):** Extreme close-up of the chained rusted steel door with wired glass; blurred emaciated zombie silhouettes slam against the glass from behind; crack spiders across the glass; red emergency beacon flares across the metal; haze; no people in front, no text.

**Keyframe 1b (1.2–4 s):** Wide low-angle shot of the dark industrial corridor: six contestants — Ryan (light-grey hoodie), Maya (olive parka, ponytail), Ethan (navy bomber jacket), Victor (olive utility jacket, grey-streaked hair), Alex (red plaid flannel), Sarah (blonde bun, glasses, dark green rain jacket) — stand frozen in a loose line facing camera; behind the far steel door zombie shadows shift behind wired glass; red beacons strobe, cold cyan shadows, fog, wet floor.

**Video prompt 1 (4 s):** [start = 1a] Extreme close-up on the chained steel door's wired glass as emaciated zombie silhouettes slam into it from behind, glass cracking, red emergency beacon flickering; sudden whip pull-back revealing six terrified contestants standing frozen in a dark industrial corridor lit by red beacons and cyan haze, zombie shadows moving behind the door; slow push-in; footsteps-free tense quiet; low horror drone and distant zombie growls; a cold, calm, robotic distorted PA voice says: "Rule number one… don't make a sound." Cinematic handheld camera, realistic humans, film grain.

## Scene 2 — THE MISTAKE (4–10 s)
**Keyframe 2:** Close-up of Ryan (22, pale, light-grey zip hoodie, messy dark brown hair) in the red-lit corridor, eyes wide with dread, staring down at his hoodie pocket where a white-blue smartphone glow leaks through the fabric; sweat on his brow; shallow depth of field, background blurred bokeh of red beacons.

**Video prompt 2 (6 s):** [start = 2, references = ryan + corridor + zombie] Close-up handheld shot of Ryan, terrified, in the red-lit corridor. His hoodie pocket suddenly vibrates hard — BZZZT… BZZZT… BZZZT… — pale phone glow pulsing through the fabric. His shaking hand scrambles into the pocket, thumb pressing blindly to silence it; the phone keeps buzzing. He whispers, voice cracking: "No… no… please!" Camera pushes in slowly, shallow focus, red beacon light sweeping across his sweating face. No other dialogue.

## Scene 3 — THEY HEARD IT (10–18 s)
**Keyframe 3a:** Far end of the dark corridor: a pack of realistic emaciated zombies in torn dark workwear frozen mid-step, bodies still, heads all turned sharply toward camera in unison; red beacons reflecting in their clouded eyes; fog; wet concrete.

**Keyframe 3b:** Close-up of Maya (olive parka, black ponytail, sharp eyes) turning her head slightly toward camera, lips parted in a frightened whisper; red light on one side of her face, cyan shadow on the other; blurred corridor behind.

**Video prompt 3 (8 s):** [start = 3a, references = zombie + corridor + maya + ryan + contestants] Corridor far end: a pack of realistic emaciated zombies freezes mid-step; dead silence for a beat; in unison their heads snap toward camera. Quick cut to Maya's terrified face as she whispers: "Ryan… what did you do?" Then the lead zombie lets out a raw, layered, inhuman scream and the whole horde breaks into a full sprint down the corridor toward camera, wet footsteps hammering the concrete, red emergency beacons strobing, low tracking camera retreating ahead of the stampede. Realistic motion, practical horror makeup, no cartoon.

## Scene 4 — THE BETRAYAL (18–25 s)
**Keyframe 4a:** Emergency steel door at the side of the corridor, standing open: Ethan, Maya, Victor, Alex and Sarah sprinting through it, Victor holding the door; Ryan fallen on the wet floor several steps behind, his glowing phone sliding away from his hand; red beacons.

**Keyframe 4b:** Low-angle close shot of Ryan on his knees on the wet corridor floor, soaking hoodie, face lit red, eyes wet, mouth open in a scream, reaching toward the closing heavy steel door; a thin shaft of light through the gap.

**Video prompt 4 (7 s):** [start = 4a, references = ryan + maya + ethan + victor + alex + sarah + corridor + zombie] Five contestants sprint through the emergency steel door, Victor pulling it open and shouting "Inside — now!", Alex yelling "Move, move, move!"; behind them Ryan trips on the wet floor, phone sliding away; the horde charging in the background haze. Cut to low-angle shot of Ryan on his knees reaching out as the heavy door swings shut: he screams, voice cracking: "WAIT! DON'T LEAVE ME!" The door SLAMS shut — loud heavy metal impact — cutting his scream into a suffocating echo. Chaotic handheld camera, strobing red emergency light. Realistic humans.

## Scene 5 — THE TWIST (25–30 s)
Rendered as edit overlays (ffmpeg) on a black/dark smoke background, not AI text:
- 25.0–27.0 s: red digital LCD-style text **CONTESTANT 03 — ELIMINATED** with subtle glitch/flicker; Game Master voice: "Five survived. One failed."
- 27.0–30.0 s: bold off-white/red text **WOULD YOU HAVE SAVED RYAN?**; deep cinematic impact (braam + sub drop); hard cut to black.

**Video prompt 5 (5 s, dark plate only):** Pure black screen with faint drifting smoke and a single flickering red status light glow in the center; no text; slow subtle camera drift; deep cinematic sub-bass impact and a cold robotic PA voice saying: "Five survived. One failed."

## Negative prompt (all shots)
cartoon, 2D, anime, illustration, painting, plastic skin, deformed hands, extra fingers, extra people, distorted faces, duplicate limbs, text, captions, watermark, logo, subtitles burned by the model, bright daylight, colorful playful tone, blood splatter fantasy, low resolution, blurry mush.
