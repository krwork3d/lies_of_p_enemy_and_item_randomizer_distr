# Installing Lua mods: weapon auto-upgrade and auto-equip

This guide is for Lies of P randomizer users who want to enable
**auto-upgrade of found weapons** (AutoWeaponUpgradeMod) and/or **auto-equip of found
gear** (AutoEquipMod).

Both mods are Lua scripts for **UE4SS**. UE4SS is not included with the randomizer:
you need to install it yourself. The randomizer only places our Lua mods into the
UE4SS folder and registers them in `mods.txt`.

---

## 1. What must be installed beforehand

1. **Lies of P** (obviously).
2. **UE4SS** — installed and working. Checking is simple: if UE4SS is installed
   correctly, a file `UE4SS.log` (and/or a `ue4ss` folder) will appear in the game folder
   next to `LiesofP-Win64-Shipping.exe`, and a UE4SS console/log will appear when the game starts.

Where exactly your UE4SS is located depends on the installation method. We only care about the
**Mods folder** (it contains `mods.txt`, `mods.json` and the mod folders).

---

## 2. Where to look for the Mods folder

There are two most common layouts. In both cases, look for the **folder that
contains `mods.txt` and `mods.json`** — that is the one you need to specify.

### Option A — standard UE4SS installation (the `Mods` folder directly in `Win64`)

```
D:\SteamLibrary\steamapps\common\Lies of P\LiesofP\Binaries\Win64\Mods
```

Next to it (in `Win64`) are `dwmapi.dll`, the `ue4ss` folder, `UE4SS.log`, etc.

### Option B — UE4SS installed into the `ue4ss` subfolder

Some builds/installers put UE4SS into `ue4ss`, and the Mods folder ends up inside it:

```
D:\SteamLibrary\steamapps\common\Lies of P\LiesofP\Binaries\Win64\ue4ss\Mods
```

> **How to avoid confusion:** open File Explorer, go to
> `...\LiesofP\Binaries\Win64`, turn on search and find the file `mods.txt`.
> The folder it lives in is the Mods folder you need. Inside it there should be
> `mods.json` and subfolders like `BPModLoaderMod`, `CheatManagerEnablerMod`, etc.

---

## 3. What to specify in the randomizer

1. Launch **LiesOfPRandomizer**.
2. On the **"Main"** tab, in the top row, find the field
   **"Lua mods install path (UE4SS):"** (next to "Game path").
3. Click the **"Browse…"** button to the right of this field and select the **Mods** folder
   found in step 2 (for example, `...\Binaries\Win64\Mods` or
   `...\Binaries\Win64\ue4ss\Mods`).
4. Make sure the field is filled in. The path can also be typed manually — it is saved
   in `data/settings.json` (the `LuaModsPath` field).
5. In the **"Items and upgrading"** block, tick the settings you need:
   - **"Auto-upgrade of found weapons"** — AutoWeaponUpgradeMod;
   - **"Auto-equip of found gear"** — AutoEquipMod.
6. Click the **"Create randomizer pak"** button.

When building the pak, the randomizer:
- creates the `AutoWeaponUpgradeMod` and/or `AutoEquipMod` subfolders in the selected Mods folder
  with a `Scripts\main.lua` file;
- writes the lines `AutoWeaponUpgradeMod : 1` and/or `AutoEquipMod : 1` into `mods.txt`
  (if the checkbox is cleared, it sets `: 0` and does not delete the mod folder);
- syncs the entry in `mods.json` if the file exists.

> **Important:** if the Lua mods path is not specified, Lua mods are **not installed** — the build log
> will contain the warning "the 'Lua mods install path (UE4SS)' is not set".
>
> If the "Auto-upgrade…" / "Auto-equip…" settings show a **"!"** icon, it means the
> Lua mods path is not specified. After you specify the path, the icon will disappear.

> **Attention!** When building the pak mod, the Lua mod file will be updated (if its MD5
> differs from the version in the randomizer). If you have made changes to the mod files in
> the target directory — make a backup copy.

---

## 4. Verification: how to tell everything worked

1. Launch the game.
2. A few seconds after loading, in the **bottom-left corner** of the screen for ~2 minutes
   a label will appear:
   - `AutoWeaponUpgradeMod:Enabled` — if auto-upgrade is enabled;
   - `AutoEquipMod:Enabled` — if auto-equip is enabled.
3. After ~2 minutes the label will disappear — that's normal.

**If the label appeared — everything is installed correctly**, the mods have loaded and are working.
Additionally, in `UE4SS.log` (in the `Win64` folder next to the game) there will be lines
`[AutoWeaponUpgrade] loaded ...` and/or `[AutoEquip] loaded`, as well as
`[AutoWeaponUpgrade] overlay: показано: ...` / `[AutoEquip] overlay: показано: ...`.

### If there is no label

Check in order:

1. **The path in the randomizer.** It must point exactly to the folder with `mods.txt`.
   Open that folder and make sure the `AutoWeaponUpgradeMod` and/or `AutoEquipMod`
   subfolders have appeared there.
2. **`mods.txt`.** Open the file in the selected Mods folder and make sure the lines are present and
   enabled:
   ```
   AutoWeaponUpgradeMod : 1
   AutoEquipMod : 1
   ```
   (for a disabled mod it must be `: 0`; if you don't need the mod — that's how it should be).
3. **UE4SS is actually installed and loading.** In `UE4SS.log` in the `Win64` folder
   there must be lines `Starting Lua mod 'AutoWeaponUpgradeMod'` / `'AutoEquipMod'`.
   If there is no log or the mods don't start — the problem is with the UE4SS installation, not with the randomizer.
4. **The pak build was performed after specifying the path and ticking the checkboxes.** The settings
   are applied exactly at the moment you click "Create randomizer pak".
5. **Multiple UE4SS installations.** If UE4SS is installed in another location (for example, the game
   is launched through a third-party launcher/mod manager), specify the Mods folder that
   your UE4SS actually reads — the one with `mods.txt` that UE4SS writes mod loading into.

---

## 5. Summary (cheat sheet)

1. Install UE4SS (on your own).
2. Find the Mods folder (where `mods.txt` and `mods.json` live) — usually
   `...\LiesofP\Binaries\Win64\Mods`, but it may be
   `...\LiesofP\Binaries\Win64\ue4ss\Mods`.
3. In the randomizer: "Main" → "Lua mods install path (UE4SS)" → "Browse…" → select
   that folder.
4. Tick "Auto-upgrade of found weapons" and/or
   "Auto-equip of found gear".
5. Click "Create randomizer pak".
6. Launch the game: in the bottom-left corner for ~2 minutes
   `AutoWeaponUpgradeMod:Enabled` / `AutoEquipMod:Enabled` appears — done.
