# 🚀 Space Cadet

**A 1976 Fairchild Channel F–style side-scrolling shooter.** Stop #3 on my *Tour de Systems*, where I build one small game for each classic video game system, inside that system's real limits.

## The System

The **Fairchild Channel F** (1976) was the first home console to use interchangeable ROM cartridges. Games were software running on a processor, not hardwired circuits, so for the first time a home game could keep score, track rules, and run a computer opponent.

It was still very limited, and Space Cadet follows the same rules:

| Limit | Channel F | Space Cadet |
|---|---|---|
| **Screen** | About 102 × 58 visible pixels | 102 × 58 |
| **Color** | 8 colors, no more than 4 in any row | Never more than 4 in a row |
| **Memory** | 64 bytes of working RAM | Tracked against a 64-byte budget |
| **Sound** | Three beep pitches: 500 Hz, 1 kHz, 1.5 kHz | Every sound and tune uses only those three |
| **Sprites** | None. The processor redrew every pixel itself | Kept to 8 moving objects at a time |

The 8-object cap, the CPU budget, and the memory bookkeeping are my design rules for staying in the spirit of the hardware, not exact hardware specs. The color palette is approximate.

## How to Play

Fly through 20 levels of asteroids and enemy ships.

| Control | Action |
|---|---|
| **← ↑ → ↓** | Move your ship |
| **Space** | Fire straight ahead (one volley on screen at a time) |
| **Shift** | Launch a rocket |
| **Q / E** | On the title screen, pick your starting level |
| **P** | Hold (pause) |
| **R** | Reset |

Asteroids block your shots. Enemy fire flies right through them.

### Rocket

Pull **Shift** to launch. Time nearly stops, stars included. The rocket flies slowly forward at a fixed speed. Use **↑ ↓** to fire its side thrusters. It drifts, so thrust the other way to stop. You get three rockets per level, and rocket kills score double.

### Fast Run

Fly to the middle of the screen and keep holding **→** to rush ahead faster. Letting go or getting hit ends the run. A rocket launched during a run keeps it going.

- **2 enemy ships** in one run earns an extra life, up to 4.
- At 4 lives, **3 ships** in one run widens your volley one step: **1 → 3 → 5 → 7** shots in a V. Each hit costs you one step.
- At 7 shots, a fast-run bonus scores **500 points**.

### The Enemy

- **Red ships** go down in 1 hit.
- From **level 6**, **gray-winged ships** take 2 hits.
- From **level 13**, **all-gray ships** take 3 hits.
- Armor comes off as gray plating, one layer per hit. Every shot that connects counts, and so does a nearby explosion.
- Enemy ships fly in, take a position on the right side of the screen, and stay there until you shoot them down.
- Once your volley reaches **5 shots**, enemies start firing **homing missiles**. Your shots can't stop them, so keep moving. A rocket can.

### Chain Reactions

Anything that explodes hits whatever is right beside it. Chained kills score extra.

### Getting Hit

Your ship explodes, then reappears blinking. On your last life, everything drops into slow motion while it goes.

## Levels

Each level gets faster, with more ships, sharper enemy aim, and tougher armor. Every fifth level brings a huge asteroid, and clearing levels 5, 10, and 15 gives an extra life.

Beat level 20 and your ship docks with the mothership. Training complete.

## Running It

Space Cadet is a single HTML file. No install and no build step.

- **Play locally:** download the HTML file and open it in any modern browser.
- **Play online:** host it on GitHub Pages and share the link.

Click the game once so it picks up your keyboard. Space Cadet needs a keyboard to play.

## Tour de Systems

| Stop | System | Game | Build Time |
|---|---|---|---|
| 1 | Early arcade | *Shockput* | ~2 hrs |
| 2 | Magnavox Odyssey | *Firefly* | ~3 hrs |
| 3 | Fairchild Channel F | *Space Cadet* | — |

## Credits

Designed, tested, and tuned by Nathan Holland, with coding help from Microsoft Copilot.
