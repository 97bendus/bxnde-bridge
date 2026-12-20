# Changelog

## [0.27.2] - 2026-12-20

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

## [0.27.1] - 2026-12-20

### Fixed
- `AddOwnedVehicle`: the car was not saved when a garage was given and the table has a generated column (qs-advancedgarages `parking`).

## [0.27.0] - 2026-12-20

### Added
- New server export `AddOwnedVehicle(src, model, opts)`. It gives a car to a player and returns the plate. It writes into `owned_vehicles` (ESX, qs-core) or `player_vehicles` (QBCore, Qbox). A garage name can be given.
- New server export `IsPlateTaken(plate)`.
- New client export `ReloadSkin()`. It loads the saved look of the character again (qs-appearance, illenium-appearance).
- New event: `bxnde-bridge:server:vehicleAdded`.

## [0.26.0-beta] - 2026-12-19

### Added
- New module: licenses. Scripts can give, check and take away licences (driving, flying, weapon...).
- Works with qs-licensecreator, esx_license, QBCore and Qbox. Without them the bridge keeps the licences in its own table.
- New server exports: `GiveLicense(src, name)`, `HasLicense(src, name)`, `RemoveLicense(src, name)`, `GetLicenses(src)`, `GetLicenseTypes()`.
- New server exports for the licence list of the framework (read by police tablets): `GiveFrameworkLicense`, `HasFrameworkLicense`, `RemoveFrameworkLicense`, `GetFrameworkLicenseTypes`.
- New events: `bxnde-bridge:server:licenseGiven`, `bxnde-bridge:server:licenseRemoved`.

## [0.25.0-beta] - 2026-12-19

### Added
- New module: anticheat. A script can ask for a short exception before it does something an anticheat may punish (put a player in a car, delete a car, teleport). This stops false bans.
- Works with XeroShield, FiveGuard, ElectronAC, Icarus and FIREAC. Any other anticheat can be added in `server/custom.lua`.
- New server exports: `AnticheatBypass(src, kinds, ms, reason)`, `AnticheatClear(src, kinds)`, `IsAnticheatBypassed(src, kind)`. Every exception ends by itself.
- `RegisterUsableItem`: the function now also gets the used item (`name`, `slot`, `metadata`).
- New server exports: `GetGloveboxItems(plate)` and `SetItemMetadata(src, slot, metadata)` for qs-inventory, ox_inventory and qb-inventory.

## [0.24.0-beta] - 2026-12-19

### Added
- New server export: `GetMemberships(identifiers)`. It tells which gang or restaurant the characters belong to, with their rank. Many characters are read in one call.

### Changed
- Robbery creator skill check: slower, more time for every difficulty.

## [0.23.2-beta] - 2026-12-18

> **Beta:** client performance update, not tested in game yet. Report anything that behaves differently.

### Changed
- Client performance: the interaction key is a key mapping (`+bxnde_interact`, default E, players can rebind it) instead of a key check every frame. The distance check runs every 200 ms near a point and up to every 1.5 s far away; every frame only for the native provider while a marker is drawn.
- Client performance: the death watch gets the death keys of the player state bag by change handlers and checks the natives once a second (was every 500 ms). The wasabi ambulance check only runs while that resource is started.

## [0.23.1] - 2026-12-18

### Fixed
- qs-core: usable items could not be registered (`RegisterUsableItem` was missing), so items like the robbery tablet did nothing when used.

## [0.23.0] - 2026-12-18

### Added
- Robberies: new `robbery` module with the `qs-robberies-creator` provider. It reads every robbery and builds a guide from it: tools needed, loot, money, police, cooldown, minigames, steps and tier (Rush / Standard / No shooting from the name).
- Exports: `GetRobberies(fresh)`, `GetRobbery(id)`, `StartRobbery(source, id)`, `GetRobberyCooldowns(source)`. Local event `bxnde-bridge:server:robberyStarted`.
- Robbery creator extras (`extras/qs-robberies-creator`): Tablet start trigger, notify node through the bridge, and target, progress bar, skill check and notify files that use the bridge (no markers, no 3D texts).

