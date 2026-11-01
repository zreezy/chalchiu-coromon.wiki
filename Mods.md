# Mods

Here you'll find information about the provided Coromon mods!  

The mods were originally written for v1.1.2 and have been updated for v1.5.4 (Solar2D 2026.3729). See [docs/game](Game-Reference) for a reference of the game's modules per version.

## Available Mods

Every mod's settings (including all hotkeys) can be changed in-game: open the **Loaded Mods** popup
(shown on startup, with the **Mods** button on the title screen, or with the info button next to your gold
in the pause menu), select a mod and press **Settings**. On a settings page the blue button changes the
selected setting (its label says what it does, e.g. **Turn on**, **Next** or **Set key**) and the red button
(or `Esc`) goes back. Changes are saved right away to `mods/<mod>/settings.lua`, there is no save button.

- **Mod Info**
  > Shows the loaded mods on startup and from the pause menu, and lets you change each mod's settings.
  ![Mod Info Screenshot](https://raw.githubusercontent.com/zreezy/chalchiu-coromon/main/assets/mod_info_screenshot.png)

- **Coromon Trainer**
  > Hotkeys for game speed, noclip, catching every Coromon, skipping wild/trainer battles, maxing out your squad,
  > adding gold and items, no energy cost, faster battle intros, hiding the interface and more. Keys, gold amount
  > and the item to give are configurable. Battle cheats are switched off automatically in online battles.
  ![Trainer Screenshot](https://raw.githubusercontent.com/zreezy/chalchiu-coromon/main/assets/trainer_screenshot.png)

  | Default key | Action |
  |---|---|
  | `numPad+` / `numPad-` / `numPad*` | Increase / decrease / reset game speed |
  | `numPad/` | Toggle noclip |
  | `numPad1` | Catch all Coromon |
  | `numPad2` | Skip wild battles |
  | `numPad3` | Max out squad |
  | `numPad4` | Add gold |
  | `numPad5` | Skip trainer battles |
  | `numPad6` | No energy cost |
  | `numPad7` | Fast battle intros |
  | `numPad8` | Hide world interface (screenshots) |
  | `numPad9` | Give item |
  | (unbound) | No move damage (affects everyone) |

- **Potent Alert**
  > A notification and sound when a potent or perfect Coromon appears in a wild battle.

- **XP & Gold Boost**
  > Multiplies battle XP (2x by default) and trainer gold rewards. No effect in online battles.

- **Text Speed+**
  > Dialogue text faster than the game's 3x maximum (6x by default).

- **Area Encounter Info**
  > Press `numPad0` in the overworld to see which Coromon live in your current area, their chances and which ones
  > you've seen, using the game's own world map popup.

- ~~Randomize Evolution~~ (removed)
  > Randomized evolutions are now a built-in option in the game's Custom Difficulty screen, so this mod is no longer needed.
