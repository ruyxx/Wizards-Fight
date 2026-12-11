# Wizard's Fight

A top-down 2D action RPG built in **Unity 6 and C#**, made as my bachelor's thesis project at VIŠER Belgrade (*"Development of the 2D computer game Wizard's Fight"*, mentor: Dr Zoran Ćirović).

You play a wizard fighting through four themed levels, each ending in a multi-phase boss fight. Along the way you collect weapons and loot, level up, unlock skills and spells, and return to camp between runs. The game runs on **Windows and Android**.

## Features

- **4 levels with 4 bosses**: each level has its own hazards, story and a boss with several attack phases
- **Combat**: aimed spell casting, special attacks, dash, 4 learnable spells, elemental effects (fire, frost, poison, chain lightning)
- **Weapons and loot**: weapon system with rarities, loot tables, chests, unique items and potions
- **Progression**: experience and levels, a skill tree, perk choices and equipment
- **Enemies**: 6 enemy types (melee fighters, archers, bombers, shieldbearers, skeletons, slimes) plus elite variants with special traits (healer aura, frost aura, blink, volatile core)
- **Extra game modes**: Endless waves, a Daily Challenge with date-based rules and its own leaderboard, bounties, Rift and Torment modes
- **Camp hub** between levels, lore notes, levers, gates, traps and breakable walls
- **Save system** so you can continue where you left off
- **Controls**: keyboard and mouse with rebindable keys, gamepad support, and touch controls on Android
- **HUD**: health and mana bars, hotbar, minimap, damage numbers, boss health bar, objectives and run timer

## Levels

| # | Level | Boss | What makes it different |
|---|---|---|---|
| 1 | The Dungeon | Dark Sorcerer | Chambers that get harder the deeper you go; find the lever to open the boss door |
| 2 | Ember Depths | Magma Golem | Lava that burns while you stand in it (dash across) and fire vents in the floor |
| 3 | Frozen Crypt | Frost Lich | Slippery ice, chilling vents, and a boss that teleports around its tomb |
| 4 | Shadow Temple | Shadow King | Darkness: you only see as far as your own light reaches |

## Controls (keyboard and mouse)

| Action | Key |
|---|---|
| Move | W A S D |
| Aim / cast spell | Mouse / Left click |
| Special attack | Right click |
| Dash | Space |
| Interact | E |
| Spells 1–4 | Q, R, F, G |
| Weapons 1–5 | 1, 2, 3, 5, 6 |
| Potion | 4 |
| Map | M |
| Inventory | B |
| Skill tree | K |

All keys can be changed in the settings. Gamepads are supported, and Android uses on-screen touch controls.

## Technical highlights

- **A\* pathfinding**: when an enemy loses sight of the player, it finds a path around walls using A\* on a tile grid, with a search budget so it stays cheap with many enemies on screen
- **Rule-based enemy AI** for regular enemies and bosses, with telegraphed hazards so the player can react
- **Data-driven design**: weapons, loot and items are defined as ScriptableObjects, so new content can be added without changing code
- **Modular architecture**: 120+ C# scripts organised by system (Core, Player, Combat, Enemies, Items, Levels, Modes, UI, Save), using interfaces such as `IDamageable` and `IInteractable`
- **Save system**: game state is serialised to JSON with `JsonUtility` and stored with `PlayerPrefs`
- **Daily Challenge**: the date is used as a random seed, so every player gets the same rules on the same day
- **Unity Editor tools** (`Assets/Editor`) for setting up the game, decorating dungeons and making Android builds
- **Testing**: playtested every level and boss fight, fixed bugs found during play and balanced difficulty based on player feedback

## Project structure

| Folder | Contents |
|---|---|
| `Scripts/Core` | Keybinds, gamepad and touch input, settings, camera, runtime sprites |
| `Scripts/Player` | Movement, combat, health, mana, equipment, weapons, potions, progression, skills |
| `Scripts/Combat` | Projectiles, damage, spells, lightning, poison, explosions |
| `Scripts/Enemies` | Enemy AI, health, levels, A\* navigation, bosses and elite variants |
| `Scripts/Items`, `Scripts/Weapons` | Items, loot tables, chests, weapon data and rarity |
| `Scripts/Levels` | Level definitions, doors, levers, gates, traps, lore notes, camp |
| `Scripts/Modes` | Endless, Daily Challenge, bounties, Rift, Torment, leaderboard |
| `Scripts/UI` | HUD and menus (inventory, character, skill tree, settings) |
| `Scripts/Save` | Saving and loading game progress |
| `Editor` | Editor-only tools for content setup and builds |

## How to run

1. Install **Unity 6000.3.9f1** (Unity 6) through Unity Hub.
2. Clone the repository:
   ```
   git clone https://github.com/ruyxx/Wizards-Fight.git
   ```
3. Open the folder in Unity Hub (**Add → Add project from disk**).
4. Open `Assets/Scenes/MainMenu.unity` and press **Play**.

To build, use **File → Build Profiles** and choose Windows or Android.

## Author

**Mateja Nikolić**: [LinkedIn](https://www.linkedin.com/in/mateja-nikolic) · [GitHub](https://github.com/ruyxx)
