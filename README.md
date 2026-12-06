# Dawn of War IV QWERTY rebinds

A Warcraft III–style grid layout for *Warhammer 40,000: Dawn of War IV*. Command, build, produce, research and wargear actions sit on **QWERT / ASDFG / ZXCVB**. Attack move is **A**, as in Warcraft III.

Copy `HotkeyPreset_Custom.json` into the game's Documents folder (see [Install](#install)). The `id` values in the file are the game's own binding IDs. Do not invent new ones; the game ignores unknown IDs.

## Layout

### Camera

| Action | Key |
| --- | --- |
| Pan | Arrow keys, screen edge, or middle-mouse drag (WASD unbound) |
| Rotate clockwise / counter-clockwise | Mouse forward / back buttons (Q and E unbound) |
| Zoom | Mouse wheel, Page Up / Page Down |
| Free look | Alt |
| Reset | Backspace |

### Squad orders

| Action | Key |
| --- | --- |
| Attack move | A |
| Halt | S |
| Reinforce | D |
| Retreat | Z |
| Toggle unit stance | X |
| Toggle combat preference | C |
| Abilities 1–5 | Q W E R T |
| Attached abilities 1–5 | Ctrl + Q W E R T |
| Attach unit | V (default) |
| Toggle wargear menu | U (default) |

### Build menu and wargear

Build menu still opens with **B**. Build structures 1–10 and purchase wargear 1–10 share the same keys. Attached wargear uses Ctrl plus the same grid.

| Slots 1–10 | Q W E R T A S D F G |
| --- | --- |
| Attached wargear 1–10 | Ctrl + Q W E R T A S D F G |

### Structures (building selected)

| Action | Key |
| --- | --- |
| Produce unit 1–5 | Q W E R T |
| Produce unit 6–10 | U I O P [ |
| Structure abilities 1–4 | A S D F |
| Set rally point | G |
| Start research 1–5 | Z X C V B |
| Demolish | Delete |

### Reserves and stratagems

| Action | Key |
| --- | --- |
| Reserve menu | Y |
| Reserve unit 1–5 | Q W E R T |
| Reserve unit 6–10 | U I O P [ |
| Stratagems 1–4 | F1 F2 F3 F4 (default) |
| Stratagem 5 | F7 |

Control groups (1–0), Tab, Shift to queue orders, Ctrl+A (select all on screen), F5 / F9 (quick save / load), F6 / F8 / F11 / F12 (jump to HQ and production/research buildings), Space and Pause stay at the defaults. F7 is used for Stratagem 5, so it is no longer free for “Select Production Structure 1”.

## Notable changes from the defaults

- WASD no longer pans the camera; Q and E no longer rotate it.
- Demolish is on Delete, so T can be Produce unit 5.
- The build menu and the wargear menu share one grid.
- Structure abilities are A S D F (a contiguous block); rally is G.
- Attached abilities and attached wargear follow the same letters as the unattached versions, with Ctrl.
- Produce and reserve units 6–10 sit on U I O P [ (one key left of the default I O P [ ] row).
- Stratagem 5 is bound to F7 (unbound in the default layout).

## Install

1. Quit Dawn of War IV.
2. Back up `%USERPROFILE%\Documents\DawnOfWar4\HotkeyPreset_Custom.json` if it already exists.
3. Copy this repo's `HotkeyPreset_Custom.json` into `%USERPROFILE%\Documents\DawnOfWar4\`, replacing the file of the same name.
4. Consider turning off Steam Cloud for the game, or keep the local file if Steam asks about a conflict.
5. Launch the game and set **Settings → Controls → Hotkey Preset** to **Custom**.

## Restore

Replace `HotkeyPreset_Custom.json` with the backup from step 2, or use **Restore Defaults** on the Controls tab and switch back to the Standard or Classic preset.
