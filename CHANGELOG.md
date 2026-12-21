# Changelog

## [0.30.0] - 2026-12-21

### Added
- Item install for scripts: `EnsureItems(list)` creates the missing items of a script in the inventory, together with their images. Works with ox_inventory (data/items.lua), qs-inventory (item creator table), qb-inventory (shared items) and ESX (items table).
- `MissingItems(names)` and `PendingItems()` for self checks: which items are missing and which wait for an inventory restart.
- If the server does not let the bridge write into the inventory folder, the result says so with the line to add to server.cfg: `add_filesystem_permission bxnde-bridge write ox_inventory`.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `server/main.lua`
- `server/modules/items.lua` (new)

## [0.29.0] - 2026-12-21

### Added
- Passive 3D texts: new client exports `AddText(data)` and `RemoveText(id)`. A text has a label, an optional second line (`sub`), an icon and a colour. bxnde-interface draws it; without it a plain GTA text is shown. Texts are sent again when bxnde-interface restarts.
- Interaction points take `sub`, `color` and `style` too.

### Changed
- The native interaction provider draws a 3D text instead of a GTA marker.
- Smoother click animation: it always plays to the end, also when the window or the page changes, and pressed buttons come back softly.

### Fixed
- `GetCharacter` on ESX no longer fails when the `users` table has no `phone_number` column.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `client/custom/interact/bxnde-interface.lua`
- `client/custom/interact/native.lua`
- `client/main.lua`
- `client/modules/interact.lua`
- `server/custom/framework/es_extended.lua`
- `types/bridge.lua`
- `web/*`

## [0.28.0] - 2026-12-20

### Added
- Vehicle properties on the client: `GetVehicleProperties(vehicle)` and `SetVehicleProperties(vehicle, props)`. They use the framework's own functions and fall back to a native version with the same keys.
- Owned vehicles on the server: `GetVehicleOwner(plate)`, `GetVehicleProps(plate)` and `SaveVehicleProps(plate, props, merge)`. Tuning and repair scripts can save mods into the garage.

### Files
- `CHANGELOG.md`
- `README.md`
- `client/modules/vehicleprops.lua` (new)
- `fxmanifest.lua`
- `server/modules/vehicles.lua`

## [0.27.2] - 2026-12-20

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [0.27.1] - 2026-12-20

### Fixed
- `AddOwnedVehicle`: the car was not saved when a garage was given and the table has a generated column (qs-advancedgarages `parking`).

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `server/modules/vehicles.lua`

## [0.27.0] - 2026-12-20

### Added
- New server export `AddOwnedVehicle(src, model, opts)`. It gives a car to a player and returns the plate. It writes into `owned_vehicles` (ESX, qs-core) or `player_vehicles` (QBCore, Qbox). A garage name can be given.
- New server export `IsPlateTaken(plate)`.
- New client export `ReloadSkin()`. It loads the saved look of the character again (qs-appearance, illenium-appearance).
- New event: `bxnde-bridge:server:vehicleAdded`.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `client/custom/clothing/illenium-appearance.lua`, `client/custom/clothing/none.lua`, `client/custom/clothing/qs-appearance.lua`
- `client/main.lua`
- `server/modules/vehicles.lua` (new)

## [0.26.0-beta] - 2026-12-19

### Added
- New module: licenses. Scripts can give, check and take away licences (driving, flying, weapon...).
- Works with qs-licensecreator, esx_license, QBCore and Qbox. Without them the bridge keeps the licences in its own table.
- New server exports: `GiveLicense(src, name)`, `HasLicense(src, name)`, `RemoveLicense(src, name)`, `GetLicenses(src)`, `GetLicenseTypes()`.
- New server exports for the licence list of the framework (read by police tablets): `GiveFrameworkLicense`, `HasFrameworkLicense`, `RemoveFrameworkLicense`, `GetFrameworkLicenseTypes`.
- New events: `bxnde-bridge:server:licenseGiven`, `bxnde-bridge:server:licenseRemoved`.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `locales/*.json`
- `server/custom/licenses/es_extended.lua` (new), `server/custom/licenses/esx_license.lua` (new), `server/custom/licenses/none.lua` (new), `server/custom/licenses/qb-core.lua` (new), `server/custom/licenses/qbx_core.lua` (new), `server/custom/licenses/qs-licensecreator.lua` (new)
- `server/modules/licenses.lua` (new)
- `shared/defaults.lua`

## [0.25.0-beta] - 2026-12-19

### Added
- New module: anticheat. A script can ask for a short exception before it does something an anticheat may punish (put a player in a car, delete a car, teleport). This stops false bans.
- Works with XeroShield, FiveGuard, ElectronAC, Icarus and FIREAC. Any other anticheat can be added in `server/custom.lua`.
- New server exports: `AnticheatBypass(src, kinds, ms, reason)`, `AnticheatClear(src, kinds)`, `IsAnticheatBypassed(src, kind)`. Every exception ends by itself.
- `RegisterUsableItem`: the function now also gets the used item (`name`, `slot`, `metadata`).
- New server exports: `GetGloveboxItems(plate)` and `SetItemMetadata(src, slot, metadata)` for qs-inventory, ox_inventory and qb-inventory.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `locales/*.json`
- `server/custom.lua`
- `server/custom/anticheat/ElectronAC.lua` (new), `server/custom/anticheat/FIREAC.lua` (new), `server/custom/anticheat/Icarus.lua` (new), `server/custom/anticheat/fiveguard.lua` (new), `server/custom/anticheat/none.lua` (new), `server/custom/anticheat/xeroshield.lua` (new)
- `server/custom/framework/es_extended.lua`, `server/custom/framework/qb-core.lua`, `server/custom/framework/qbx_core.lua`, `server/custom/framework/qs-core.lua`
- `server/custom/inventory/ox_inventory.lua`, `server/custom/inventory/qb-inventory.lua`, `server/custom/inventory/qs-inventory.lua`
- `server/main.lua`
- `server/modules/anticheat.lua` (new)
- `shared/defaults.lua`, `shared/utils.lua`

## [0.24.0-beta] - 2026-12-19

### Added
- New server export: `GetMemberships(identifiers)`. It tells which gang or restaurant the characters belong to, with their rank. Many characters are read in one call.

### Changed
- Robbery creator skill check: slower, more time for every difficulty.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `extras/qs-robberies-creator/client/custom/skillcheck/bxnde.lua`
- `server/custom/factions/qs-crime-creator.lua`, `server/custom/factions/qs-restaurant-creator.lua`
- `server/modules/factions.lua`
- `types/*.lua`

## [0.23.2-beta] - 2026-12-18

