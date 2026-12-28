# Changelog

Version format: `MAJOR.MINOR.PATCH[-beta]`.

## 1.2.0
- Fixed Markiona - now she is with her puppet on foreign arenas!
- Second encounter with the Black Rabbit Brotherhood - the Elder is now randomized!
- Minor adjustments to item placement

## 1.1.0
- Major refactoring for stability and fewer restrictions
- "Random races" mode - progression items are placed in a special way across chapters, stargazers in chapter 11 are activated when a key item is found, and a small amount of large-denomination ergo is added for leveling up
- You can unlock shortcuts in locations to speed up the playthrough
- Fixed a crash with auto-equip and auto-upgrade enabled (thanks to Destitute, danejerus for testing, debugging and fixes)
- Weapons can now be anywhere, not only where there was a weapon
- Removed the "Shuffle quartz" setting - its amount, as in the vanilla game, will be spread across locations and enemies depending on the settings
- Added a setting to specify the path to Lua mods, auto-equip and auto-upgrade no longer check whether they are enabled or not
- In "Auto-upgrade" and "Auto-equip" an overlay for 2 minutes is added - it does nothing, it just shows that the mod is active
- Fixed the operation of enemy shuffling modes

## 1.0.3
- Update check
- Auto-upgrade of found weapons - optional setting
- Auto-equip of weapons, amulets and armor elements - optional setting
- Random seeds exposed in the interface
- Weapons can end up not only where there was already a weapon
- English language - fixes in reports and in the interface
- Settings presets

## 1.0.2
- Fixed a bug with application language selection
- Interface tweaks to make things more convenient
- Added a button to disable the randomizer

## 1.0.0
Small fixes and preparation for release

## 0.9.5-rc

### New settings

- **Key checks** — the "Important items at key checks" setting: enabling and disabling the placement of important items at key points.
- **Quartz shuffling** — a separate setting for shuffling quartz between world points.
- **Reduce fights between mobs** — a setting to lower the frequency of fights between regular mobs.

### Shuffling mechanics changes

- **Key checks** — added a list of key checks and rules for what can be placed on them.
- **Quartz at key checks** — quartz is placed at key checks in the amount of 20 pieces, taking into account that part of the quartz is unavailable.
- **Expanded list of randomized enemies** — more enemies are shuffled thanks to `enemy_exclusions` tweaks.
- **Elder Black Rabbit is a boss again** — the eldest of the Black Rabbit brothers is a boss again, while the first encounter can be randomized.
- **Markiona's puppet** — no longer randomized as a mini-boss.
- **Enemy classification and item placement** — enemy classification and item placement have been revised.
- **Fighting speculation** — limited speculative items getting into the shuffling pool (`item_exclusions`).

### Interface

- **Interface tweaks** — settings elements updated for the new parameters.

## 0.9.3-beta

### Fixes

- **Arlecchino** — fixed behavior: he no longer flies outside the arena.
- **Duplicate weapon handle drops** — fixed duplication of identical weapon handles dropped from a group of mobs.

### Balance changes

- **"Everything with everything" mode** — now harder: some regular enemies are replaced with elite ones.

### Shuffling mechanics changes

- **Replacing enemies with key drops** — some restrictions removed, more enemies are shuffled (for example, the Redeemer). Replacing the Survivor grants the "Guardian's Promise" gesture.
