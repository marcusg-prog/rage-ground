# Parkour Arena

A 3D browser parkour-shooter built with Three.js. Run, slide, wall jump, dash and dive through three maps, pick up guns, earn money and unlock skills. Everything is in one file (`index.html`), no build step.

**Play:** `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/` (replace with your GitHub Pages link)

## Features
- Lobby hub with a map vote, a gun shop, a wardrobe/skill locker, a quest giver and a reset square
- Three maps: Shady City (detectives and dealers, a quest), Lava (tall rock columns, lava balls and monsters) and Ocean (islands joined by bridges, moving boats)
- Movement: wall slide and wall jump, double jump after a wall jump, dash, slide, dive and landing roll
- Seven guns with reloads and first-person animations; heavy guns launch you with recoil
- Rocket launcher unlocked through a quest
- Skill tree: jump, dash, damage and weapon launch (levels 1-5)
- Procedural music for every area, generated in the browser
- Stylized, blocky violence (gibs and blood); not suitable for young players

## Controls
| Key | Action |
| --- | --- |
| W A S D | Move |
| Mouse | Look (click to capture, Esc to release) |
| Space | Jump / wall jump (press twice in the air to dash) |
| Q | Slide (on the ground) / dive (in the air) |
| 1-9 | Pick a gun from your inventory, 0 holsters it |
| Click or F | Shoot |
| R | Reload (resets your position when holstered) |
| E | Interact: shop, quest giver, wardrobe, drop box |
| X | Cycle guns |
| L | Go to the lobby now |
| M | Music on/off |
| Y / N | Answer the reset prompt on the lobby's blue square |

## Running locally
Open `index.html` in a browser. If anything misbehaves, serve the folder instead:

```
python3 -m http.server 8000
```

then visit `http://localhost:8000`.

## Notes
- Needs an internet connection: Three.js is loaded from cdnjs.
- Progress (money, guns, skills, quest, look) is saved in each player's browser (localStorage).
- Built for keyboard and mouse.