> **Beta:** client performance update, not tested in game yet. Report anything that behaves differently.

### Changed
- Client performance: the interaction key is a key mapping (`+bxnde_interact`, default E, players can rebind it) instead of a key check every frame. The distance check runs every 200 ms near a point and up to every 1.5 s far away; every frame only for the native provider while a marker is drawn.
- Client performance: the death watch gets the death keys of the player state bag by change handlers and checks the natives once a second (was every 500 ms). The wasabi ambulance check only runs while that resource is started.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`, `.github/workflows/release.yml`
- `client/custom/interact/native.lua`, `client/modules/interact.lua`

## [0.23.1] - 2026-12-18

### Fixed
- qs-core: usable items could not be registered (`RegisterUsableItem` was missing), so items like the robbery tablet did nothing when used.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `server/custom/framework/qs-core.lua`

## [0.23.0] - 2026-12-18

### Added
- Robberies: new `robbery` module with the `qs-robberies-creator` provider. It reads every robbery and builds a guide from it: tools needed, loot, money, police, cooldown, minigames, steps and tier (Rush / Standard / No shooting from the name).
- Exports: `GetRobberies(fresh)`, `GetRobbery(id)`, `StartRobbery(source, id)`, `GetRobberyCooldowns(source)`. Local event `bxnde-bridge:server:robberyStarted`.
- Robbery creator extras (`extras/qs-robberies-creator`): Tablet start trigger, notify node through the bridge, and target, progress bar, skill check and notify files that use the bridge (no markers, no 3D texts).

### Files
- `CHANGELOG.md`
- `README.md`
- `extras/qs-robberies-creator/*` (new)
- `fxmanifest.lua`
- `locales/*.json`
- `server/custom/robbery/none.lua` (new)
- `server/custom/robbery/qs-robberies-creator.lua` (new)
- `server/modules/robbery.lua` (new)
- `shared/defaults.lua`
- `types/bridge.lua`

## [0.22.0] - 2026-12-18

### Added
- Discord names: `Bridge.GetDiscordId(source)`, `Bridge.GetDiscordName(source)`, `Bridge.GetDiscordNameByLicense(license)` and `Bridge.GetDiscordNames(licenses)`. The name comes from a database table of the server (e.g. the users of a website), then from the Discord API when a bot token is set (`set bxnde_discord_token`), then from the `DiscordName` custom hook. Names are kept for 24 hours in `bxnde_bridge_discord`, so offline players have one too.
- New settings: /bridgeconfig → General → Discord names (table, id column, name columns).

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `locales/*.json`
- `README.md`
- `server/custom.lua`
- `server/modules/discord.lua` (new)
- `server/modules/settings.lua`
- `shared/defaults.lua`
- `web/*`

## [0.21.1] - 2026-12-18

### Fixed
- `Bridge.IsDead` missed the death state of qs-medical-creator, which stores the down state as a name (`'dead'`, `'lastStand'`) instead of true: dead players could still open menus. Every non-false value of the death state now counts.

### Files
- `CHANGELOG.md`
- `client/modules/interact.lua`
- `fxmanifest.lua`
- `server/main.lua`

## [0.21.0] - 2026-12-18

### Added
- Death check: `Bridge.IsDead()` (client) and `Bridge.IsDead(source)` (server) tell if a player is dead or downed. They read the death state of the common medical scripts (qs-medical-creator, wasabi, ESX, QB and more), the framework data and the ped. A medical script that keeps it elsewhere can be added with the `IsDead` custom hook.
- New client event `bxnde-bridge:client:deathChanged` (dead): fires when the local player dies or is revived, so scripts can close their windows.

### Changed
- Interaction points and player / vehicle targets do nothing while the player is dead or downed.

### Files
- `CHANGELOG.md`
- `client/custom.lua`
- `client/main.lua`
- `client/modules/interact.lua`
- `fxmanifest.lua`
- `README.md`
- `server/custom.lua`
- `server/main.lua`

## [0.20.0] - 2026-12-18

### Added
- Server side security with its own settings page (Security): session token on every request, rate limit and spam protection, payload checks; panel requests without permission are violations. Violations are logged, fire `bxnde-bridge:server:violation` and kick after a number of them.
- Shared UI blocks of every bxnde script (`ui/access.tsx`): permission editor with one rule per action (ACE, groups, jobs) and the Security page.

### Files
- `CHANGELOG.md`
- `README.md`
- `client/custom/dispatch/lb-tablet.lua`
- `client/custom/vehiclekeys/jg-vehiclekeys.lua`
- `client/custom/vehiclekeys/qb-vehiclekeys.lua`
- `client/custom/vehiclekeys/wasabi_carlock.lua`
- `client/modules/panel.lua`
- `client/modules/state.lua`
- `fxmanifest.lua`
- `locales/*.json`
- `server/main.lua`
- `server/modules/misc.lua`
- `server/modules/panel.lua`
- `server/modules/settings.lua`
- `server/security.lua`
- `shared/defaults.lua`
- `shared/utils.lua`
- `web/*`

## [0.19.0] - 2026-12-18

### Added
- `Bridge.GetItems()` returns the picture of every item (`image`, a `nui://` URL read from the inventory: qs-inventory, ox_inventory, qb-inventory, codem, core, origen, tgiann, ak47...). New `Bridge.GetItemImage(name)`.
- UI kit: item pickers show the item pictures; long item names stay on one line and end with "...".
- Shared look: one layout and accent colour for every bxnde script. Saving the look in any bxnde settings panel (or in `/bridgeconfig`) changes it in all of them. New exports `GetSharedLook` and `SetSharedLook`, new server event `bxnde-bridge:server:lookChanged`.
- `Bridge.FindItemsByMetadata(source, item, match)` and `Bridge.RemoveItemsByMetadata(source, item, match)` (server): find and remove only the items whose metadata matches. qs-inventory, ox_inventory and qb-inventory; other inventories fall back to the item count.
- `Bridge.ApplyTheme(ui, sharedOnly)`: settings windows can ask for the shared look without the personal theme.

### Fixed
- After saving the look, the player who saved it loses their personal theme, so every window shows what was saved.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `README.md`
- `client/modules/theme.lua`
- `server/main.lua`
- `server/modules/inventory.lua`
- `server/modules/look.lua` (new)
- `server/modules/panel.lua`
- `server/modules/settings.lua`
- `server/custom/inventory/ox_inventory.lua`
- `server/custom/inventory/qb-inventory.lua`
- `server/custom/inventory/qs-inventory.lua`
- `server/custom/inventory/*`
- `web/*`

## [0.18.1] - 2026-12-16

### Added
- Update check: a few seconds after start the server console shows if a newer version is out, with the changes you are missing and the download link. Only the resource name and the running version are sent. `set bxnde_versioncheck 0` turns it off.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `README.md`
- `server/modules/version.lua` (new)

## [0.18.0] - 2026-12-16

### Added
- `Bridge.SetNameByIdentifier`, `Bridge.GetMoneyByIdentifier` and `Bridge.SetMoneyByIdentifier` (server): change the name and money of a character, online or offline. qs-core, ESX, QBCore and Qbox.

### Changed
- Hungarian texts: progress bar, skill check and text UI names are now in Hungarian.

### Files
- `CHANGELOG.md`
- `README.md`
- `fxmanifest.lua`
- `locales/*`
- `server/custom/framework/es_extended.lua`
- `server/custom/framework/qb-core.lua`
- `server/custom/framework/qbx_core.lua`
- `server/custom/framework/qs-core.lua`
- `server/main.lua`
- `server/modules/framework.lua`

## [0.17.1] - 2026-12-16

### Fixed
- qs-core: group checks now use the qs-adminmenu role (the group ESX scripts see), the metadata group and ACEs, case insensitive.
- qs-core: after a job is registered or removed, the es_extended compatibility resource gets the new job list.
- ESX: group check is case insensitive.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `server/custom/framework/es_extended.lua`
- `server/custom/framework/qs-core.lua`

## [0.17.0] - 2026-12-15

### Added
- `Bridge.RegisterUsableItem(item, cb)` (server): using the item calls `cb(source)`. Works with ESX, QBCore and Qbox (and the inventories that follow them, like qs-inventory and ox_inventory).

### Files
- `CHANGELOG.md`
- `README.md`
- `fxmanifest.lua`
- `server/main.lua`
- `server/custom/framework/es_extended.lua`
- `server/custom/framework/qb-core.lua`
- `server/custom/framework/qbx_core.lua`

## [0.16.2] - 2026-12-15

### Fixed
- ESX: character and player data no longer fail while the inventory that holds the money accounts is stopped or restarting. Money shows 0 for that short time instead of an error on every call.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `server/custom/framework/es_extended.lua`

## [0.16.1] - 2026-12-14

### Fixed
- Opening another page in a panel now always starts at the top of the page, so you do not have to scroll back up.
- Long side menus fade out at the bottom when more items are below. The fade goes away when everything fits.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `web/*`

## [0.16.0] - 2026-12-14

### Added
- New faction sources, read from their database: bxnde-jobscreator, Jobs Creator by jaksam (`jobs_data`), Jobs Creator by Lunar Scripts, and job creators that use the `qs_jobs_data` table.
- New Factions page in `/bridgeconfig`: turn every source to automatic (read while its script runs), always or never, see how many factions each one gave, and hide, rename or retype any faction.

### Changed
- Factions come only from the database of the scripts. The built-in GTA locations and default vehicles are gone.

### Fixed
- The tutorial no longer opens when it is turned off.

### Files
- `CHANGELOG.md`
- `README.md`
- `fxmanifest.lua`
- `locales/ar.json`
- `locales/cs.json`
- `locales/de.json`
- `locales/en.json`
- `locales/es.json`
- `locales/fr.json`
- `locales/hu.json`
- `locales/it.json`
- `locales/nl.json`
- `locales/pl.json`
- `locales/pt.json`
- `locales/ro.json`
- `locales/ru.json`
- `locales/sv.json`
- `locales/tr.json`
- `server/custom/factions/bxnde-jobscreator.lua` (new)
- `server/custom/factions/framework.lua` (deleted)
- `server/custom/factions/jobs_creator.lua` (new)
- `server/custom/factions/lunar_jobscreator.lua` (new)
- `server/custom/factions/qs-crime-creator.lua`
- `server/custom/factions/qs-jobcreator.lua` (new)
- `server/custom/factions/qs-mechanic-creator.lua`
- `server/custom/factions/qs-police-creator.lua`
- `server/custom/factions/qs-restaurant-creator.lua`
- `server/modules/factions.lua`
- `server/modules/panel.lua`
- `server/modules/settings.lua`
- `shared/defaults.lua`
- `types/bridge.lua`
- `web/*`

## [0.15.0] - 2026-12-14

### Added
- New faction data for other scripts: `Bridge.GetFactions()` lists police, sheriff, EMS, mechanic, restaurant and crime factions with their places (stations, garages, shops), vehicles and helicopters.
- Faction readers for qs-police-creator, qs-mechanic-creator, qs-restaurant-creator and qs-crime-creator, plus a framework fallback that uses known GTA places. Open files in `server/custom/factions/`.
- Step-by-step tutorial in `/bridgeconfig`. Task steps only move on when you really did them. Restart it any time with the cap button in the toolbar.
- New setting (Appearance → Tutorials): when the tutorials of every bxnde window start: every open, only until finished once, or never.

### Changed
- Sounds and volume are kept correctly when you save the panel.

### Files
- `CHANGELOG.md`
- `README.md`
- `client/modules/theme.lua`
- `fxmanifest.lua`
- `locales/ar.json`
- `locales/cs.json`
- `locales/de.json`
- `locales/en.json`
- `locales/es.json`
- `locales/fr.json`
- `locales/hu.json`
- `locales/it.json`
- `locales/nl.json`
- `locales/pl.json`
- `locales/pt.json`
- `locales/ro.json`
- `locales/ru.json`
- `locales/sv.json`
- `locales/tr.json`
- `server/custom/factions/framework.lua` (new)
- `server/custom/factions/qs-crime-creator.lua` (new)
- `server/custom/factions/qs-mechanic-creator.lua` (new)
- `server/custom/factions/qs-police-creator.lua` (new)
- `server/custom/factions/qs-restaurant-creator.lua` (new)
- `server/modules/factions.lua` (new)
- `server/modules/panel.lua`
- `server/modules/settings.lua`
- `shared/defaults.lua`
- `types/bridge.lua`
- `web/*`

## [0.14.0] - 2026-12-13

### Added
- Many new integrations, all made from the official docs or source of each resource, or from the ready-made integration files of other scripts on the server:
  - Notify: okokNotify, mythic_notify, wasabi_notify, brutal_notify, lation_ui, wasabi_uikit, 17mov_Hud, esx_notify, ps-ui
  - Progress bar: lation_ui, wasabi_uikit, progressbar (qb), esx_progressbar, rprogress, mythic_progbar
  - Text UI: jg-textui, lation_ui, wasabi_uikit, brutal_textui, cd_drawtextui, esx_textui, ps-ui, 17mov_Hud
  - Interaction points: sleepless_interact, qtarget, lunar_bridge
  - Target menu: sleepless_interact, qtarget
  - Context menu: lation_ui, wasabi_uikit, qb-menu
  - Alert dialog: lation_ui
  - Input dialog: lation_ui, wasabi_uikit, qb-input
  - Skill check: lation_ui, wasabi_uikit, ps-ui
  - Radial menu: qb-radialmenu, lation_ui, wasabi_uikit
  - Inventory: tgiann-inventory, ak47_inventory, core_inventory, origen_inventory, codem-inventory
  - Society account: okokBanking, codem-supreme-banking, wasabi_banking, av_banking, Renewed-Banking
  - Billing: okokBilling, esx_billing, wasabi_billing, codem-billing, av_banking, loaf_billing
  - Revive / heal: wasabi_ambulance_v2, wasabi_ambulance, ak47_ambulancejob, ars_ambulancejob, qbx_medical
  - Vehicle keys: wasabi_carlock, jg-vehiclekeys, brutal_keys, cd_garage, MrNewbVehicleKeys, okokVehicleKeys, jc_vehiclekeys, xd_locksystem, ti_vehicleKeys, vehicles_keys, F_RealCarKeysSystem
  - Fuel: lc_fuel, codem-xfuelv2, okokGasStation, ps-fuel, lj-fuel, BigDaddy-Fuel, ti_fuel, esx-sna-fuel
  - Wardrobe: rcore_clothing, codem-appearance, tgiann-clothing, origen_clothing, p_appearance, ak47_clothing, 0r-clothingv2, sleek-clothestore, raid_clothes, 17mov_CharacterSystem, bl_appearance, qb-clothing, esx_skin
  - HUD: jg-hud, 17mov_Hud
  - Screenshot: screencapture
- New module **Weather sync**: `SetWeatherSync(false)` pauses time and weather for the player (interiors, shells, character creation), `SetWeatherSync(true)` turns it back on. Works with qs-zoneweather, Renewed-Weathersync, cd_easytime, av_weather, qb-weathersync and vSync.
- New module **Dispatch**: `SendDispatch(data)` sends an alert to police or EMS, from the client or the server. Works with qs-police-creator, qs-dispatch, ps-dispatch, cd_dispatch3d, cd_dispatch, codem-dispatchv2 and lb-tablet. `HasDispatch()` tells if a dispatch resource runs.

### Notes
- The automatic detection only changes on servers that run one of the new resources. You can still pick any provider by hand in `/bridgeconfig`.
- Some resources have no export for every function. Then the bridge uses its own fallback: wasabi_ambulance and ak47_ambulancejob heal with the native heal, rprogress cannot be cancelled, a lunar_bridge point is only turned off when it is removed, codem-inventory has no stash export, and some key scripts (xd_locksystem, ti_vehicleKeys, vehicles_keys, F_RealCarKeysSystem, okokVehicleKeys) cannot take keys back.

### Files
- `README.md`
- `client/custom/alert/lation_ui.lua` (new)
- `client/custom/clothing/0r-clothingv2.lua` (new)
- `client/custom/clothing/17mov_CharacterSystem.lua` (new)
- `client/custom/clothing/ak47_clothing.lua` (new)
- `client/custom/clothing/bl_appearance.lua` (new)
- `client/custom/clothing/codem-appearance.lua` (new)
- `client/custom/clothing/esx_skin.lua` (new)
- `client/custom/clothing/origen_clothing.lua` (new)
- `client/custom/clothing/p_appearance.lua` (new)
- `client/custom/clothing/qb-clothing.lua` (new)
- `client/custom/clothing/raid_clothes.lua` (new)
- `client/custom/clothing/rcore_clothing.lua` (new)
- `client/custom/clothing/sleek-clothestore.lua` (new)
- `client/custom/clothing/tgiann-clothing.lua` (new)
- `client/custom/context/lation_ui.lua` (new)
- `client/custom/context/qb-menu.lua` (new)
- `client/custom/context/wasabi_uikit.lua` (new)
- `client/custom/dispatch/cd_dispatch.lua` (new)
- `client/custom/dispatch/codem-dispatchv2.lua` (new)
- `client/custom/dispatch/lb-tablet.lua` (new)
- `client/custom/dispatch/none.lua` (new)
- `client/custom/dispatch/ps-dispatch.lua` (new)
- `client/custom/dispatch/qs-dispatch.lua` (new)
- `client/custom/dispatch/qs-police-creator.lua` (new)
- `client/custom/fuel/BigDaddy-Fuel.lua` (new)
- `client/custom/fuel/codem-xfuelv2.lua` (new)
- `client/custom/fuel/esx-sna-fuel.lua` (new)
- `client/custom/fuel/lc_fuel.lua` (new)
- `client/custom/fuel/lj-fuel.lua` (new)
- `client/custom/fuel/okokGasStation.lua` (new)
- `client/custom/fuel/ps-fuel.lua` (new)
- `client/custom/fuel/ti_fuel.lua` (new)
- `client/custom/hud/17mov_Hud.lua` (new)
- `client/custom/hud/jg-hud.lua` (new)
- `client/custom/input/lation_ui.lua` (new)
- `client/custom/input/qb-input.lua` (new)
- `client/custom/input/wasabi_uikit.lua` (new)
- `client/custom/interact/lunar_bridge.lua` (new)
- `client/custom/interact/qtarget.lua` (new)
- `client/custom/interact/sleepless_interact.lua` (new)
- `client/custom/notify/17mov_Hud.lua` (new)
- `client/custom/notify/brutal_notify.lua` (new)
- `client/custom/notify/esx_notify.lua` (new)
- `client/custom/notify/lation_ui.lua` (new)
- `client/custom/notify/mythic_notify.lua` (new)
- `client/custom/notify/okokNotify.lua` (new)
- `client/custom/notify/ps-ui.lua` (new)
- `client/custom/notify/wasabi_notify.lua` (new)
- `client/custom/notify/wasabi_uikit.lua` (new)
- `client/custom/progress/esx_progressbar.lua` (new)
- `client/custom/progress/lation_ui.lua` (new)
- `client/custom/progress/mythic_progbar.lua` (new)
- `client/custom/progress/progressbar.lua` (new)
- `client/custom/progress/rprogress.lua` (new)
- `client/custom/progress/wasabi_uikit.lua` (new)
- `client/custom/radial/lation_ui.lua` (new)
- `client/custom/radial/qb-radialmenu.lua` (new)
- `client/custom/radial/wasabi_uikit.lua` (new)
- `client/custom/screenshot/screencapture.lua` (new)
- `client/custom/skillcheck/lation_ui.lua` (new)
- `client/custom/skillcheck/ps-ui.lua` (new)
- `client/custom/skillcheck/wasabi_uikit.lua` (new)
- `client/custom/target/qtarget.lua` (new)
- `client/custom/target/sleepless_interact.lua` (new)
- `client/custom/textui/17mov_Hud.lua` (new)
- `client/custom/textui/brutal_textui.lua` (new)
- `client/custom/textui/cd_drawtextui.lua` (new)
- `client/custom/textui/esx_textui.lua` (new)
- `client/custom/textui/jg-textui.lua` (new)
- `client/custom/textui/lation_ui.lua` (new)
- `client/custom/textui/ps-ui.lua` (new)
- `client/custom/textui/wasabi_uikit.lua` (new)
- `client/custom/vehiclekeys/F_RealCarKeysSystem.lua` (new)
- `client/custom/vehiclekeys/MrNewbVehicleKeys.lua` (new)
- `client/custom/vehiclekeys/brutal_keys.lua` (new)
- `client/custom/vehiclekeys/cd_garage.lua` (new)
- `client/custom/vehiclekeys/jc_vehiclekeys.lua` (new)
- `client/custom/vehiclekeys/jg-vehiclekeys.lua` (new)
- `client/custom/vehiclekeys/okokVehicleKeys.lua` (new)
- `client/custom/vehiclekeys/ti_vehicleKeys.lua` (new)
- `client/custom/vehiclekeys/vehicles_keys.lua` (new)
- `client/custom/vehiclekeys/wasabi_carlock.lua` (new)
- `client/custom/vehiclekeys/xd_locksystem.lua` (new)
- `client/custom/weather/Renewed-Weathersync.lua` (new)
- `client/custom/weather/av_weather.lua` (new)
- `client/custom/weather/cd_easytime.lua` (new)
- `client/custom/weather/none.lua` (new)
- `client/custom/weather/qb-weathersync.lua` (new)
- `client/custom/weather/qs-zoneweather.lua` (new)
- `client/custom/weather/vSync.lua` (new)
- `client/main.lua`
- `fxmanifest.lua`
- `locales/ar.json`
- `locales/cs.json`
- `locales/de.json`
- `locales/en.json`
- `locales/es.json`
- `locales/fr.json`
- `locales/hu.json`
- `locales/it.json`
- `locales/nl.json`
- `locales/pl.json`
- `locales/pt.json`
- `locales/ro.json`
- `locales/ru.json`
- `locales/sv.json`
- `locales/tr.json`
- `server/custom/billing/av_banking.lua` (new)
- `server/custom/billing/codem-billing.lua` (new)
- `server/custom/billing/esx_billing.lua` (new)
- `server/custom/billing/loaf_billing.lua` (new)
- `server/custom/billing/okokBilling.lua` (new)
- `server/custom/billing/wasabi_billing.lua` (new)
- `server/custom/dispatch/cd_dispatch.lua` (new)
- `server/custom/dispatch/lb-tablet.lua` (new)
- `server/custom/dispatch/none.lua` (new)
- `server/custom/inventory/ak47_inventory.lua` (new)
- `server/custom/inventory/codem-inventory.lua` (new)
- `server/custom/inventory/core_inventory.lua` (new)
- `server/custom/inventory/origen_inventory.lua` (new)
- `server/custom/inventory/tgiann-inventory.lua` (new)
- `server/custom/medical/ak47_ambulancejob.lua` (new)
- `server/custom/medical/ars_ambulancejob.lua` (new)
- `server/custom/medical/qbx_medical.lua` (new)
- `server/custom/medical/wasabi_ambulance.lua` (new)
- `server/custom/medical/wasabi_ambulance_v2.lua` (new)
- `server/custom/society/Renewed-Banking.lua` (new)
- `server/custom/society/av_banking.lua` (new)
- `server/custom/society/codem-supreme-banking.lua` (new)
- `server/custom/society/okokBanking.lua` (new)
- `server/custom/society/wasabi_banking.lua` (new)
- `server/custom/vehiclekeys/jg-vehiclekeys.lua` (new)
- `server/custom/vehiclekeys/wasabi_carlock.lua` (new)
- `server/modules/misc.lua`
- `shared/defaults.lua`
- `types/bridge.lua`

## [0.13.1] - 2026-12-12

### Fixed
- Pressing E to confirm a placement (for example moving a boss menu in the job creator) also opened the point next to you, and the two windows got stuck. Now no interaction point reacts while a script is in a placement or aiming mode, for a short moment after it, or while a window is open. This works with every interaction provider (qs-textui, native, ox_target, qb-target, bxnde-interface) and also for player and vehicle targets.

### Added
- `IsInteractionBlocked()` and `PauseInteractions(ms)`: scripts with their own key handling can use the same guard.

### Files
- `README.md`
- `client/custom/interact/native.lua`
- `client/main.lua`
- `client/modules/interact.lua`
- `fxmanifest.lua`

## [0.13.0] - 2026-12-12

### Changed
- The bxnde UI (notifications, progress bar, text UI, interaction points, menus, dialogs, key hints, placement preview) moved to a new resource: **bxnde-interface**. Start it right after the bridge. The bridge uses it as the `bxnde-interface` provider and finds it automatically.
- `ShowKeyHints`, `HideKeyHints`, `ShowPlacementPreview`, `HidePlacementPreview` and `CloseMenus` now call bxnde-interface. Scripts do not need any change.
- The "Built-in UI" page is gone from `/bridgeconfig`. Its settings are now in `/interfaceconfig`. The UI sound settings moved to the Appearance page.
- Saved `bxnde` provider choices are changed to `bxnde-interface` automatically.

### Fixed
- The loading spinner is now always in the middle of the content area, on every page and every layout.

### Files
- `README.md`
- `client/custom/*/bxnde-interface.lua` (new, replaces bxnde.lua)
- `client/main.lua`
- `client/modules/interact.lua`
- `client/modules/interface.lua` (new)
- `client/modules/keys.lua` (removed)
- `client/modules/menus.lua` (removed)
- `client/modules/panel.lua`
- `client/modules/preview.lua` (removed)
- `client/modules/widgets.lua` (removed)
- `fxmanifest.lua`
- `server/modules/settings.lua`
- `shared/defaults.lua`
- `shared/utils.lua`
- `web/*`

## [0.12.1] - 2026-12-12

### Added
- bxnde colour picker in place of the browser's native one: saturation / brightness area, hue slider, old / new preview, HEX and RGB inputs, palette and last used colours; Escape closes only the picker. Used by the custom accent colour and the colour rows of the built-in input dialog.

### Fixed
- Confirming a placement or aiming mode with E also opened the interaction point next to the player. Interaction points are hidden and do not react while any resource shows key hints or a placement preview, and for 0.7 s after it ends.

### Files
- `client/modules/interact.lua`
- `client/modules/keys.lua`
- `client/modules/preview.lua`
- `client/modules/widgets.lua`
- `fxmanifest.lua`
- `web/*`

## [0.12.0] - 2026-12-12

### Added
- `ShowPlacementPreview` / `HidePlacementPreview`: a bxnde card floating at the place being chosen, with a perspective ring on the ground, a facing arrow and a beam to the card; red when the place is not allowed. Replaces GTA markers in placement modes.

### Files
- `README.md`
- `client/modules/preview.lua` (new)
- `fxmanifest.lua`
- `web/*`

## [0.11.2] - 2026-12-12

### Fixed
- Opening a submenu of the context menu could close the whole menu and leave the cursor on screen: the menu card now stays open and only swaps its content.

### Added
- Script errors of the bridge NUI are written to the server log (at most 20 per player), so a broken widget can be found without the F8 console.

### Files
- `client/modules/widgets.lua`
- `fxmanifest.lua`
- `server/modules/settings.lua`
- `web/*`

## [0.11.1] - 2026-12-12

### Changed
- The player can walk and jump (WASD, Space) while a context menu, alert or radial menu is open; camera, attack, weapon wheel, pause menu and the menu keys stay blocked. Input dialogs still hold the keyboard for typing.

### Fixed
- A menu or dialog whose window is already closed gives the focus back by itself instead of leaving the player stuck with the cursor in the middle of the screen.
- The built-in context menu, alert, input dialog, radial menu and skill check did not open in game ("attempt to call a nil value (field 'ShowContext')"): loading the client modules reset the shared widget table.
- Notifications printed an "Invalid keyframe value for property filter" warning when their entry animation overshot.

### Files
- `client/modules/menus.lua`
- `client/modules/widgets.lua`
- `fxmanifest.lua`
- `web/*`

## [0.11.0] - 2026-12-12

### Added
- Built-in bxnde UI for every UI module (provider `bxnde`), needs no other resource and is picked first by the automatic detection: notifications, progress bar (bar or circle), text UI, 3D interaction points, context menu, alert, input dialog, radial menu and skill check.
- New exports: `ShowContext`, `HideContext`, `IsContextOpen`, `Alert`, `Input`, `ShowRadial`, `HideRadial`, `SkillCheck`, `CancelSkillCheck`, `CloseMenus`.
- ox_lib providers for the context menu, alert, input dialog and skill check; the ox_lib radial provider can open one-off wheels.
- Global bxnde radial menu (default `F1`, rebindable) for `AddRadialItem` entries when the bxnde radial provider is active.
- Soft UI sounds in every bxnde window and widget (click, toggle, open / close, notifications, progress, menus, skill check), with an on/off switch and volume.
- "Built-in UI" page in `/bridgeconfig`: notification and text UI position, progress style, radial key, sounds and volume, live preview of every widget and a test button for each.
- Progress bars of the built-in provider support icons, scenarios and props, and disable vehicle and combat controls while they run.

### Changed
- The Integrations page shows the built-in provider as "bxnde · built-in bxnde UI" and does not count it as a running resource.

### Files
- `README.md`
- `client/custom/alert/bxnde.lua` (new)
- `client/custom/alert/ox_lib.lua` (new)
- `client/custom/context/bxnde.lua` (new)
- `client/custom/context/ox_lib.lua` (new)
- `client/custom/input/bxnde.lua` (new)
- `client/custom/input/ox_lib.lua` (new)
- `client/custom/interact/bxnde.lua` (new)
- `client/custom/notify/bxnde.lua` (new)
- `client/custom/progress/bxnde.lua` (new)
- `client/custom/radial/bxnde.lua` (new)
- `client/custom/radial/ox_lib.lua`
- `client/custom/skillcheck/bxnde.lua` (new)
- `client/custom/skillcheck/ox_lib.lua` (new)
- `client/custom/textui/bxnde.lua` (new)
- `client/main.lua`
- `client/modules/menus.lua` (new)
- `client/modules/panel.lua`
- `client/modules/theme.lua`
- `client/modules/widgets.lua` (new)
- `fxmanifest.lua`
- `locales/ar.json`
- `locales/cs.json`
- `locales/de.json`
- `locales/en.json`
- `locales/es.json`
- `locales/fr.json`
- `locales/hu.json`
- `locales/it.json`
- `locales/nl.json`
- `locales/pl.json`
- `locales/pt.json`
- `locales/ro.json`
- `locales/ru.json`
- `locales/sv.json`
- `locales/tr.json`
- `server/modules/settings.lua`
- `shared/defaults.lua`
- `shared/utils.lua`
- `web/*`

## [0.10.0] - 2026-12-12

### Added
- Key hints: a bxnde styled prompt at the bottom of the screen for modes like placement or aiming, with keycaps, icons for the mouse wheel, arrows and other keys, a title and a coloured status line. It follows the server look and the personal theme, and replaces the GTA help text in every bxnde script.
- New client exports: ShowKeyHints, HideKeyHints.

### Fixed
- Windows of every bxnde UI no longer catch clicks or the Escape key while they close.
- NUI requests never leave a window waiting: a failed or slow request ends with an empty answer after a timeout.

### Files
- `README.md`
- `client/modules/keys.lua` (new)
- `client/modules/state.lua`
- `client/modules/theme.lua`
- `fxmanifest.lua`
- `server/modules/settings.lua`
- `web/*`

## [0.9.0] - 2026-12-12

### Added
- 15 languages: Hungarian, English, Spanish, German, French, Italian, Portuguese, Polish, Dutch, Turkish, Romanian, Czech, Russian, Swedish and Arabic. The language picker of the settings lists all of them.
- New integration modules: billing (qs-billing), revive / heal (qs-medical-creator, qb-ambulancejob, esx_ambulancejob, native), target menu on players and vehicles (ox_target, qb-target) and radial menu (qs-radialmenu; ox_lib can be picked in the panel).
- New server exports: SendBill, Revive, Heal, OpenPlayerInventory.
- New client exports: AddPlayerTarget, AddVehicleTarget, RemovePlayerTarget, RemoveVehicleTarget, HasTarget, AddRadialItem, RemoveRadialItem.

### Changed
- In the full screen layout every element (text, inputs, buttons, spacing) is larger, scaled to the screen.
- Panels adapt to the width of their own window instead of the screen, so narrow layouts no longer break.

### Fixed
- Content of collapsible blocks (for example the editor sections) could stay invisible after opening.
- The label of a select with a description overlapped its value.
- A missing key of a language falls back to the English text instead of showing the raw key.

### Files
- `client/custom/medical/native.lua` (new)
- `client/custom/radial/none.lua` (new)
- `client/custom/radial/ox_lib.lua` (new)
- `client/custom/radial/qs-radialmenu.lua` (new)
- `client/custom/target/none.lua` (new)
- `client/custom/target/ox_target.lua` (new)
- `client/custom/target/qb-target.lua` (new)
- `client/main.lua`
- `fxmanifest.lua`
- `locales/ar.json` (new)
- `locales/cs.json` (new)
- `locales/de.json` (new)
- `locales/en.json`
- `locales/es.json` (new)
- `locales/fr.json` (new)
- `locales/hu.json`
- `locales/it.json` (new)
- `locales/nl.json` (new)
- `locales/pl.json` (new)
- `locales/pt.json` (new)
- `locales/ro.json` (new)
- `locales/ru.json` (new)
- `locales/sv.json` (new)
- `locales/tr.json` (new)
- `README.md`
- `server/custom/billing/none.lua` (new)
- `server/custom/billing/qs-billing.lua` (new)
- `server/custom/inventory/ox_inventory.lua`
- `server/custom/inventory/qb-inventory.lua`
- `server/custom/inventory/qs-inventory.lua`
- `server/custom/medical/esx_ambulancejob.lua` (new)
- `server/custom/medical/native.lua` (new)
- `server/custom/medical/qb-ambulancejob.lua` (new)
- `server/custom/medical/qs-medical-creator.lua` (new)
- `server/main.lua`
- `server/modules/panel.lua`
- `shared/defaults.lua`
- `shared/utils.lua`
- `web/*`

## [0.8.1] - 2026-12-12

### Changed
- Click animation is darker, slower and smoother: the circle spreads gently and then fades out.
- Every page first shows the loader and plays its entrance animation only after the page and its data are fully loaded (minimum loader time so it never flickers).
- Glossy buttons look the same at every size; disabled buttons are plain grey instead of a faded glow; danger buttons use a calmer red.
- Integrations page: the raw module key under each name is replaced by a short description.

### Files
- `fxmanifest.lua`
- `locales/en.json`
- `locales/hu.json`
- `web/*`

## [0.8.0] - 2026-12-12

### Added
- Many new exports. Server: GetJobName, GetJobGrade, IsOnDuty, IsBoss, HasJob, HasMoney, HasItem, GetOnlinePlayers, NotifyJob, NotifyAll, IsProviderActive, GetFramework, GetLocale, GetVersion, GetSettings. Client: GetIdentifier, GetName, GetJobName, GetJobGrade, IsOnDuty, IsBoss, HasJob, GetMoney, GetProviders, IsProviderActive, GetLocale, GetVersion, ResetTheme, HasPersonalTheme.
- New events: `bxnde-bridge:server:dutyChanged`, `bxnde-bridge:server:settingsSaved`, `bxnde-bridge:client:dutyChanged`, `bxnde-bridge:client:hudChanged`.
- Click animation on every panel: a soft circle spreads from the click point on buttons, tabs, menu items and list rows.
- Full API reference (exports and events) in README.md.

### Changed
- The resource is escrowed. Every integration is its own open file: `client/custom/<module>/<resource>.lua` and `server/custom/<module>/<resource>.lua` (for example `client/custom/notify/ox_lib.lua`). `init.lua`, `types/` and the locales stay open as well.
- Settings table renamed to `bxnde_bridge_settings`; the row of the old shared `bxnde_settings` table is moved on start (the old table is dropped once empty).

### Files
- `README.md`
- `client/custom.lua`
- `client/custom/clothing/illenium-appearance.lua` (new)
- `client/custom/clothing/none.lua` (new)
- `client/custom/clothing/qs-appearance.lua` (new)
- `client/custom/fuel/LegacyFuel.lua` (new)
- `client/custom/fuel/cdn-fuel.lua` (new)
- `client/custom/fuel/none.lua` (new)
- `client/custom/fuel/ox_fuel.lua` (new)
- `client/custom/fuel/qs-fuelstations.lua` (new)
- `client/custom/hud/native.lua` (new)
- `client/custom/hud/qs-interface.lua` (new)
- `client/custom/interact/native.lua` (new)
- `client/custom/interact/ox_target.lua` (new)
- `client/custom/interact/qb-target.lua` (new)
- `client/custom/interact/qs-textui.lua` (new)
- `client/custom/notify/es_extended.lua` (new)
- `client/custom/notify/native.lua` (new)
- `client/custom/notify/ox_lib.lua` (new)
- `client/custom/notify/qb-core.lua` (new)
- `client/custom/notify/qs-core.lua` (new)
- `client/custom/notify/qs-interface.lua` (new)
- `client/custom/progress/native.lua` (new)
- `client/custom/progress/ox_lib.lua` (new)
- `client/custom/progress/qs-core.lua` (new)
- `client/custom/progress/qs-interface.lua` (new)
- `client/custom/screenshot/none.lua` (new)
- `client/custom/screenshot/screenshot-basic.lua` (new)
- `client/custom/textui/native.lua` (new)
- `client/custom/textui/ox_lib.lua` (new)
- `client/custom/textui/qs-textui.lua` (new)
- `client/custom/vehiclekeys/none.lua` (new)
- `client/custom/vehiclekeys/qb-vehiclekeys.lua` (new)
- `client/custom/vehiclekeys/qs-vehiclekeys.lua` (new)
- `client/main.lua`
- `client/modules/hud.lua`
- `client/modules/interact.lua`
- `client/modules/misc.lua`
- `client/modules/notify.lua`
- `client/modules/state.lua`
- `client/modules/theme.lua`
- `fxmanifest.lua`
- `server/custom.lua`
- `server/custom/framework/es_extended.lua` (new)
- `server/custom/framework/qb-core.lua` (new)
- `server/custom/framework/qbx_core.lua` (new)
- `server/custom/framework/qs-core.lua` (new)
- `server/custom/inventory/es_extended.lua` (new)
- `server/custom/inventory/none.lua` (new)
- `server/custom/inventory/ox_inventory.lua` (new)
- `server/custom/inventory/qb-inventory.lua` (new)
- `server/custom/inventory/qs-core.lua` (new)
- `server/custom/inventory/qs-inventory.lua` (new)
- `server/custom/notify/native.lua` (new)
- `server/custom/society/esx_addonaccount.lua` (new)
- `server/custom/society/none.lua` (new)
- `server/custom/society/qb-banking.lua` (new)
- `server/custom/society/qs-banking.lua` (new)
- `server/custom/vehiclekeys/none.lua` (new)
- `server/custom/vehiclekeys/qb-vehiclekeys.lua` (new)
- `server/custom/vehiclekeys/qbx_vehiclekeys.lua` (new)
- `server/custom/vehiclekeys/qs-vehiclekeys.lua` (new)
- `server/main.lua`
- `server/modules/framework.lua`
- `server/modules/inventory.lua`
- `server/modules/migrate.lua` (new)
- `server/modules/misc.lua`
- `server/modules/settings.lua`
- `server/modules/society.lua`
- `shared/defaults.lua`
- `web/*`

## [0.7.0] - 2026-12-12

### Added
- Personal theme shared by every bxnde resource: the player's layout and colour are stored by bxnde-bridge on their machine, and a change in any window switches every other bxnde window too.
- Loader in the middle of a page while its font, logo or data is still loading, so the page appears at once instead of in pieces.

### Changed
- New default look: plain slate palette, Montserrat 700, glowing light blue headings, glossy buttons, 16 px corners.
- A picked colour (anything but the default blue) recolours the whole window: surfaces, borders, muted text, frame and glow. Larger, glowing colour swatches.
- Settings pages show every section below the other, toggles one per line, layouts one per line with a preview.
- Scrollbar thumb fades out at both ends and takes the accent colour.
- Info boxes use the accent colour.

### API
- Client exports `GetTheme`, `SetTheme(theme|nil)`, `ApplyTheme(serverUi)` and the local event `bxnde-bridge:themeChanged`.

### Files
- `client/modules/theme.lua` (new)
- `fxmanifest.lua`
- `locales/en.json`
- `locales/hu.json`
- `web/*`

## [0.6.3] - 2026-12-12

### Changed
- Cards, rows, toggles and add tiles keep their natural height again instead of stretching to the bottom of the window; the window background shows below them. Only charts fill the free space.

### Files
- `fxmanifest.lua`
- `web/*`

## [0.6.2] - 2026-12-12

### Fixed
- Text fields no longer show a white outline around the field and the text when focused; only the soft accent border remains. Spell check underlines are off.
- Windows have a fixed size again; the pages fill them instead. Settings pages are split into two columns of cards that reach the bottom of the window, and rows share the free height.
- Every layout (dock, full screen, icon rail, floating, cyberpunk) is built from the same parts as the classic one, without empty side columns. Switching the layout no longer freezes the opening animation.
- New `AddTile`, `SettingsColumns` and `.bx-card` building blocks.
- Status card (framework, connected modules) at the bottom of the sidebar.

### Files
- `fxmanifest.lua`
- `locales/en.json`
- `locales/hu.json`
- `web/*`

## [0.6.1] - 2026-12-12

### Changed
- Centered windows size themselves to their content: short pages no longer leave empty space at the bottom, long pages grow up to the maximum height and scroll. The height glides when switching pages.
- Scroll areas fade out only where content is hidden.
- `Shell` `sideBottom` option: pins the side widgets to the bottom of the sidebar.

## [0.6.0] - 2026-12-12

### Added
- UI kit: `SettingsPage`, `SettingsSection`, `SettingRow`, `Toggle`, `ToggleGrid` and `InfoRow` for row based settings pages, `.bx-window` / `.bx-sub` surfaces, and `installSmoothScroll()` (`ui/smooth.ts`).
- X close button in the top right corner of every window.

### Changed
- Settings panels are laid out in rows: every setting is one full-width row with its name and description on the left and the control on the right, grouped under section headings. Related on/off options sit side by side in one card, changed rows are highlighted until saved.
- Every window has one solid background with its parts (sidebar, toolbar, content) in rounded containers inside it, in every layout.
- Smooth closing animation for every window, whether it is closed with the X button or with Escape.
- Smooth mouse wheel scrolling in every scrollable area.
- New scrollbar: thin, transparent track, blue thumb fading out towards its end.
- Integrations page: one row per module, grouped by the side it runs on; the summary moved into the page header.

## [0.5.0] - 2026-12-12

### Added
- `GetCharacter(src)` and `GetCharacters(license)` server exports for every framework: name, date of birth, sex, nationality, height, phone number, job, gang and money of a character. `GetCharacters` reads every character of a license from the database.
- Screenshot module (screenshot-basic): `Bridge.ScreenshotUpload(url, field, options, cb)` and `Bridge.HasScreenshot()` on the client.

## [0.4.1] - 2026-12-12

### Fixed
- Interaction points did not react to the E key (key loop now starts first, also reads the disabled key state, no NUI focus check).
- A crashing view no longer leaves the cursor on screen: the error is shown with a close button and written to the server log.
- Opening the settings panel from the editor with empty lists coming from Lua.

## [0.4.0] - 2026-12-12

### Added
- Cyberpunk layout.
- The unsaved changes dialog lists exactly what is not saved; the panel now also asks before closing with unsaved changes.

### Changed
- Layouts only change the arrangement and shape; the colours always come from the accent. Classic is more rounded.
- The Appearance page fills the screen (large layout cards, preview).

### Fixed
- Interaction provider: the E key is handled by the bridge's own key loop, so points react reliably regardless of the text UI resource.
- False "unsaved changes" after saving.

## [0.3.0] - 2026-12-11

### Added
- The appearance is shared by every bxnde UI.
- HUD module: the HUD and the minimap are hidden while any bxnde panel is open. Export: `SetHudHidden(state)`.
- HUD test button on the Integrations page.
- Summary tiles on the Integrations page.
- Lua language server type definitions (`types/`).

### Changed
- The panel is more opaque, so it is easier to read over the game.
- Codebase fully documented in English with annotations.

### Fixed
- Pressing Tab no longer draws a focus outline around elements.

## [0.2.0] - 2026-12-11

### Changed
- New look for the settings panel (HeroUI, Tailwind, Poppins).
- Integrations shown as cards with sidebar navigation.
- The panel command is now `/bridgeconfig` (an old saved `bxndebridge` is migrated automatically).
- Smooth animations: window open/close, page changes, staggered cards.
- Scrollable lists fade out at the bottom.

### Fixed
- A dark full-screen layer was visible even when the panel was closed.

## [0.1.0] - 2026-12-11

### Added
- First release.
- Modules: framework, notify, progress bar, text UI, interaction, inventory, society account, vehicle keys, fuel, wardrobe.
- Automatic detection.
- In-game settings panel (`/bridgeconfig`): provider overrides, test buttons, language, permissions.
- Settings stored with oxmysql (`bxnde_settings`).