## [0.22.0] - 2026-12-18

### Added
- Discord names: `Bridge.GetDiscordId(source)`, `Bridge.GetDiscordName(source)`, `Bridge.GetDiscordNameByLicense(license)` and `Bridge.GetDiscordNames(licenses)`. The name comes from a database table of the server (e.g. the users of a website), then from the Discord API when a bot token is set (`set bxnde_discord_token`), then from the `DiscordName` custom hook. Names are kept for 24 hours in `bxnde_bridge_discord`, so offline players have one too.
- New settings: /bridgeconfig → General → Discord names (table, id column, name columns).

## [0.21.1] - 2026-12-18

### Fixed
- `Bridge.IsDead` missed the death state of qs-medical-creator, which stores the down state as a name (`'dead'`, `'lastStand'`) instead of true: dead players could still open menus. Every non-false value of the death state now counts.

## [0.21.0] - 2026-12-18

### Added
- Death check: `Bridge.IsDead()` (client) and `Bridge.IsDead(source)` (server) tell if a player is dead or downed. They read the death state of the common medical scripts (qs-medical-creator, wasabi, ESX, QB and more), the framework data and the ped. A medical script that keeps it elsewhere can be added with the `IsDead` custom hook.
- New client event `bxnde-bridge:client:deathChanged` (dead): fires when the local player dies or is revived, so scripts can close their windows.

### Changed
- Interaction points and player / vehicle targets do nothing while the player is dead or downed.

## [0.20.0] - 2026-12-18

### Added
- Server side security with its own settings page (Security): session token on every request, rate limit and spam protection, payload checks; panel requests without permission are violations. Violations are logged, fire `bxnde-bridge:server:violation` and kick after a number of them.
- Shared UI blocks of every bxnde script (`ui/access.tsx`): permission editor with one rule per action (ACE, groups, jobs) and the Security page.

## [0.19.0] - 2026-12-18

### Added
- `Bridge.GetItems()` returns the picture of every item (`image`, a `nui://` URL read from the inventory: qs-inventory, ox_inventory, qb-inventory, codem, core, origen, tgiann, ak47...). New `Bridge.GetItemImage(name)`.
- UI kit: item pickers show the item pictures; long item names stay on one line and end with "...".
- Shared look: one layout and accent colour for every bxnde script. Saving the look in any bxnde settings panel (or in `/bridgeconfig`) changes it in all of them. New exports `GetSharedLook` and `SetSharedLook`, new server event `bxnde-bridge:server:lookChanged`.
- `Bridge.FindItemsByMetadata(source, item, match)` and `Bridge.RemoveItemsByMetadata(source, item, match)` (server): find and remove only the items whose metadata matches. qs-inventory, ox_inventory and qb-inventory; other inventories fall back to the item count.
- `Bridge.ApplyTheme(ui, sharedOnly)`: settings windows can ask for the shared look without the personal theme.

### Fixed
- After saving the look, the player who saved it loses their personal theme, so every window shows what was saved.

## [0.18.1] - 2026-12-16

### Added
- Update check: a few seconds after start the server console shows if a newer version is out, with the changes you are missing and the download link. Only the resource name and the running version are sent. `set bxnde_versioncheck 0` turns it off.

## [0.18.0] - 2026-12-16

### Added
- `Bridge.SetNameByIdentifier`, `Bridge.GetMoneyByIdentifier` and `Bridge.SetMoneyByIdentifier` (server): change the name and money of a character, online or offline. qs-core, ESX, QBCore and Qbox.

### Changed
- Hungarian texts: progress bar, skill check and text UI names are now in Hungarian.

## [0.17.1] - 2026-12-16

### Fixed
- qs-core: group checks now use the qs-adminmenu role (the group ESX scripts see), the metadata group and ACEs, case insensitive.
- qs-core: after a job is registered or removed, the es_extended compatibility resource gets the new job list.
- ESX: group check is case insensitive.

## [0.17.0] - 2026-12-15

### Added
- `Bridge.RegisterUsableItem(item, cb)` (server): using the item calls `cb(source)`. Works with ESX, QBCore and Qbox (and the inventories that follow them, like qs-inventory and ox_inventory).

