# 1. Getting Started

## 1.1 Basic Requirements
### 1. Night automatically creates its own folders:
* `Night/` (main folder)
* `Night/Library` for the library scripts
* `Night/Config` for saving/loading configuration
* `Night/Games/` for game-specific scripts

### 2. Night also creates a global table named `getgenv().Night`. This table stores:
* `Night.Background`, the main UI background/window.
* `Night.Dashboard`, the default _Page_ that’s automatically created.
* `Night.Tabs`, the system for creating “pop-out” windows or “tabs.”
* `Night.Assets`, a table containing all of Night’s main functions (e.g. `Assets.Pages`, `Assets.Main`, etc.).
* `Night.Config`, containing sub-tables for `UI `and `Game `(to store and load user settings per game).
* `Night.Connections`, storing all your event connections to help manage/cleanup.

### 3. Night loads two important files by default:
* `init.lua` (found in `Night/Library`), which sets up the entire UI and exposes the `Night.Assets` APIs.
* `loader.lua` (found in `Night`), which loads your “universal” modules and any place-specific modules.

### 4. By default, Night also loads:
* `Night/Games/Universal.lua` (global or universal modules).
* `Night/Games/<PlaceID>.lua` (game-specific modules).

## 1.2 Setting up `NightInit`(Optional)
If you want **Night **to do special initialization (e.g., saving as root place instead of `game.PlaceId`, loading local dev scripts), you can define:
```lua
getgenv().NightInit = {
    GameSave = "root", -- or a custom place ID string
    CheckOtherConfig = true, -- check fallback if no config found for this place
    Dev = true -- if true, uses local developer files from "Night/Library" if present
}
```
* After you define `NightInit`, simply load the main Night loader (e.g. from GitHub or your local).
* The script automatically checks and sets these options.


# 2. Creating Pages
Pages are full-page sections inside the main UI. By default, Night includes a few pages such as `Night.Dashboard` (the “Dashboard” page) and (optionally) a “Settings” page.
You can create your own page using:
```lua
local NewPage = Night.Assets.Pages.NewPage({
    Name = "My Custom Page",    -- Required, displayed as page header
    Icon = "rbxassetid://12345",-- Required, icon for the page on the menu
    Default = false             -- Optional, true if you want this page to be the default
})
```
* `Name`: string, shown at the top.
* `Icon`: string (asset ID), used when picking pages in the “page selector.”
* `Default`: boolean, if `true`, this page is shown by default instead of the Dashboard.

Once created, your new page is accessible in the global table: `Night.Pages["My Custom Page"]`.

# 3. Creating Dashboard Tabs
Tabs are special pop-out windows that appear when you click them in the “Dashboard” page. This is different from “Pages” because “Tabs” show up in that central Dashboard list.

1. Obtain the Dashboard: Usually Night.Dashboard is your main page.
2. Create a New Tab:
```lua
local MyTab = Night.Assets.Dashboard.NewTab({
    Name = "My Tab",
    Icon = "rbxassetid://12345",
    TabInfo = "Example description",
    Dashboard = Night.Dashboard  -- Always set it to the page you want (commonly Night.Dashboard)
})
```
* `Name`: string, displayed on the “Dashboard” page.
* `Icon`: string (asset ID), icon next to the tab name in the “Dashboard.”
* `TabInfo`: string (optional), short description under the name in the “Dashboard.”
* `Dashboard`: The page to which this tab belongs. Typically `Night.Dashboard`.
When the user clicks your tab in `Night.Dashboard`, a separate pop-out window for that tab will open.

# 4. Creating Modules in a Tab
Within each **Tab**, you can create multiple “Modules.” A **Module **is basically a toggleable function (like “Speed,” “ESP,” “Aimbot,” etc.) that can also hold multiple settings.

```lua
-- Suppose we have a tab named MyTab:
local MyModule = MyTab.Functions.NewModule({
    Name = "My Module",
    Description = "A short helpful description",
    Icon = "rbxassetid://12345",
    Flag = "MyModuleFlag", -- Unique string ID used for saving/loading
    Callback = function(self, isEnabled)
        -- 'self' is this module's data table
        -- 'isEnabled' is a bool indicating if the module was toggled on or off
        if isEnabled then
            print("My Module was enabled!")
        else
            print("My Module was disabled!")
        end
    end
})
```

* **Name **(string): visible label.
* **Description **(string): optional text shown when user expands the module.
* **Icon **(string, asset ID).
* **Flag** (string): an internal identifier used for config saving. Must be unique.
* **Callback** (function): what happens when toggled on/off. You can place your logic here.
Accessing your module: `MyTab.Modules["MyModuleFlag"]`.

### 4.1 Additional Module Data
Each Module object has these built-in fields:
* `Module.Data.Enabled` (boolean) whether the module is currently on or off.
* `Module.Data.Keybind` (optional) the user’s chosen keybind for toggling.
* `Module.Objects.Module` (the actual UI frame).
* `Module.Functions.Toggle(bool, override, notify, save)` forcibly toggles or untoggles the module programmatically.

# 5. Adding Settings to a Module
Night includes a variety of “Settings” that can be appended to modules:

1. Divider
2. MiniToggle
3. Slider
4. TextBox
5. ToggleList

All these are created via `Module.Functions.Settings.<SettingType>(data)`.
