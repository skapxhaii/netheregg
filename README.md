# Nether Egg (Fabric 1.21.11)

**Status: not yet compiled or played.** It was written where Minecraft could not be
downloaded. If the build shows errors, send them back and they can be fixed.

## Build it

1. Install a JDK 21 (for example Temurin 21 from adoptium.net).
2. Unzip, open a terminal in the `netheregg` folder.
3. Windows: `gradlew.bat build` — Mac/Linux: `./gradlew build`
4. The mod is `build/libs/netheregg-1.0.0.jar`. The first build takes a while.

No Java? Put the folder in a GitHub repository (keep the hidden `.github` folder),
open the Actions tab and download `netheregg-jar` when the run finishes.

## Install

Put the jar and Fabric API (for 1.21.11) in `mods`. On a server, both the server and
every player need them. **Back up your world first.**

## Commands (need operator / cheats on)

| Command | What it does |
|---|---|
| `/netheregg activate` | Starts at where you stand (stand at the egg) |
| `/netheregg activate x y z` | Starts at those coordinates |
| `/netheregg status` | Size, stage, speed |
| `/netheregg pause` / `resume` | Freeze or continue |
| `/netheregg speed 20` | Faster, useful for testing (1 is normal) |
| `/netheregg restore confirm` | Undo everything in loaded chunks |
| `/netheregg spawn powder` / `gun` | Summon a trader where you stand |
| `/netheregg event netherrack_spire` | Force an event |

## Stopping it, Terraria style

- A trench or wall of blocks it cannot convert, **3 blocks wide**, stops it.
  It can reach in every direction, so dig or build deep too.
- **Sunflowers** protect blocks within 2 blocks.
- **Purification Powder**: 1 emerald for 5. Cleans a tiny patch.
- **Purification Gun**: 64 emeralds + 2 diamond blocks. Solution is 6 emeralds for 32.
- If every corrupted block is purified, it is dead until you activate it again.

## Differences from Terraria

- It only spreads while a player is online, and only in loaded chunks.
- Natural nether blocks and ones you place yourself are not infected and do not spread.
- Purifying restores the exact block that was there before.
- Chests and other blocks that store things are never converted.
- It stops growing at 200,000 blocks, to protect performance (`Tuning.java`).

## Events

A new stage comes every 20 minutes of active spreading. From stage 1, structures can
erupt at random: spires (1+), basalt pillars (2+), broken portals (3+), fortress ruins (4+).