## [0.16.2] - 2026-12-15

### Fixed
- ESX: character and player data no longer fail while the inventory that holds the money accounts is stopped or restarting. Money shows 0 for that short time instead of an error on every call.

## [0.16.1] - 2026-12-14

### Fixed
- Opening another page in a panel now always starts at the top of the page, so you do not have to scroll back up.
- Long side menus fade out at the bottom when more items are below. The fade goes away when everything fits.

## [0.16.0] - 2026-12-14

### Added
- New faction sources, read from their database: bxnde-jobscreator, Jobs Creator by jaksam (`jobs_data`), Jobs Creator by Lunar Scripts, and job creators that use the `qs_jobs_data` table.
- New Factions page in `/bridgeconfig`: turn every source to automatic (read while its script runs), always or never, see how many factions each one gave, and hide, rename or retype any faction.

### Changed
- Factions come only from the database of the scripts. The built-in GTA locations and default vehicles are gone.

### Fixed
- The tutorial no longer opens when it is turned off.

## [0.15.0] - 2026-12-14

### Added
- New faction data for other scripts: `Bridge.GetFactions()` lists police, sheriff, EMS, mechanic, restaurant and crime factions with their places (stations, garages, shops), vehicles and helicopters.
- Faction readers for qs-police-creator, qs-mechanic-creator, qs-restaurant-creator and qs-crime-creator, plus a framework fallback that uses known GTA places. Open files in `server/custom/factions/`.
- Step-by-step tutorial in `/bridgeconfig`. Task steps only move on when you really did them. Restart it any time with the cap button in the toolbar.
- New setting (Appearance → Tutorials): when the tutorials of every bxnde window start: every open, only until finished once, or never.

### Changed
- Sounds and volume are kept correctly when you save the panel.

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

## [0.13.1] - 2026-12-12

### Fixed
- Pressing E to confirm a placement (for example moving a boss menu in the job creator) also opened the point next to you, and the two windows got stuck. Now no interaction point reacts while a script is in a placement or aiming mode, for a short moment after it, or while a window is open. This works with every interaction provider (qs-textui, native, ox_target, qb-target, bxnde-interface) and also for player and vehicle targets.

### Added
- `IsInteractionBlocked()` and `PauseInteractions(ms)`: scripts with their own key handling can use the same guard.

## [0.13.0] - 2026-12-12

### Changed
- The bxnde UI (notifications, progress bar, text UI, interaction points, menus, dialogs, key hints, placement preview) moved to a new resource: **bxnde-interface**. Start it right after the bridge. The bridge uses it as the `bxnde-interface` provider and finds it automatically.
- `ShowKeyHints`, `HideKeyHints`, `ShowPlacementPreview`, `HidePlacementPreview` and `CloseMenus` now call bxnde-interface. Scripts do not need any change.
- The "Built-in UI" page is gone from `/bridgeconfig`. Its settings are now in `/interfaceconfig`. The UI sound settings moved to the Appearance page.
- Saved `bxnde` provider choices are changed to `bxnde-interface` automatically.

### Fixed
- The loading spinner is now always in the middle of the content area, on every page and every layout.

## [0.12.1] - 2026-12-12

### Added
- bxnde colour picker in place of the browser's native one: saturation / brightness area, hue slider, old / new preview, HEX and RGB inputs, palette and last used colours; Escape closes only the picker. Used by the custom accent colour and the colour rows of the built-in input dialog.

### Fixed
- Confirming a placement or aiming mode with E also opened the interaction point next to the player. Interaction points are hidden and do not react while any resource shows key hints or a placement preview, and for 0.7 s after it ends.

## [0.12.0] - 2026-12-12

### Added
- `ShowPlacementPreview` / `HidePlacementPreview`: a bxnde card floating at the place being chosen, with a perspective ring on the ground, a facing arrow and a beam to the card; red when the place is not allowed. Replaces GTA markers in placement modes.

## [0.11.2] - 2026-12-12

