# PLANEE — Flight Operations 1.4.0

PLANEE is an offline-ready, 2D HTML5 Canvas arcade flight game. This release expands the fleet to six distinct aircraft and adds more animated aircraft details and collectible sky beacons. It remains a single-file game with no build step or external dependencies.

## Run
- Open `index.html` in a modern browser.
- For GitHub Pages, upload the contents of this ZIP to the repository root.
- No package manager, compilation, internet connection, or external library is required.

## Controls
**Desktop:** W / ↑ climb, S / ↓ descend, A / D steer, Space pulse, Shift boost, P or Esc pause.

**Mobile/tablet:** Left joystick controls steering and altitude. PULSE and BOOST buttons are on the right. The layout supports portrait and landscape screens.

**Gamepad:** Left stick controls the aircraft; common face buttons map to pulse and boost.

## Aircraft fleet
| Aircraft | Flight character | Visual design |
|---|---|---|
| RAVEN Mk.I | Balanced | Classic all-round propeller aircraft |
| WRAITH Mk.II | Agile and fast | Swept lightweight wing |
| IRONCLAD Mk.III | Heavy and durable | Broad twin-engine frame |
| KESTREL Mk.IV | Classic scout | Animated biplane |
| NOMAD Mk.V | Long-range | Twin-propeller ranger |
| PHANTOM Mk.VI | Highest speed | Propeller-free jet with animated exhaust |

Each aircraft has its own speed, handling, hull durability, paint scheme, silhouette, and animation treatment. All six models are selectable from the hangar.

## Features
- Six selectable 2D aircraft and animated hangar previews
- Rotating propellers, twin props, jet exhaust glow, blinking navigation lights, landing gear details, and subtle aircraft movement
- Animated clouds, distant birds, layered mountain/forest/airfield scenery, and speed streaks
- Analog speed/altitude HUD, heading, mission progress, hull condition, and boost meter
- Collectible Sky Beacons that grant score and a credit reward bonus
- Arcade objectives, pulse effects, collisions, score, sectors, and flight debrief
- Engine and hull upgrades, settings, local save, touch controls, and basic gamepad support

## Files
```text
/
├── index.html
├── README.md
├── CHANGELOG.md
├── VERSION
├── LICENSE
└── docs/
    ├── GAME_DESIGN.md
    ├── IMPLEMENTATION_STATUS.md
    ├── ROADMAP.md
    ├── GITHUB_PAGES.md
    └── TESTING.md
```

Progress is stored in `localStorage` for the same browser and origin. Older v1.3 saves are retained. The game is a fictional 2D arcade experience, not a flight simulator.
