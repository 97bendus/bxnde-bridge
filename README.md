<div align="center">

# bxnde-bridge

**One integration layer for every bxnde script — frameworks, inventories, UI and more, configured in game.**

![version](https://img.shields.io/badge/version-0.12.1-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Shared integration layer for every bxnde script. bxnde scripts never call a framework, notify, inventory or any other resource directly: everything goes through this resource.

## Highlights

- **Auto-detection** of the framework and of every integrated resource, with in-game overrides (`/bridgeconfig`)
- **One API** for frameworks, inventories, notify, progress bars, text UI, target, society money, vehicle keys, fuel, wardrobe, billing, revive / heal, radial menu, HUD and screenshots
- **Shared look** for every bxnde UI: 5 layouts, accent colours, custom logo and a personal theme per player
- **Key hints**: a clean on-screen prompt for placement and aiming modes instead of the GTA help text
- Drop-in provider files for anything not supported out of the box
- 15 languages, no config file, no SQL import

## Installation

1. Put the `bxnde-bridge` folder in your resources.
2. `server.cfg`:
   ```
   ensure oxmysql
   ensure your-framework
   ensure bxnde-bridge     # AFTER the framework and the integrated resources
   ensure bxnde-...        # bxnde scripts after the bridge
   ```
3. In game: `/bridgeconfig`. It shows what was detected and lets you override it.

No SQL import is needed, the `bxnde_bridge_settings` table is created automatically (the row of older versions in `bxnde_settings` is moved on the first start).

## Supported integrations (detection order)

| Module | Order |
|---|---|
| Framework | qs-core, qbx_core, qb-core, es_extended |
| Notify | **bxnde** (built-in), qs-interface, ox_lib, qs-core, qb-core, es_extended, native |
| Progress bar | **bxnde** (built-in), qs-interface, ox_lib, qs-core, native |
| Text UI | **bxnde** (built-in), qs-textui, ox_lib, native |
| Interaction | **bxnde** (built-in, 3D), qs-textui (3D), ox_target, qb-target, native |
| Inventory | qs-inventory, ox_inventory, qb-inventory, qs-core, es_extended |
| Society account | qs-banking, qb-banking, esx_addonaccount |
| Vehicle keys | qs-vehiclekeys, qbx_vehiclekeys, qb-vehiclekeys |
| Fuel | qs-fuelstations, ox_fuel, LegacyFuel, cdn-fuel |
| Wardrobe | qs-appearance, illenium-appearance |
| HUD | qs-interface, native |
| Screenshot | screenshot-basic |
| Billing | qs-billing |
| Revive / heal | qs-medical-creator, qb-ambulancejob, esx_ambulancejob, native |
| Target menu (players, vehicles) | ox_target, qb-target |
| Radial menu | qs-radialmenu, **bxnde** (built-in), ox_lib |
| Context menu | **bxnde** (built-in), ox_lib |
| Alert dialog | **bxnde** (built-in), ox_lib |
| Input dialog | **bxnde** (built-in), ox_lib |
| Skill check | **bxnde** (built-in), ox_lib |

### Built-in bxnde UI

Every UI module has a built-in provider called `bxnde`. It needs no other resource, is picked first by
the automatic detection and is drawn in the bxnde look (the appearance set on the panel, or the
player's personal theme):

- **Notifications**: success / error / warning / info with an icon tile, optional title and a time line; 6 positions; GTA colour codes are removed
- **Progress bar**: bar or circle style, label, icon, percentage and time left, `X` to cancel when allowed, animation (`anim = { dict, clip, flag }` or `{ scenario }`), prop (`prop = { model, bone, pos, rot }`), movement / vehicle / combat controls disabled while it runs
- **Text UI**: a pill with a pulsing keycap, left / right / bottom
- **Interaction points**: a ring over every point in range and a `[E] label` card over the nearest usable one
- **Context menu**: submenus, icons, images, descriptions, metadata, progress, badges, disabled / read-only rows, mouse and keyboard (arrows, Enter, Backspace, Esc)
- **Alert**: confirmation dialog with info / success / warning / danger tone
- **Input dialog**: input, number, textarea, select, checkbox, slider, colour and date rows with required fields
- **Radial menu**: a wheel with submenus, selected by mouse direction; also the global radial menu (`F1` by default, players can rebind it) when the bxnde provider is active
- **Skill check**: rounds of a moving needle over a target zone, with one or several keys
- **Sounds**: soft UI sounds for every bxnde window, click, toggle, notification, progress, menu and skill check; on/off and volume on the panel

The **Built-in UI** page of `/bridgeconfig` sets the positions, the progress style, the radial key, the
sounds and the volume, shows a live preview of every widget and has a test button for each.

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
```

Edit one, or add a file for your own resource next to them (`RegisterProvider('notify', 'my-notify', { ... })`) and put its name at the front of the list in `server/custom.lua`. Everything else is escrowed.

## Appearance

Every bxnde UI follows the appearance set on the panel's Appearance page:

- 5 layouts with a different structure: Classic, Dock, Rail, Fullscreen, Float
- 8 accent presets or any custom colour
- Logo URL

While any bxnde panel is open the HUD and the minimap are hidden.

## Permissions

By default anyone with the `command` ACE can open the panel; this can be changed on the panel. The `bxnde-bridge.admin` ACE always has access. If you locked yourself out, run this in the server console: `bxnde-bridge:resetperms`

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
Bridge.HasJob(source, 'police', 2)           -- job or list of jobs, minimum grade optional
Bridge.SetJob(source, 'police', 0)
Bridge.SetDuty(source, true)
Bridge.SetJobByIdentifier(identifier, 'police', 0)
Bridge.GetSourceByIdentifier(identifier)
Bridge.HasGroup(source, 'admin')
Bridge.GetCharacter(source)                  -- name, date of birth, sex, nationality, phone, job, gang, money
Bridge.GetCharacters(license)                -- every character of a license (from the database)
Bridge.GetOnlinePlayers()                    -- BridgePlayer[]
Bridge.GetPlayersByJob('police', true)       -- sources, true = on duty only
Bridge.GetEmployees('police')                -- every employee, offline too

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
Bridge.CanCarryItem(source, 'water', 2)
Bridge.GetItems()                            -- item list of the inventory
Bridge.OpenStash(source, 'my_stash', { label = 'Storage', slots = 50, weight = 100000 })
Bridge.OpenPlayerInventory(source, target)   -- search another player

-- Notifications
Bridge.Notify(source, 'Hello!', 'success', 5000, 'Title')
Bridge.NotifyJob('police', 'Backup needed', 'warning', 5000, 'Dispatch', true)
Bridge.NotifyAll('Restart in 5 minutes', 'info')

-- Vehicles
Bridge.GiveVehicleKeys(source, plate, model)
Bridge.RemoveVehicleKeys(source, plate, model)

-- Billing and medical
Bridge.SendBill(source, target, 'police', 'Speeding', 500)   -- false = no billing resource
Bridge.Revive(target)
Bridge.Heal(target)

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
Bridge.HasJob({ 'police', 'sheriff' }, 1)
Bridge.GetMoney('cash')                      -- last synced value

-- UI
Bridge.Notify('Hello!', 'info', 5000, 'Title')
local ok = Bridge.Progress({ label = 'Working...', duration = 3000, canCancel = true, disableMovement = true, anim = { dict = '...', clip = '...' } })
Bridge.ShowTextUI('Open', 'E')
Bridge.HideTextUI()
local id = Bridge.AddPoint({ coords = vec3(0, 0, 70), label = 'Press', onSelect = function() end })
Bridge.RemovePoint(id)
Bridge.SetHudHidden(true)                    -- hide HUD and minimap while your UI is open
Bridge.IsHudHidden()

-- Key hints: the bxnde prompt for modes (placement, aiming), instead of the GTA help text.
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
Bridge.ShowPlacementPreview({ coords = vec3(x, y, z + 1.0), ground = vec3(x, y, z), heading = 90.0,
    label = 'Duty', icon = 'clipboard-check', tone = 'ok', radius = 0.5 })   -- tone 'warn' = red
Bridge.HidePlacementPreview()

-- Personal theme (shared by every bxnde UI)
Bridge.GetTheme()                            -- { layout, accent } or nil
Bridge.SetTheme({ layout = 'dock', accent = 'violet' })
Bridge.ResetTheme()
Bridge.HasPersonalTheme()
Bridge.ApplyTheme(serverUi)                  -- server look with the personal theme on top

-- Other integrations
Bridge.OpenWardrobe()
Bridge.OpenJobOutfits()
Bridge.GiveVehicleKeys(vehicle)
Bridge.RemoveVehicleKeys(vehicle)
Bridge.SetFuel(vehicle, 100)
Bridge.HasScreenshot()
Bridge.ScreenshotUpload(url, field, options, cb)

-- Target menu on players and vehicles (ox_target / qb-target)
Bridge.HasTarget()
Bridge.AddPlayerTarget({ { name = 'my_cuff', label = 'Cuff', icon = 'fas fa-handcuffs', distance = 2.0,
    canInteract = function(entity) return true end, onSelect = function(entity) end } })
Bridge.AddVehicleTarget({ ... })
Bridge.RemovePlayerTarget({ 'my_cuff' })
Bridge.RemoveVehicleTarget({ ... })

-- Menus and dialogs (built-in bxnde UI or ox_lib, chosen in /bridgeconfig)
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
Bridge.CloseMenus()                          -- closes every built-in menu and dialog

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
AddEventHandler('bxnde-bridge:client:providersChanged', function(active, old) end)
AddEventHandler('bxnde-bridge:client:hudChanged', function(hidden) end)
AddEventHandler('bxnde-bridge:themeChanged', function(theme) end)   -- theme or nil (reset)
```

Type definitions for the Lua language server are in `types/`.

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
