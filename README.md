# THE DEAD ZONE — Short 01: DON'T MAKE A SOUND

Dark realistic 3D cinematic horror short · Vertical 9:16 · 30 seconds
Series concept: six contestants locked in a pitch-dark industrial facility, hunted by realistic zombies. The only rule: **do not make a sound.**

## Planned deliverables

- `final/the-dead-zone-ep01-dont-make-a-sound.mp4` — target: 1080×1920, 9:16, ~30 s, burnt-in subtitles + title cards, stereo sound
- `subtitles/episode-01.srt` — SDH subtitles (every spoken line) ✅ uploaded
- `script/screenplay.md` — final polished screenplay + timing + voice direction ✅ uploaded
- `script/original-script.md` — original brief (unchanged) ✅ uploaded
- `prompts/` — character sheets, scene keyframes and video-generation prompts ✅ uploaded
- `refs/` — character reference images, zombie design, environment (to render)
- `keyframes/` — scene start frames (to render)
- `clips/` — per-scene generated clips (to render)
- `audio/` — music/sfx/voice stems used in the edit (to render)

## Production status — 17 Dec 2026

- ✅ Script analysis, timed 30 s screenplay, character/voice bible, scene-by-scene image + video prompts, SDH subtitles — done and pushed.
- ⛔ **AI media generation blocked on credentials.** OpenCode's `generate_image` / `generate_video` tools returned `Invalid credential` / `Missing API key`: the OpenCode media models (`opencode/muse-image-2.0`, `seedance-2.5`, `grok-imagine-video-1.5`, `veo-3.1`, …) are pay-as-you-go and are **not** covered by the OpenCode Go subscription or free tier; the workspace balance is empty and model access is disabled.
- 🧪 A free test render on Hugging Face's public `Lightricks/ltx-video-distilled` ZeroGPU Space worked (see `work/test/ltx_test.mp4`), but the anonymous ZeroGPU daily runs quota is tiny (3 runs) and is now exhausted.
- ▶️ **To finish the video**, connect any one of: a Pollinations AI API key (free starter credit via GitHub sign-in + quests), a Hugging Face token (free account), or any paid video-capable provider key (Meta Model API, Google Gemini/Veo, xAI, OpenCode credits). Then: keyframes → image-to-video clips → voices + SFX → edit + subtitles → final MP4.

## Cast & visual lock

| # | Character | Look | Voice |
|---|-----------|------|-------|
| 03 | **Ryan** | 22, slim, pale, messy dark brown hair, worn light-grey zip hoodie, black tee, jeans | Young, cracked, breathy tenor; panicked whisper that snaps into a raw scream |
| — | **Maya** | 24, East Asian, black ponytail, sharp eyes, olive parka over black turtleneck | Low, controlled, tight whisper; cold accusation |
| — | **Ethan** | 29, Black, muscular, short beard, faded navy bomber jacket | Deep, steady, urgent; says little, moves first |
| — | **Victor** | 45, rugged, grey-streaked short hair, stubble, dark olive utility jacket | Gravelly, authoritative baritone; ex-military calm |
| — | **Alex** | 21, Latino, curly dark hair, red plaid flannel over black tee | Fast, high-energy, shaky young voice |
| — | **Sarah** | 27, blonde hair in messy bun, round glasses, dark green rain jacket | Sharp, breathless, panicked young woman |
| — | **Zombies** | Realistic practical-effect look: emaciated, pale grey veined skin, clouded eyes, torn dark workwear, aggressive snarls — believable, not cartoon | Wet guttural growls, layered horde scream |
| — | **Game Master** | Never seen. Cold, synthetic, calm PA voice | Robotic, distorted, almost bored |

**Style lock:** hyper-realistic live-action cinematic 3D horror (not 2D, not anime, not cartoon), dark industrial corridor, crimson red emergency beacons, cold cyan shadows, heavy volumetric haze, film grain, anamorphic lens, realistic human skin and cloth, realistic zombie prosthetic look.

## Deliverable notes

- No logos, no watermarks, no extra text.
- First 2 seconds: cold-open hook (zombie shadows slam the wired-glass door, red light flickers, then pull back to the six contestants).
- Every spoken line is subtitled (English, SDH).
- Ends abruptly on the final question card to drive comments.
- Uploaded to public GitHub repo so external agents (Muse / Codex) can clone and continue production.
