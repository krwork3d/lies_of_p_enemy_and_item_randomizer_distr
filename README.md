# Lies of P — Enemy and Item Randomizer

![Randomizer main window](screen/main.jpg)
![interface](screen/interface.png)

Ladies and gentlemen, allow me to present to your attention a randomizer for Lies of P with DLC support, shuffling of enemies, items, blade and handle skills, as well as P-Organ skills.
Tested on game version 1.13.1 and newer.

I reworked enemy scaling — now their health, damage and other stats match the chapter they ended up in. Shuffled weapons, blade and handle skills and the P-Organ completely change the familiar gameplay and force you to adapt your build to whatever you find each time. Also important — the behavior of Arlecchino's second phase on foreign arenas has been fixed, now he doesn't fly outside the arena and can be killed normally

- Correct operation has been tested starting from game version **1.13.1.0** and continues to be verified on all subsequent versions from Steam.
- Shuffling is supported in the **DLC**.
- All weapons — regular and special — can be combined with each other

> Running requires **.NET 10 Desktop Runtime (x64)** — [download](https://dotnet.microsoft.com/download/dotnet/10.0).

> Auto-upgrade, auto-equip and future features require **UE4SS** — [download](https://www.nexusmods.com/liesofp/mods/259).

Setup and installation guide - [`auto_upgrade_install.md`](docs/auto_upgrade_install.md)

Rules for item placement in random races mode - [`race.md`](docs/race.md)

---

## ❤️ Support the project

The best support is to play through the game with the randomizer and give feedback:

- reports of **bugs** and softlocks;
- notes on **balance** and any **difficulties** you run into;
- simply your **general impressions** — what worked and what should be fixed, maybe it was too hard for you or, on the contrary, too easy.
If you'd like to support the project financially — you can send a donation: [DonationAlerts](https://www.donationalerts.com/r/krwork3d)

<table>
  <tr>
    <td><img src="screen/1.jpg" alt="Screenshot 1" width="400"></td>
    <td><img src="screen/2.jpg" alt="Screenshot 2" width="400"></td>
  </tr>
  <tr>
    <td><img src="screen/3.jpg" alt="Screenshot 3" width="400"></td>
    <td><img src="screen/4.jpg" alt="Screenshot 4" width="400"></td>
  </tr>
</table>

---

## 📖 How to use

Important — for correct operation a fresh version without installed mods is desirable. So far, conflicts have been identified with other randomizers, as well as with Archipelago.

To use the functionality of auto-upgrading found weapons and auto-equip — install **UE4SS** — [download](https://www.nexusmods.com/liesofp/mods/259)

1. You need **.NET 10 Desktop Runtime (x64)** — [dotnet.microsoft.com/download/dotnet/10.0](https://dotnet.microsoft.com/download/dotnet/10.0).
2. Specify the path to the game folder. For Steam it is usually `...\steamapps\common\Lies of P`.
3. Choose the settings.
4. Update the seed number
5. Click "Create file for shuffling".
6. Click "Create randomizer pak". The mod will be assembled and placed in `Paks/~mods`, lua mods will be installed into the UE4SS folder
7. Click "Validate" - the lists for shuffling will be checked for completability and compliance with the settings, the pak will be checked that everything was written into it

Before the first launch, it's worth saving a backup copy of your saves.

How to quickly check that the installation is correct:

- Start a new game
- Reach the point where you get the starting weapon
- If you enabled the "Shuffle blade and handle skills" setting - check that they have changed on the glaive
- Check that the starting weapon is different

If you experience crashes - check that there are no other mods, you can verify the integrity of the game files via Steam. After verification, repeat steps 5 and 6 - the crashes should disappear

---

## ⚙️ Settings

| Setting | What it does |
|---|---|
| Shuffle starting weapon | Random three handles and three blades at the start |
| Allow NG+ items | Yes — replacements include upgraded +1/+2/+3 versions from NG+; No — only first-playthrough items. Enabling this option makes the playthrough easier - you can find sturdy armor pieces right from the start |
| Replace collectibles with useful items | Slots of notes and books are filled with useful loot, making the playthrough easier thanks to a greater number of consumables found |
| How to shuffle enemies | Keep enemy type / everything with everything |
| Elites instead of some mobs, % | Share of regular mobs replaced by elites |
| Weapon enhancement stone drop chance, % | The specified percentage of mobs will have a chance of an enhancement stone added to their drop |
| Weapon drop chance, % | The specified percentage of mobs will have a chance of a handle or blade added to their drop |
| Important items at key checks | Quartz, grindstones, boss souls — in chests, safes, in butterflies |
| Reduce fights between mobs | Don't place hostile factions next to each other |
| Shuffle weapon skills | Fable Arts of handles and blades |
| Shuffle P-Organ skills | Quartz effects |
| Auto-upgrade weapons | Newly picked up weapons will be upgraded to the maximum level already present in the inventory |
| Auto-equip | Picked up items will be equipped automatically - the weapon always goes into the first slot, an amulet into the first slot, the last one is removed, the rest shift, defense elements - frame, converter, etc. - go to their places |
---

## 🎚 Recommended presets

The app has settings presets:

- **Easy** - weapon auto-upgrade enabled, important items will be at key checks, NG+ items allowed, notes and the like replaced with useful items
- **Normal** - weapon auto-upgrade enabled, quartz is also shuffled, blade and handle skills and P-Organ skills are shuffled too, items can be anywhere, NG+ items allowed
- **Hard** - auto-upgrade disabled, everything is shuffled, NG+ items are not given, items will be anywhere, blade and handle skills and P-Organ skills are shuffled
- **French challenge** - a real challenge for the most desperate - you must complete the game without dying and defeat all bosses under the set conditions


---

## ⚠️ Unresolved issues

- **Parade Master's arena** — if the enemy didn't appear immediately, walk to the other end of the arena and re-enter: on the next appearance the replacement will become active.
- **Victor's first phase, Swamp Monster's spawn and the Sorrowful Ruin Keeper** — outside their arena they can't die, so you won't see them as a replacement for anyone. Don't worry — I picked worthy candidates so you won't get bored.
- **Veronique and Lumacchio** — they haven't been correctly replaced yet due to the dialogues with them, so they stay in their places.
- **Black Rabbit Brotherhood** — the second encounter stays in its place due to the script that opens the elder's coffin.
- **Bridge before the cathedral** - no matter how I shuffle, the set of enemies there is terrible. Don't be scared, they can all be killed, but it will be a struggle

---

Otherwise the game with shuffling can be completed without needing to disable the randomizer — all key items will be given when they should be. Nevertheless, alone I physically can't catch all cases of bugs or softlocks; if you encounter one — write me a private message.

Quest items and quartz in shops are not shuffled - this is needed to preserve an adequate leveling balance

I deliberately limited the shuffling of large-denomination ergo so that players don't get too much ergo early in the game. According to my testing, in the randomizer I reached key points at roughly the same character level as in the vanilla version. With weapons - it all depends on luck, sometimes half the game goes by with an unupgraded weapon - there were no first enhancement stones anywhere, and sometimes by chapter 3-4 I had already found enough stones in the locations.

## 🛠 Manual replacement

In case of a softlock or if you want to test something — there is a **manual replacement section**. You can replace a specific enemy, boss, or a specific item. It's handy for experiments or in softlock cases, so you don't have to do the shuffling again.

---

## 📝 Changelog

The full list of changes by version is in [`CHANGELOG.md`](CHANGELOG.md)

---

## 📬 Feedback

Project news, discussions and bug reports — in the randomizer's Telegram channel: [t.me/lies_of_p_enemy_and_item_random](https://t.me/lies_of_p_enemy_and_item_random).

---

## 🙏 Acknowledgements

- [Lorian](https://www.youtube.com/@LoriantheEldenPrince) — for the test public playthrough and ideas on how to fix Arlecchino.
- [merl1n](https://www.youtube.com/@merl1n389) — for the test public playthrough, for ideas on how to fix Arlecchino, and the hint on how enemy scaling should correctly work.

> Inspired by the [FiendBusa/LiesOfPEnemyRandomizer](https://github.com/FiendBusa/LiesOfPEnemyRandomizer) repository — thanks to the author, I borrowed some solutions.
