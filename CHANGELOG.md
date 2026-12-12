# Changelog

All notable changes to Dark Souls 2 Ultimate Cheat Engine Table (frullo edition).
Download: https://www.nexusmods.com/darksouls2/mods/1830

## 3.1
- New cheat: Permanent Buffs (Cheats > Resources): buffs from items and spells (Brightbug, Pine Resins, Magic Weapon...) never run out while it is on, the light on your weapon too
- Fix: on some PCs Repair All Gear, the Character Editor (weapon, armor, Estus), ItemGib Inventory and STATS could not read the inventory ("Could not read your inventory"): the table now finds it by itself

## 3.0
- New cheats: Souls Multiplier (x2 / x5 / x10, more souls from enemies and soul items, also with Seamless Co-op), Damage Dealt Multiplier (x2 / x5 / x10), Damage Taken Multiplier (x0.25 / x0.5 / x2), One-Hit Kill, Unlimited Lock-On Range, God Mode (no damage), Full Restore (HP, Estus and spells back to full anywhere), Estus Heals Fully, Free Level Up (no souls), No Stat Requirements (weapons and shields), Turn Off All Cheats
- New window NPC Menus: every blacksmith and vendor, level up, respec, rename, rest at Majula with one click, and NPC status (see who is hostile or dead, pardon hostile NPCs), with a search box
- ItemGib: new Inventory mode (see only what you have, change quantity, level and infusion, remove items, Undo); new look, kits shown only when "Kits" is ticked
- BACKUP: everything in the page (no Backup Manager window), ticks for normal and Seamless Co-op saves, only the saves in your account folder, simple names (your save + the date + .bak), automatic backups (ending in -auto) when the table is enabled and then as often as you choose (5 minutes to 2 hours, 30 minutes by default; the last 10 are kept, tick to turn them off)
- HOME redesigned and reorganized: animated bonfire on the HOME page, MAIN FEATURES ordered like the table with smaller buttons (untick "Compact" for the descriptions), the Matrix symbol is now in CREDITS
- New look for HOME and every window: rounded buttons, new tick boxes, buttons change colour softly when you point at them, EN / IT in light violet
- CHEATS: in 7 groups (Protection, Resources, Combat, Rewards & Progress, Equipment, Movement, Enemies), smaller buttons, the key next to the name, new "Turn off all cheats" button
- STATS in sections: character (class, HP, stamina, equip load), attributes, progress (covenant rank), equipment (weapons with level and infusion, armor, rings, Estus), resistances, this session (time, souls gained, deaths)
- SETTINGS: change your hotkeys right in the page (no Keybinds window)
- Item Discovery Boost moved to Cheats > Rewards & Progress; it, the Souls Multiplier and the damage multipliers have a small button in HOME to pick the value
- Character Editor: buttons rearranged in groups
- In Italian (IT) the features and cheats in HOME have Italian names
- Fix: the Add Souls window and the Soul Memory WARNING window were grey instead of black with Cheat Engine 7.7

## 2.4.1
- Fix: ItemGib "The game data 'ItemParam' was not found" with mods that load the game data as loose files (loose params): the table now finds it there too

## 2.4
- HOME: rounded buttons on every page (MAIN FEATURES, CHEATS, STATS, BACKUP, SETTINGS, CREDITS)
- HOME: Player Speed and Game Speed have a small button with the speed: click it to pick one (x1 = off)
- HOME: New Game+ Cycle and Bonfire Intensity are now in MAIN FEATURES, with a small button to pick the value
- Fix: "&" in the section titles was shown as an underlined letter ("Items _Souls")
- Fix: the Character Editor was grey instead of black with Cheat Engine 7.7
- Fix: Bonfire Intensity showed "?" in many areas: it now uses the bonfire you last rested at
- Fix: ItemGib "The game data was not found" on some PCs: the table now searches all the game memory for the game data
- Fix: Character Editor, the level set with Apply Weapon / Apply Armor went back to the old one after restarting the game: it is now saved

## 2.3.1
- Fix: on some PCs ItemGib still said "The game data 'ItemParam' was not found": the table now finds the right game data by itself

## 2.3
- Character Editor: attributes now count right away (attack, weapon requirements, HP, stamina...): before, the game used the old values until the area was loaded again
- Fix: Character Editor, Apply Weapon / Apply Armor gave an error ("attempt to index a nil value") until you picked a slot in the menu: now the first slot is used
- Bonfire Warp: the search also finds the area name (for example "Iron Keep" lists all its bonfires)
- ItemGib: the fix for "The game data was not found" now also works when the table was enabled too early, and the message shows details to report

