# Changelog

All notable changes to Dark Souls 2 Ultimate Cheat Engine Table (frullo edition).
Download: https://www.nexusmods.com/darksouls2/mods/1830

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
