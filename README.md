ODM WORLD

A creature world that keeps living whether you watch or not, plus the three forges that build its bodies and its ground.
Every tool is one self-contained HTML file. Open the site: https://floptopbop.github.io/ODM-Monk/

What it is

| `index.html` | The front door: what each tool does, how to get started, how things move between tools |
| `game.html` | **EMU MONKEY LIFE**: the game (monkey ally, emus, roamers / lurkers / colossals, glyph language, grapple + rope) |
| `body.html` | **BODY FORGE**: low-poly character builder (body, face, wear, accessories, animation) |
| `terra.html` | **TERRA_FORGE**: any file → game terrain (shape, erode, sculpt, sea level) |
| `depth.html` | **DEPTH_AI**: runs the AI depth model alone and hands the depth on (needs internet the first time) |
| `starter/` | The first-visit pick: `you1.json` `you2.json` (BODY FORGE animated characters), `monkey1.json` `monkey2.json` (companions), `world1.json` `world2.json` `world3.json` (world recipes saved from the game; their creatures are ignored, so each start is fresh). Fixed names: swap a file by uploading one with the same name. A missing one is just left out. `world1` is also where the opening plays |
| `three.min.js` | Three.js r128, served from the site so the tools work offline |
| `share-tech-mono.woff2` | The game's font, served from the site |
| `sw.js` | Offline cache (only runs on the published https site, never in a local preview) |
| `manifest.json`, `icon-180/192/512.png` | Add-to-home-screen details and icon |
| `preview.png` | The picture that shows when the link is shared |

## Moving things between tools

Same device: use the send buttons.
- DEPTH_AI **SEND** → TERRA_FORGE (SOURCE → AI HANDOFF) or BODY FORGE (Look → Pull AI handoff)
- TERRA_FORGE **SAVE → SEND TO GAME** → game: world forge → terrain → *from terra forge*
- BODY FORGE **Export → Send to game** → game: world forge → models → *monkey ← body forge* / *you ← body forge*

## Uploading

Everything in this folder goes on the `main` branch exactly as it sits here: the files at the top level, the seven starter files inside `starter/`.
File names are lowercase and must match exactly (`body.html`, not `BODY FORGE`). Pages: Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
After pushing, open the site once while online so the offline copy refreshes.
