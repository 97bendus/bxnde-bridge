<div align="center">

# bxnde-bridge

**One integration layer for every bxnde script — frameworks, inventories, UI and more, configured in game.**

![version](https://img.shields.io/badge/version-0.30.0-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Shared integration layer for every bxnde script. bxnde scripts never call a framework, notify, inventory or any other resource directly: everything goes through this resource.

## Highlights

- **Auto-detection** of the framework and of every integrated resource, with in-game overrides (`/bridgeconfig`)
- **One API** for frameworks, inventories, notify, progress bars, text UI, target, society money, vehicle keys, fuel, wardrobe, billing, revive / heal, radial menu, HUD and screenshots
- **Shared look** for every bxnde UI: 6 layouts, accent colours, custom logo; change it in one script and every bxnde script follows
- **bxnde-interface** support: the bxnde look for notifications, menus, dialogs and key hints
- Drop-in provider files for anything not supported out of the box
- **Item pictures** read from the inventory for every bxnde item list
- 15 languages, no config file, no SQL import

## Installation

1. **Download** `bxnde-bridge` from the [Cfx.re portal](https://portal.cfx.re/assets/granted-assets) (Granted assets) and unzip it.
2. **Put the folder** in your resources, for example `resources/[bxnde]/bxnde-bridge`. Keep the folder name `bxnde-bridge`: exports and events use it.
3. **Install** [oxmysql](https://github.com/overextended/oxmysql) if you have not yet.
4. **server.cfg**: start it after oxmysql, your framework, your inventory:
   ```cfg
   ensure oxmysql
   ensure qb-core              # your framework: qb-core / qbx_core / es_extended / qs-core
   ensure ox_inventory         # your inventory (any supported one)
   ensure bxnde-bridge         # AFTER the framework and every resource it connects to
   ensure bxnde-interface      # optional: the bxnde UI
   ensure bxnde-...            # bxnde scripts after the bridge
   ```
5. **Permissions**: the settings panel opens for players with the `command` ACE (usually admins); the `bxnde-bridge.admin` ACE always has full access:
   ```cfg
   add_ace group.admin command allow
   add_principal identifier.fivem:1234567 group.admin   # you
   ```
   Who can do what is then set in game. Locked out? Server console: `bxnde-bridge:resetperms`.
6. **Start the server.** No SQL import: the `bxnde_bridge_*` tables are created automatically. The console shows `[bxnde-bridge] started (v0.19.0)`.
7. **Set it up in game**:
   - `/bridgeconfig`: shows what was detected (framework, inventory, notify, target, fuel, keys...) and lets you override any of it.
   - The look set here (layout and accent colour) is used by every bxnde script.

**Updating**: download the new version, replace the `bxnde-bridge` folder and restart it. Settings and data stay in the database (older data is converted on the first start). The server console tells you when an update is out.

## Supported integrations (detection order)

| Module | Order |
|---|---|
| Framework | qs-core, qbx_core, qb-core, es_extended |
| Notify | **bxnde-interface**, qs-interface, okokNotify, wasabi_notify, brutal_notify, lation_ui, wasabi_uikit, ox_lib, 17mov_Hud, mythic_notify, esx_notify, ps-ui, qs-core, qb-core, es_extended, native |
| Progress bar | **bxnde-interface**, qs-interface, lation_ui, wasabi_uikit, ox_lib, progressbar, esx_progressbar, rprogress, mythic_progbar, qs-core, native |
| Text UI | **bxnde-interface**, qs-textui, jg-textui, lation_ui, wasabi_uikit, brutal_textui, cd_drawtextui, ox_lib, esx_textui, ps-ui, 17mov_Hud, native |
| Interaction | **bxnde-interface** (3D), qs-textui (3D), sleepless_interact (3D), ox_target, qb-target, qtarget, lunar_bridge, native |
| Inventory | qs-inventory, ox_inventory, tgiann-inventory, ak47_inventory, core_inventory, origen_inventory, codem-inventory, qb-inventory, qs-core, es_extended |
| Society account | qs-banking, codem-supreme-banking, wasabi_banking, okokBanking, av_banking, Renewed-Banking, qb-banking, esx_addonaccount |
| Vehicle keys | qs-vehiclekeys, wasabi_carlock, jg-vehiclekeys, brutal_keys, MrNewbVehicleKeys, okokVehicleKeys, jc_vehiclekeys, xd_locksystem, ti_vehicleKeys, vehicles_keys, F_RealCarKeysSystem, qbx_vehiclekeys, qb-vehiclekeys, cd_garage |
| Fuel | qs-fuelstations, ox_fuel, lc_fuel, codem-xfuelv2, okokGasStation, ps-fuel, lj-fuel, BigDaddy-Fuel, ti_fuel, esx-sna-fuel, LegacyFuel, cdn-fuel |
| Wardrobe | qs-appearance, illenium-appearance, 17mov_CharacterSystem, rcore_clothing, codem-appearance, tgiann-clothing, origen_clothing, p_appearance, ak47_clothing, 0r-clothingv2, sleek-clothestore, raid_clothes, bl_appearance, qb-clothing, esx_skin |
| HUD | qs-interface, jg-hud, 17mov_Hud, native |
| Screenshot | screenshot-basic, screencapture |
| Billing | qs-billing, okokBilling, wasabi_billing, codem-billing, av_banking, loaf_billing, esx_billing |
| Revive / heal | qs-medical-creator, wasabi_ambulance_v2, wasabi_ambulance, ak47_ambulancejob, ars_ambulancejob, qbx_medical, qb-ambulancejob, esx_ambulancejob, native |
| Target menu (players, vehicles) | ox_target, qb-target, sleepless_interact, qtarget |
| Radial menu | qs-radialmenu, qb-radialmenu, **bxnde-interface**, lation_ui, wasabi_uikit, ox_lib |
| Context menu | **bxnde-interface**, lation_ui, wasabi_uikit, ox_lib, qb-menu |
| Alert dialog | **bxnde-interface**, lation_ui, ox_lib |
| Input dialog | **bxnde-interface**, lation_ui, wasabi_uikit, ox_lib, qb-input |
| Skill check | **bxnde-interface**, lation_ui, wasabi_uikit, ox_lib, ps-ui |
| Weather sync | qs-zoneweather, Renewed-Weathersync, cd_easytime, av_weather, qb-weathersync, vSync |
| Dispatch | qs-police-creator, qs-dispatch, ps-dispatch, cd_dispatch3d, cd_dispatch, codem-dispatchv2, lb-tablet |
| Robberies | qs-robberies-creator |
| Anticheat | XeroShield, FiveGuard, ElectronAC, Icarus, FIREAC |
| Licenses | qs-licensecreator, esx_license, qbx_core, qb-core, own table (`bxnde_bridge_licenses`) |
| Factions (all sources together, read from their database) | bxnde-jobscreator, Jobs Creator (jaksam, `jobs_data`), Jobs Creator (Lunar Scripts), job creators with `qs_jobs_data`, qs-police-creator, qs-mechanic-creator, qs-restaurant-creator, qs-crime-creator |

### bxnde-interface

The bxnde look for every UI module comes from a separate resource, **bxnde-interface**. When it runs,
the automatic detection picks it first for notifications, progress bar, text UI, interaction points,
context menu, alert, input dialog, skill check and (when qs-radialmenu does not run) the radial menu.
Its own panel (`/interface_config`) sets the positions, the progress style and the radial key, with a
live preview and a test button for every element.

The key hints (`Bridge.ShowKeyHints`) and the placement preview (`Bridge.ShowPlacementPreview`) are
always drawn by bxnde-interface. Without it they do nothing (one warning in F8).

The UI sounds (on / off, volume) stay a bridge setting: Appearance page of `/bridgeconfig`. They are
used by every bxnde window.

The `ox_lib` providers (context, alert, input, radial, skill check, notify, progress, text UI) can be
chosen on the Integrations page when a server prefers the ox_lib look.

To use another resource instead, pick it for the module on the Integrations page of `/bridgeconfig`.

Every integration is its own open file (not escrowed):

```
client/custom/notify/ox_lib.lua        client/custom/notify/qs-interface.lua
client/custom/progress/...             client/custom/textui/...
client/custom/interact/...             client/custom/hud/...
client/custom/clothing/...             client/custom/vehiclekeys/...
client/custom/fuel/...                 client/custom/screenshot/...
client/custom/target/...               client/custom/radial/...
client/custom/medical/...
server/custom/framework/qs-core.lua    server/custom/framework/es_extended.lua ...
server/custom/inventory/...            server/custom/society/...
server/custom/vehiclekeys/...          server/custom/notify/...
server/custom/billing/...              server/custom/medical/...
server/custom/robbery/...              server/custom/anticheat/...
server/custom/licenses/...
```

Edit one, or add a file for your own resource next to them (`RegisterProvider('notify', 'my-notify', { ... })`) and put its name at the front of the list in `server/custom.lua`. Everything else is escrowed.

## Appearance

Every bxnde UI follows **one shared look**. Saving the appearance in `/bridgeconfig` or in the settings panel of any bxnde script changes it in all of them, so every window opens with the same layout and colour:

- 6 layouts with a different structure: Classic, Dock, Rail, Fullscreen, Float, Cyber
- 8 accent presets or any custom colour
- Logo URL
- Players can still pick a personal theme (boss menus and player panels); it is removed for the player who saves a new shared look

While any bxnde panel is open the HUD and the minimap are hidden.

## Permissions

By default anyone with the `command` ACE can open the panel; this can be changed on the panel. The `bxnde-bridge.admin` ACE always has access. If you locked yourself out, run this in the server console: `bxnde-bridge:resetperms`

## Security

Every request from a client to the bridge (panel, player data, vehicle keys, dispatch, UI errors) is checked by the server before it runs (settings on the **Security** page of `/bridgeconfig`):

- session token per player (`Callbacks.Emit` on the client sends it)
- rate limit per player and smallest gap per request type (spam)
- payload checks: types, size, nesting, numbers
- wrong tokens and panel requests without permission are violations; they are logged to the console, fire `bxnde-bridge:server:violation` (src, kind, detail, count) and kick the player after a number of them (default 5 in 10 minutes)

Every bxnde script ships the same layer (`server/security.lua`) with its own Security page.

## For developers

In another resource:
```lua
shared_script '@bxnde-bridge/init.lua'
```
Then call any export through `Bridge` (same as `exports['bxnde-bridge']:Name(...)`).

### Server exports

```lua
-- Player and job
Bridge.GetPlayer(source)                     -- { source, identifier, name, job, money }
Bridge.GetIdentifier(source)
Bridge.GetName(source)
Bridge.GetJob(source)                        -- { name, label, grade, gradeLabel, isBoss, onDuty }
Bridge.GetJobName(source)
Bridge.GetJobGrade(source)
Bridge.IsOnDuty(source)
Bridge.IsBoss(source)
Bridge.IsDead(source)                        -- dead or downed (death state bags, ped health)
Bridge.GetDiscordId(source)                  -- Discord id of the player, or nil
Bridge.GetDiscordName(source)                -- Discord name (cached, see "Discord names"), or nil
Bridge.GetDiscordNameByLicense(license)      -- Discord name of an offline player by license
Bridge.GetDiscordNames({ license, ... })     -- { [license] = name } in one call
Bridge.HasJob(source, 'police', 2)           -- job or list of jobs, minimum grade optional
Bridge.SetJob(source, 'police', 0)
Bridge.SetDuty(source, true)
Bridge.SetJobByIdentifier(identifier, 'police', 0)
Bridge.GetSourceByIdentifier(identifier)
Bridge.SetNameByIdentifier(identifier, 'John', 'Doe') -- online or offline character
Bridge.GetMoneyByIdentifier(identifier, 'bank')      -- online or offline, nil = no such character
Bridge.SetMoneyByIdentifier(identifier, 'bank', 5000) -- online or offline, sets the balance
Bridge.HasGroup(source, 'admin')
Bridge.GetCharacter(source)                  -- name, date of birth, sex, nationality, phone, job, gang, money
Bridge.GetCharacters(license)                -- every character of a license (from the database)
Bridge.GetOnlinePlayers()                    -- BridgePlayer[]
Bridge.GetPlayersByJob('police', true)       -- sources, true = on duty only
Bridge.GetEmployees('police')                -- every employee, offline too

-- Factions of the server: police, EMS, mechanics, restaurants, gangs... with places and vehicles
Bridge.GetFactions()                         -- BridgeFaction[] { id, label, type, job, color, places = { {kind, label, x, y, z, h} }, vehicles, air }
Bridge.GetFactions(true)                     -- skip the one minute cache
Bridge.GetMemberships({ identifier, ... })   -- table<identifier, BridgeMembership[]> { id, type ('gang'|'restaurant'), label, rank, boss, color }
-- Robberies (robbery creator, read from its database, 30 s cache)
Bridge.GetRobberies(fresh?)                  -- BridgeRobbery[] { id, name, tier ('dara'|'normal'|'stealth'), family, level, items, rewards, money, police, cooldown, minigames, steps }
Bridge.GetRobbery(id)                        -- one BridgeRobbery or nil
Bridge.StartRobbery(src, id)                 -- ok, error: starts it through the creator's Tablet Start trigger
Bridge.GetRobberyCooldowns(src)              -- { [robberyId] = seconds left } (creator cooldowns kept in the database)
-- /bridgeconfig → Factions: every source auto / always / never, every faction hidden, renamed or retyped.
-- Own source: server/custom/factions/<name>.lua with RegisterProvider('factions', name, { resources, tables, List }).

-- Jobs of the framework
Bridge.GetJobs()
Bridge.RegisterJob('mechanic', definition)
Bridge.RemoveJob('mechanic')

-- Money
Bridge.GetMoney(source, 'bank')
Bridge.HasMoney(source, 'cash', 500)
Bridge.AddMoney(source, 'cash', 500, 'reason')
Bridge.RemoveMoney(source, 'bank', 500, 'reason')
Bridge.GetSocietyMoney('police')
Bridge.AddSocietyMoney('police', 1000)
Bridge.RemoveSocietyMoney('police', 1000)

-- Inventory
Bridge.AddItem(source, 'water', 2, metadata)
Bridge.RemoveItem(source, 'water', 1)
Bridge.GetItemCount(source, 'water')
Bridge.HasItem(source, 'water', 2)
Bridge.FindItemsByMetadata(source, 'broom', { punishment = true })   -- { slot, count, metadata }[]
Bridge.RemoveItemsByMetadata(source, 'broom', { punishment = true }) -- removed count
Bridge.GetSharedLook()                       -- { layout, accent } used by every bxnde UI
Bridge.SetSharedLook({ layout = 'cyber', accent = 'rose' }, source) -- saves it for every bxnde script
Bridge.RegisterUsableItem('water', function(source, item) end)   -- server; item = { name, slot, metadata } or nil
Bridge.CanCarryItem(source, 'water', 2)
Bridge.GetItems()                            -- item list of the inventory
Bridge.EnsureItems({ { name = 'repairkit', label = 'Repair kit', weight = 2000, description = '...', image = 'items/repairkit.png' } })
                                             -- server: creates the missing items (+ images) -> { added, missing, restart, images, supported }
                                             -- ox_inventory: data/items.lua, qs-inventory: qs_inventory_creator table, qb: qb-core shared items, ESX: items table
Bridge.MissingItems({ 'repairkit', 'tyre' }) -- names the inventory does not know yet
-- Writing into the inventory folder needs this line in server.cfg (before ensure bxnde-bridge), else `blocked` is set:
--   add_filesystem_permission bxnde-bridge write ox_inventory      (or qs-inventory / qb-inventory)
Bridge.PendingItems()                        -- { [item] = inventory } created, loaded after that inventory restarts
Bridge.OpenStash(source, 'my_stash', { label = 'Storage', slots = 50, weight = 100000 })
Bridge.OpenPlayerInventory(source, target)   -- search another player

-- Notifications
Bridge.Notify(source, 'Hello!', 'success', 5000, 'Title')
Bridge.NotifyJob('police', 'Backup needed', 'warning', 5000, 'Dispatch', true)
Bridge.NotifyAll('Restart in 5 minutes', 'info')

-- Glovebox and item metadata (qs-inventory, ox_inventory, qb-inventory)
Bridge.GetGloveboxItems(plate)               -- { { name, count, metadata } } or nil (not supported)
Bridge.SetItemMetadata(source, slot, metadata)

-- Vehicles
Bridge.GiveVehicleKeys(source, plate, model)
Bridge.RemoveVehicleKeys(source, plate, model)
Bridge.AddOwnedVehicle(source, 'sultan', { garage = 'central' })   -- plate or nil; ESX / qs-core: owned_vehicles, QBCore / Qbox: player_vehicles
Bridge.IsPlateTaken('AB12CDE')
Bridge.GetVehicleOwner('AB12CDE')                -- identifier (citizenid on QBCore / Qbox) or nil
Bridge.GetVehicleProps('AB12CDE')                -- saved properties table or nil
Bridge.SaveVehicleProps('AB12CDE', props, true)  -- merge = keep the keys that are not given; true when written

-- Anticheat (see "Anticheat")
Bridge.AnticheatBypass(source, { 'noclip', 'vehicle' }, 8000, 'garage')   -- kinds, milliseconds, reason
Bridge.AnticheatClear(source)
Bridge.IsAnticheatBypassed(source, 'noclip')

-- Licenses (qs-licensecreator, esx_license, QBCore / Qbox metadata, own table)
Bridge.GiveLicense(source, 'driver_license')  -- ok, pending
Bridge.HasLicense(source, 'driver_license')
Bridge.RemoveLicense(source, 'driver_license')
Bridge.GetLicenses(source)
Bridge.GetLicenseTypes()                     -- { { name, label } }

-- Billing and medical
Bridge.SendBill(source, target, 'police', 'Speeding', 500)   -- false = no billing resource
Bridge.Revive(target)
Bridge.Heal(target)

-- Dispatch (false = no dispatch resource)
Bridge.SendDispatch({ title = 'Store robbery', message = 'Silent alarm', code = '10-90',
    coords = vector3(25.7, -1347.3, 29.5), jobs = { 'police' }, priority = true,
    blip = { sprite = 161, color = 1, scale = 1.2 } })

-- Other
Bridge.HasPermission(source, rule)           -- rule of a bxnde settings panel
Bridge.GetProvider('inventory')              -- 'qs-inventory'
Bridge.GetProviders()
Bridge.IsProviderActive('framework', 'qs-core')
Bridge.GetFramework()
Bridge.GetLocale()
Bridge.GetVersion()
Bridge.GetSettings()
```

### Client exports

```lua
-- Local player
Bridge.GetPlayerData()
Bridge.IsLoaded()
Bridge.GetIdentifier()
Bridge.GetName()
Bridge.GetJob()
Bridge.GetJobName()
Bridge.GetJobGrade()
Bridge.IsOnDuty()
Bridge.IsBoss()
Bridge.IsDead()                              -- dead or downed: do not open menus then
Bridge.HasJob({ 'police', 'sheriff' }, 1)
Bridge.GetMoney('cash')                      -- last synced value

-- UI
Bridge.Notify('Hello!', 'info', 5000, 'Title')
local ok = Bridge.Progress({ label = 'Working...', duration = 3000, canCancel = true, disableMovement = true, anim = { dict = '...', clip = '...' } })
Bridge.ShowTextUI('Open', 'E')
Bridge.HideTextUI()
local id = Bridge.AddPoint({ coords = vec3(0, 0, 70), label = 'Press', onSelect = function() end })
Bridge.RemovePoint(id)
-- optional point fields: sub (second line), color ('#rrggbb'), style ('text' default | 'dot')
local text = Bridge.AddText({ coords = vec3(0, 0, 70), label = 'Workshop', sub = 'Open 0-24', icon = 'wrench' }) -- 3D text, no key
Bridge.RemoveText(text)
Bridge.SetHudHidden(true)                    -- hide HUD and minimap while your UI is open
Bridge.IsHudHidden()

-- Key hints: the bxnde prompt for modes (placement, aiming), instead of the GTA help text.
-- Drawn by bxnde-interface.
-- Safe to call every frame (only changes reach the screen); hidden when your resource stops.
-- Icon tokens: WHEEL, LMB, RMB, LEFT, RIGHT, UP, DOWN, ENTER, BACKSPACE, SHIFT, SPACE, ESC, CTRL, ALT, TAB, PGUP, PGDN.
Bridge.ShowKeyHints({
    title = 'Placing', status = '8.0 x 4.0 m', tone = 'ok',          -- tone: 'ok' | 'warn' | 'info'
    keys = {
        { keys = { 'E' }, label = 'Place' },
        { keys = { 'SHIFT', 'WHEEL' }, label = 'Width' },             -- pressed together: Shift + wheel
        { keys = { 'LEFT', 'RIGHT' }, label = 'Rotate', ['or'] = true }, -- alternatives: ← / →
        { keys = { 'BACKSPACE' }, label = 'Cancel' },
    },
})
Bridge.HideKeyHints()

-- Placement preview: a bxnde card in the world with a ring on the ground and a facing arrow,
-- instead of GTA markers. Call every frame while placing; hidden when your resource stops.
-- Drawn by bxnde-interface.
Bridge.ShowPlacementPreview({ coords = vec3(x, y, z + 1.0), ground = vec3(x, y, z), heading = 90.0,
    label = 'Duty', icon = 'clipboard-check', tone = 'ok', radius = 0.5 })   -- tone 'warn' = red
Bridge.HidePlacementPreview()

-- Interaction guard: interaction points and player / vehicle targets do nothing while any script shows
-- key hints or a placement preview, for 0.7 s after it, while a window has the NUI focus and while the
-- local player is dead or downed.
Bridge.IsInteractionBlocked()                -- check it in your own key handling
Bridge.PauseInteractions(1500)               -- keep every interaction quiet for 1.5 s

-- Personal theme (shared by every bxnde UI)
Bridge.GetTheme()                            -- { layout, accent } or nil
Bridge.SetTheme({ layout = 'dock', accent = 'violet' })
Bridge.ResetTheme()
Bridge.HasPersonalTheme()
Bridge.ApplyTheme(serverUi)                  -- server look with the personal theme on top

-- Other integrations
Bridge.OpenWardrobe()
Bridge.OpenJobOutfits()
Bridge.ReloadSkin()                          -- loads the saved character look again (false: not supported by the wardrobe)
Bridge.GiveVehicleKeys(vehicle)
Bridge.GetVehicleProperties(vehicle)          -- mods, colours, extras (framework format, native fallback)
Bridge.SetVehicleProperties(vehicle, props)
Bridge.RemoveVehicleKeys(vehicle)
Bridge.SetFuel(vehicle, 100)
Bridge.HasScreenshot()
Bridge.ScreenshotUpload(url, field, options, cb)

-- Time and weather sync: false pauses it (interiors, shells, character creation), true resumes it
Bridge.SetWeatherSync(false)

-- Dispatch alert from the local player (position: the player's, when coords is missing)
Bridge.HasDispatch()
Bridge.SendDispatch({ title = 'Shots fired', code = '10-71', jobs = { 'police' }, priority = true })

-- Target menu on players and vehicles (ox_target / qb-target)
Bridge.HasTarget()
Bridge.AddPlayerTarget({ { name = 'my_cuff', label = 'Cuff', icon = 'fas fa-handcuffs', distance = 2.0,
    canInteract = function(entity) return true end, onSelect = function(entity) end } })
Bridge.AddVehicleTarget({ ... })
Bridge.RemovePlayerTarget({ 'my_cuff' })
Bridge.RemoveVehicleTarget({ ... })

-- Menus and dialogs (bxnde-interface or ox_lib, chosen in /bridgeconfig)
Bridge.ShowContext({
    title = 'Garage', subtitle = 'LSPD', icon = 'car',
    options = {
        { title = 'Take out', description = 'Sultan RS', icon = 'key', onSelect = function(args) end, args = { id = 1 } },
        { title = 'More', icon = 'ellipsis', menu = { title = 'More', options = { { title = 'Sell', event = 'my:sell' } } } },
        { title = 'Fuel', progress = 64, readOnly = true, metadata = { { label = 'Plate', value = 'BXN 123' } } },
    },
})
Bridge.HideContext()
Bridge.IsContextOpen()
local answer = Bridge.Alert({ header = 'Sell vehicle?', content = 'This cannot be undone.', type = 'danger' }) -- 'confirm' | 'cancel'
local values = Bridge.Input('Invoice', {
    { type = 'number', label = 'Amount', min = 1, max = 100000, required = true },
    { type = 'select', label = 'Account', options = { { value = 'cash', label = 'Cash' }, { value = 'bank', label = 'Bank' } } },
})                                           -- values[] or nil when cancelled
Bridge.ShowRadial({ title = 'Vehicle', items = {
    { label = 'Engine', icon = 'power', onSelect = function() end },
    { label = 'Doors', icon = 'door-open', items = { { label = 'Front left', onSelect = function() end } } },
} })
Bridge.HideRadial()
local ok = Bridge.SkillCheck({ 'easy', 'medium', 'hard' }, { 'e' }) -- one round per entry
Bridge.CancelSkillCheck()
Bridge.CloseMenus()                          -- closes every menu and dialog of bxnde-interface

-- Icons: lucide names ('car-front'), FontAwesome classes ('fas fa-car') or image URLs.
-- onSelect is called by the bridge: start a thread (CreateThread) in it for anything that waits.

-- Radial menu entry that fires a client event
Bridge.AddRadialItem({ id = 'my_menu', label = 'My menu', icon = 'briefcase', event = 'my:client:open' })
Bridge.RemoveRadialItem('my_menu')
Bridge.GetProvider('notify')
Bridge.GetProviders()
Bridge.IsProviderActive('notify', 'ox_lib')
Bridge.GetLocale()
Bridge.GetVersion()
```

### Events

Server (`AddEventHandler`):

```lua
AddEventHandler('bxnde-bridge:server:playerLoaded', function(src) end)
AddEventHandler('bxnde-bridge:server:playerUnloaded', function(src) end)
AddEventHandler('bxnde-bridge:server:lookChanged', function(look) end)   -- shared look saved (layout, accent)
AddEventHandler('bxnde-bridge:server:jobUpdated', function(src, job) end)
AddEventHandler('bxnde-bridge:server:dutyChanged', function(src, onDuty, job) end)
AddEventHandler('bxnde-bridge:server:providersChanged', function(active) end)
AddEventHandler('bxnde-bridge:server:settingsSaved', function(settings) end)
```

Client (`AddEventHandler`):

```lua
AddEventHandler('bxnde-bridge:client:playerLoaded', function(player) end)
AddEventHandler('bxnde-bridge:client:playerUnloaded', function() end)
AddEventHandler('bxnde-bridge:client:jobUpdated', function(job) end)
AddEventHandler('bxnde-bridge:client:dutyChanged', function(onDuty, job) end)
AddEventHandler('bxnde-bridge:client:deathChanged', function(dead) end)   -- died / revived: close your windows
AddEventHandler('bxnde-bridge:client:providersChanged', function(active, old) end)
AddEventHandler('bxnde-bridge:client:hudChanged', function(hidden) end)
AddEventHandler('bxnde-bridge:themeChanged', function(theme) end)   -- theme or nil (reset)
```

Type definitions for the Lua language server are in `types/`.


## Robberies (qs-robberies-creator)

The `robbery` module reads the robberies of the creator and starts them, so robbery scripts (tablet,
task panel, guides) work with any creator that has a provider. Each robbery comes back analysed: the
tools and cards it checks, what it takes, what it gives, police, cooldown (minutes) and the task list.

The creator needs a few open files from `extras/qs-robberies-creator/` (copy them into the creator):

| File | What it does |
|---|---|
| `server/custom/nodes/bxnde_bridge.lua` | **Tablet Start** trigger (`Bridge.StartRobbery`) and a **Bridge notification** action |
| `client/custom/targets/bxnde.lua` | Interaction points through the bridge (no markers, no drawn text). Set `Config.Target = 'bxnde'` |
| `client/custom/progressbar/bxnde.lua` | Progress bars through the bridge. Set `Config.Progressbar = 'bxnde'` |
| `client/custom/skillcheck/bxnde.lua` | Skill checks through the bridge. Set `Config.Skillcheck = 'bxnde'` |
| `client/custom/notify/bxnde.lua` | Notifications of older node files through the bridge |

Event: `bxnde-bridge:server:robberyStarted(src, id)` (server, local) after a start request was sent.

## Anticheat

Some things a script does look like cheating: putting a player in a car, deleting a car next to him, a
teleport. `Bridge.AnticheatBypass` tells the anticheat to let it pass for a few seconds:

```lua
Bridge.AnticheatBypass(source, { 'noclip', 'vehicle' }, 8000, 'garage')
Wait(250)                   -- the client side of the anticheat needs a moment
DeleteEntity(vehicle)
```

- Kinds: `noclip`, `vehicle`, `teleport`, `invisible`, `freecam`. Another text goes to the anticheat as it is.
- It ends by itself (10 seconds when no time is given, at most 10 minutes).
- Server only. A client can never ask for it.
- XeroShield is found by itself (its folder has a random name). To name the folder: `set bxnde_anticheat_xeroshield "folder"`.
- FiveGuard: `set bxnde_anticheat_fiveguard "folder"`. ElectronAC in a renamed folder: `set bxnde_anticheat_electron "folder"`.
- Another anticheat: `Custom.AnticheatBypass` in `server/custom.lua`, or the local event
  `bxnde-bridge:server:anticheatBypass(src, kind, enabled, ms, reason)`.

## Licenses

Driving, flying, weapon and other licences of a character, wherever the server keeps them:

```lua
local ok, pending = Bridge.GiveLicense(source, 'driver_license')  -- pending: the licence follows later (photo first)
Bridge.HasLicense(source, 'driver_license')   -- true / false
Bridge.RemoveLicense(source, 'driver_license')
Bridge.GetLicenses(source)                     -- { 'driver_license', 'weapon_license' }
Bridge.GetLicenseTypes()                       -- { { name, label } } for pickers of settings panels
```

- The name is the licence type of the resource: template id of qs-licensecreator, `type` of esx_license,
  metadata key of QBCore / Qbox (`driver`, `weapon`...).
- Without a licence resource the bridge keeps them in its own table `bxnde_bridge_licenses`.
- The licence list of the framework (ESX `user_licenses`, QBCore / Qbox metadata `licences`) is what police
  tablets read. It has its own functions, next to the licence resource:
  `GiveFrameworkLicense(src, name)`, `HasFrameworkLicense(src, name)`, `RemoveFrameworkLicense(src, name)`, `GetFrameworkLicenseTypes()`.
- Events (server, local): `bxnde-bridge:server:licenseGiven(src, name, pending)`, `bxnde-bridge:server:licenseRemoved(src, name)`.

## Discord names

FiveM only knows the Discord id of a player. The name comes from, in this order:

1. a database table of your server: **/bridgeconfig → General → Discord names** (table, id column,
   name columns), e.g. the users table of your website. The database user of the server needs
   `SELECT` on it.
2. the Discord API, when a bot token is set in `server.cfg`: `set bxnde_discord_token "..."`
   (never `setr`, the token must stay on the server)
3. the `DiscordName` custom hook in `server/custom.lua`

Names are kept in `bxnde_bridge_discord` for 24 hours, so offline players have a name too.

## Update check

A few seconds after start the resource asks the bxnde store for its newest version and prints the answer in the server console (up to date, or the versions and changes you are missing with the download link). Only the resource name and the running version are sent. Turn it off for every bxnde resource with `set bxnde_versioncheck 0`.

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
