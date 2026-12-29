# BGMI 2D: Top-Down Battle Royale

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2.5%2B-00A86B)
![License](https://img.shields.io/badge/License-MIT-F2B830)
![Assets](https://img.shields.io/badge/External%20Assets-Zero%20Required-4C8BF5)

A 2D top-down battle royale game written in Python with `pygame`. You drop onto a 3200x3200 map with 27 AI bots, loot buildings, stay ahead of the shrinking Blue Zone, and fight over supply drops.

## Gameplay

- **3200x3200 Map:** Named compounds (*Pochinki, School, Rozhk, Mylta, Georgopol, Military Base*, etc.), roads, rocks, trees, and enterable buildings with walls and doorways.
- **Weapons:**
  - **P92** (9mm Pistol)
  - **M416** (5.56mm Assault Rifle)
  - **AKM** (7.62mm Assault Rifle — higher damage and recoil)
  - **UMP45** (.45 ACP SMG)
  - **S12K** (12 Gauge Shotgun — 7-pellet spread with knockback)
  - **AWM** (.300 Magnum Sniper — found in supply drops)
- **Loot, Gear & Healing:** Ground spawns inside and outside buildings, Level 1-3 vests and helmets with durability, First Aid Kits (heal up to 75 HP), Bandages, Energy Drinks (boost bar for passive regen and speed), and death crates dropped by eliminated players/bots.
- **6-Phase Blue Zone:** White next-safe-zone indicator, shrinking blue ring, phase timers, and increasing DPS per phase.
- **Supply Air Drops:** Periodic parachuting crates marked on the minimap with red smoke, containing an AWM, `.300 Magnum` ammo, and Level 3 armor.
- **27 AI Bots:** Finite-state bots that loot compounds, rotate away from the Blue Zone, strafe in fights, attack the player and each other, and heal when low on HP.
- **No External Assets:** All visuals (shadows, muzzle flashes, tracers, hit markers, particles) are drawn with `pygame`, and sound effects are synthesized in code via `math`/`array` and `pygame.mixer.Sound` (skipping audio on headless setups).

## Controls

| Key / Input | Action |
| :--- | :--- |
| `W` `A` `S` `D` | Move |
| `Mouse Move` | Aim |
| `Left Click` | Fire (hold for full-auto AR/SMG) |
| `R` | Reload |
| `1` / `2` or `Scroll` | Switch weapon slot |
| `F` | Pick up loot / open Death Crate / open Supply Drop |
| `4` | Use First Aid Kit (uses a Bandage if out of First Aid Kits) |
| `5` | Drink Energy Drink (+40 Boost) |
| `6` | Apply Bandage (+18 HP up to 75) |
| `M` | Toggle large map |
| `N` | Mute / unmute SFX |
| `ESC` | Pause menu / close map |

## Project Layout

```text
.
├── main.py              # Entry point
├── config.py            # Screen, world, weapon stats, armor, colors, zone phases
├── requirements.txt     # Only depends on pygame
├── LICENSE              # MIT License
├── .gitignore           # Python and IDE ignores
└── src/
    ├── __init__.py
    ├── game.py          # 60 FPS loop, state machine, camera, combat, collisions
    ├── entities.py      # Combatant base, Player, Bot AI, Bullet, Particle
    ├── weapons.py       # Weapon dataclass, cooldowns, and factory functions
    ├── loot.py          # Ground loot, DeathCrate, SupplyDrop, icons
    ├── world.py         # Map generator, buildings, spatial-hash collision & LOS
    ├── zone.py          # 6-phase shrinking BlueZone logic
    ├── hud.py           # HUD overlay, minimap cache, full map, kill feed, menus
    └── sound.py         # Synthesized SFX with silent fallback if no audio device
```

## Setup & Running

### 1. Clone the repository
```bash
git clone https://github.com/astikstark/2D_battle_royale.git
cd 2D_battle_royale
```

### 2. Create a virtual environment
```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```
*(Works with `pygame-ce` as a drop-in replacement for `pygame`.)*

### 4. Run the game
```bash
python main.py
```

## Planned Ideas

- [ ] Frag and Smoke Grenades
- [ ] Drivable vehicles (Dacia / Buggy) on roads
- [ ] Weapon attachments (Red Dot, Extended Mag, Compensator)
- [ ] Squads mode (4v4v4 AI teammates) and local LAN multiplayer
- [ ] Saved match history and local leaderboard stats

## License

Released under the [MIT License](LICENSE).
