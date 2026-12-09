# Pixel Boss Rush

A browser-based pixel-art RPG roguelite. Fight through 5 levels of branching maps, beat a boss at the end of each one, and spend the shards you earn on permanent upgrades before you try again.

The whole game is one self-contained HTML file. There are no dependencies, no build step, and no external assets. Visuals are drawn with simple pixel blocks and all audio is generated in the browser.

## Play

Open `boss-rush.html` in any modern desktop browser. A keyboard and mouse are required.

### Host it on GitHub Pages

1. Put `boss-rush.html` in the repo and rename it to `index.html`.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then select your main branch and the `/ (root)` folder.
4. Save. Your game will be live at `https://<your-username>.github.io/<repo-name>/` after a minute or two.

## Features

- 5 levels, each with a Slay the Spire style branching map and a minimap during battles
- Node types: fights, elites, rest sites, treasure, and a boss at the end
- Hybrid combat: turn-based action choices with real-time parrying, dodging, and mouse-aimed attacks
- 3 classes with their own skills: Knight, Mage, and Assassin
- Permadeath: every run starts fresh, but shards carry over to buy permanent stat upgrades and skill unlocks
- Multi-phase bosses with several health bars
- Generated sound effects and a looping chiptune soundtrack
- Progress (shards and upgrades) is saved in your browser's local storage

## Bosses

| Level | Boss | Health bars |
|------:|------|:-----------:|
| 1 | Artorias Abysswalker | 1 |
| 2 | Isshin, the Sword Saint | 1 |
| 3 | Gwyn, Lord of Cinder | 2 |
| 4 | Dualliste | 2 |
| 5 | Sin of Evil | 3 |

Each time a boss loses a health bar it enters a new phase: it hits harder and gains an extra attack.

## Controls

| Input | Action |
|-------|--------|
| Mouse | Aim and click buttons and map nodes |
| `1` to `4` | Choose an action on your turn |
| `Space` or left click | Parry (white ring) |
| `Shift`, `S`, or `Down Arrow` | Dodge (yellow ring) |
| `M` | Mute or unmute |

## How combat works

1. **Your turn:** Pick Attack or a skill. Attack opens an aim phase where you click a moving weak point. Hitting it deals a critical strike, and every attack gives +1 energy. Skills cost energy.
2. **Enemy turn:** Rings close in on your character. Press the matching key as a ring lands. A white ring means parry, which blocks the hit, counterattacks, and gives energy. A yellow ring means dodge, which avoids the hit entirely. Mistime it and you take damage.
3. Repeat until the enemy or you fall.

## Classes

| Class | Skills |
|-------|--------|
| **Knight** | Berserk (attack boost), Infinity Slashes (rapid multi-hit) |
| **Mage** | Elemental (random fire, ice, or lightning bolt), Battle Mage (attack boost), Light & Dark (heal plus heavy damage) |
| **Assassin** | Shadow Form (wider parry window and bonus damage), Fastest Man Alive (multi-hit plus an extra turn) |

The strongest skill of each class (Infinity Slashes, Light & Dark, Fastest Man Alive) starts locked and is unlocked with shards from the menu.

## Progression

- Earn shards by clearing nodes and defeating bosses. Dying keeps the shards you earned, and beating the game gives a bonus.
- Spend shards in the menu on **+10 Max HP**, **+2 Attack** (up to level 5 each), and the three skill unlocks.
- During a run, rest sites heal you, treasure grants a random boost, and elites and bosses permanently raise your stats for that run.

## Tech

- Plain HTML, CSS, and JavaScript on a single `<canvas>`
- Web Audio API for sound effects and music
- `localStorage` for saving upgrades

## Project structure

```
.
├── boss-rush.html   # the entire game
└── README.md
```

## Roadmap ideas

- More enemy types and per-boss attack patterns closer to their original games
- More skills and items
- Touch and gamepad support
- Story and character art

## License

Add the license of your choice here (for example, MIT).

## Credits

Boss names are references to characters from other games and are used here as a fan tribute. All rights to those characters belong to their respective owners.