## 2.2.1
- Fix: on some setups ItemGib did not work ("attempt to perform arithmetic on a nil value"): the table now reads the game data even when a param has an unusual name, and shows a clear message if something is missing

## 2.2
- HOME: new STATS page (name, level, souls, Soul Memory, deaths, hollowing, covenant, journey, last bonfire), with the New Game+ cycle and the bonfire intensity you can change
- World & Progression: New Game+ Cycle and Bonfire Intensity (the area you are in) in the table too
- HOME: search box in MAIN FEATURES and CHEATS
- Character Editor: hollowing level, Become Human (like a Human Effigy) and Become Hollow
- Item Discovery Boost: enemies drop more items (x2, x5, x10)

## 2.0
- HOME ^-^ (was the Table Info): one window with the HOME, MAIN FEATURES, CHEATS, BACKUP, SETTINGS and CREDITS pages; turn options and cheats on and off from there
- SETTINGS page: update check, compact view and your hotkeys
- Keybinds: change the key of every function, with Ctrl / Shift / Alt (SETTINGS > Change keys)
- New default keys: F6 Unlimited Magic, F7 Unlimited Estus, F8 No Fall Damage
- Quick Save Position (F3) and Quick Return to Position (F4)
- Bonfire Warp: favorite bonfires and recent warps
- Character Editor: Soul Level follows the attributes (can be turned off)
- [ Quick Access ]: shortcuts to every window, now also Boss Teleport and Positions
- Cheats split into Survival, Movement, Enemies and Equipment
- New cheat: Player Speed (only your character faster or slower, x0.5 - x3)
- The classic entries the windows use (Bonfire Warp classic, boss teleport list, Save / Restore Position, covenant values, More Character Data) are in Advanced > Classic entries
- "Reallocate Stats" is now "Respec Menu (Reallocate Stats)"
- Update check also works after opening another version of the table in the same Cheat Engine session

## 1.5
- In Italian (IT) the windows show the official Italian names of items, bonfires, areas, bosses and covenants; the search works with both the English and the Italian name
- Character Editor: Undo button (puts back the last 20 changes)
- Quick Access: Covenants instead of Unlock All Bonfires (still in Travel & Teleport and in the Bonfire Warp window)
- Advanced: Rough Replace Script checks the game code first, Additional Magic Slots frees its memory, removed the four Animation entries that never worked (Game Speed does it)

## 1.4
- New Positions window: save your position with a name and go back there, from anywhere
- No Equip Load works again (rewritten without code hooks)
- Despawn / Respawn All Enemies reload the area by themselves
- Session Info and the Lookup scripts in Advanced work again
- Update check: always reads the latest version.txt

## 1.3
- Character Editor: armor level, Estus Flask (flasks and upgrade), new three-column layout
- New windows: Covenants, Boss Teleport (by area, warps to the area first)
- Bonfire Warp: The Far Fire is in Majula, Fire Keepers' Dwelling in Things Betwixt
- ItemGib: export / import kits as text to share them
- Noclip: + / - change the speed
- Game Speed (F11): the whole game faster or slower (x0.5 - x5), x1 puts it back to normal

## 1.2
- Repair All Gear (was Repair Equipped Gear): now really repairs every weapon, shield, armor piece and ring in your inventory, like the blacksmith
- ItemGib: DROP button, drops the chosen items on the ground (even the ones the game does not let you drop)
- Soul Memory shown in the Character Editor and Add Souls, and editable in the Character Editor (offline only!)
- Character Editor: change level and infusion of the weapons in your hands (with the same limits as the game)
- Windows: black background, lilac buttons, violet selection

## 1.1
- Repair Equipped Gear: every equipped weapon, armor piece and ring back to full durability
- Noclip (F10): fly through walls, replaces the old Fly Script that crashed the game (also in Quick Access)
- Backup Manager: Seamless Co-op saves (.co2) too, tick which saves to back up
- Update check: when the table opens it tells you if a newer version is out

## 1.0
- First public release: BACKUP group with Backup Manager (make, restore, open folder), every window in English or Italian (EN / IT buttons), Add Souls window, Unlock All Bonfires asks first, Bonfire Warp grouped by zone, ItemGib kit viewer and favorite stars, cleaner Quick Access, new colors

## 0.3
- Violet and pink colors, ItemGib in English or Italian

## 0.2
- Quick Access, save backup, Bonfire Warp and Character Editor windows, ItemGib favorites / recent / kits, hotkeys

## 0.1
- ItemGib window, new layout, compact view, latest Cheat Engine support, weapon spawning fix
