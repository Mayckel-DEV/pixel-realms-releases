# Pixel Realms — isometric MMORPG prototype

Single-page three.js (r160) game: `index.html` plus the `audio/` folder.

Serve the folder with any static web server (for example `npx serve isometric-mmo`) and open it in a browser. Opening `index.html` straight from disk won't load the audio, because browsers block `fetch()` on `file://` URLs.

## Audio

Sounds listed in `audio/manifest.json` are loaded from `audio/<name>.mp3`. Anything missing falls back to a sound synthesized in the browser. To add a recording, drop the mp3 in `audio/` and add its name to the manifest.

| Name | Used for | Status |
| --- | --- | --- |
| `m_town`, `m_explore`, `m_boss` | Music: village, wilds, boss fight (looped) | synthesized |
| `v_greet`, `v_progress` | Warden Osk voice lines | ElevenLabs |
| `v_done`, `v_final` | Warden Osk: quest turned in, boss defeated | missing (silent) |
| `swing`, `bolt`, `magic_hit`, `nova`, `dash`, `heal`, `levelup`, `quest`, `coin`, `potion` | Combat and UI effects | ElevenLabs |
| `sword_hit`, `bow`, `arrow_hit`, `boar`, `wolf`, `golem`, `bandit`, `slam`, `hurt`, `crumble`, `click` | Combat, creature and UI effects | synthesized |

The ElevenLabs prompts used are in the flow "Pixel Realms game audio" in your ElevenLabs account.