### Fixed
- Opening a submenu of the context menu could close the whole menu and leave the cursor on screen: the menu card now stays open and only swaps its content.

### Added
- Script errors of the bridge NUI are written to the server log (at most 20 per player), so a broken widget can be found without the F8 console.

## [0.11.1] - 2026-12-12

### Changed
- The player can walk and jump (WASD, Space) while a context menu, alert or radial menu is open; camera, attack, weapon wheel, pause menu and the menu keys stay blocked. Input dialogs still hold the keyboard for typing.

### Fixed
- A menu or dialog whose window is already closed gives the focus back by itself instead of leaving the player stuck with the cursor in the middle of the screen.
- The built-in context menu, alert, input dialog, radial menu and skill check did not open in game ("attempt to call a nil value (field 'ShowContext')"): loading the client modules reset the shared widget table.
- Notifications printed an "Invalid keyframe value for property filter" warning when their entry animation overshot.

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

## [0.10.0] - 2026-12-12

### Added
- Key hints: a bxnde styled prompt at the bottom of the screen for modes like placement or aiming, with keycaps, icons for the mouse wheel, arrows and other keys, a title and a coloured status line. It follows the server look and the personal theme, and replaces the GTA help text in every bxnde script.
- New client exports: ShowKeyHints, HideKeyHints.

### Fixed
- Windows of every bxnde UI no longer catch clicks or the Escape key while they close.
- NUI requests never leave a window waiting: a failed or slow request ends with an empty answer after a timeout.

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

## [0.8.1] - 2026-12-12

### Changed
- Click animation is darker, slower and smoother: the circle spreads gently and then fades out.
- Every page first shows the loader and plays its entrance animation only after the page and its data are fully loaded (minimum loader time so it never flickers).
- Glossy buttons look the same at every size; disabled buttons are plain grey instead of a faded glow; danger buttons use a calmer red.
- Integrations page: the raw module key under each name is replaced by a short description.

## [0.8.0] - 2026-12-12

### Added
- Many new exports. Server: GetJobName, GetJobGrade, IsOnDuty, IsBoss, HasJob, HasMoney, HasItem, GetOnlinePlayers, NotifyJob, NotifyAll, IsProviderActive, GetFramework, GetLocale, GetVersion, GetSettings. Client: GetIdentifier, GetName, GetJobName, GetJobGrade, IsOnDuty, IsBoss, HasJob, GetMoney, GetProviders, IsProviderActive, GetLocale, GetVersion, ResetTheme, HasPersonalTheme.
- New events: `bxnde-bridge:server:dutyChanged`, `bxnde-bridge:server:settingsSaved`, `bxnde-bridge:client:dutyChanged`, `bxnde-bridge:client:hudChanged`.
- Click animation on every panel: a soft circle spreads from the click point on buttons, tabs, menu items and list rows.
- Full API reference (exports and events) in README.md.

### Changed
- The resource is escrowed. Every integration is its own open file: `client/custom/<module>/<resource>.lua` and `server/custom/<module>/<resource>.lua` (for example `client/custom/notify/ox_lib.lua`). `init.lua`, `types/` and the locales stay open as well.
- Settings table renamed to `bxnde_bridge_settings`; the row of the old shared `bxnde_settings` table is moved on start (the old table is dropped once empty).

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

## [0.6.3] - 2026-12-12

### Changed
- Cards, rows, toggles and add tiles keep their natural height again instead of stretching to the bottom of the window; the window background shows below them. Only charts fill the free space.

## [0.6.2] - 2026-12-12

### Fixed
- Text fields no longer show a white outline around the field and the text when focused; only the soft accent border remains. Spell check underlines are off.
- Windows have a fixed size again; the pages fill them instead. Settings pages are split into two columns of cards that reach the bottom of the window, and rows share the free height.
- Every layout (dock, full screen, icon rail, floating, cyberpunk) is built from the same parts as the classic one, without empty side columns. Switching the layout no longer freezes the opening animation.
- New `AddTile`, `SettingsColumns` and `.bx-card` building blocks.
- Status card (framework, connected modules) at the bottom of the sidebar.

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
