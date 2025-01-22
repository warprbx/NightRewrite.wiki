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
If you want **Night** to do special initialization (e.g., saving as root place instead of `game.PlaceId`, loading local dev scripts), you can define:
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
They automatically appear in the module’s “Settings” sub-UI when the user expands the module and clicks the “Settings” button.
Below is a breakdown of each:
### 5.1 Divider
A **Divider** is just text you can use to group or label settings.

```lua
local MyDivider = MyModule.Functions.Settings.Divider({
    Text = "My Divider Title",
    Flag = "MyDividerFlag"
})
```

### 5.2 MiniToggle
A **MiniToggle** is a simple On/Off switch that does not appear on the main module’s big toggle. It’s a secondary toggle under the “Settings.”

```lua
local MyMiniToggle = MyModule.Functions.Settings.MiniToggle({
    Name    = "Extra Feature",
    Default = false,    -- If the config has no saved data, default is used
    Flag    = "MyMiniToggleFlag",
    Divide  = "Optional Divider Title", -- optionally also create a divider right above
    Callback = function(self, isEnabled)
        print("MiniToggle is now:", isEnabled)
        -- Put your code logic here
    end
})
```

### 5.3 Slider
A **Slider** allows you to choose a numeric value between `Min`and `Max`, with a certain number of decimals:

```lua
local MySlider = MyModule.Functions.Settings.Slider({
    Name = "Speed Amount",
    Min = 0,
    Max = 150,
    Default = 50,
    Decimals = 1,
    Flag = "SpeedSliderFlag",
    Divide = "Movement Sliders",    -- optionally create a divider
    Callback = function(self, value)
        print("User picked speed:", value)
    end
})
```
### 5.4 TextBox
A **TextBox** is for free text input (string). For example:

```lua
local MyTextBox = MyModule.Functions.Settings.TextBox({
    Name = "Chat Spam Text",
    PlaceHolderText = "Enter text to spam",
    Default = "Hello, world!",
    Flag = "SpamTextFlag",
    Divide = "Spam Settings",  -- optional divider
    Callback = function(self, text)
        print("The user typed:", text)
    end
})
```
### 5.5 ToggleList
A **ToggleList** is like a drop-down of multiple items. It can be single-select or multi-select.

If `SelectLimit = 1`, only one item is allowed.
If `SelectLimit > 1`, user can select multiple.

```lua
-- Single select example
local SingleList = MyModule.Functions.Settings.ToggleList({
    Name = "Select a theme",
    Default = "Dark",
    Options = {"Dark","Light","Aqua","Night"},
    SelectLimit = 1,
    Flag = "ThemeSelectorFlag",
    Divide = "Theme", -- optional divider
    Callback = function(self, selectedValue)
        print("User selected:", selectedValue)
    end
})

-- Multi select example
local MultiList = MyModule.Functions.Settings.ToggleList({
    Name = "Pick your favorite fruits",
    Default = {"Apple","Banana"},  -- table means it starts with Apple & Banana selected
    Options = {"Apple","Banana","Orange","Mango"},
    SelectLimit = 3,
    Flag = "FruitListFlag",
    Callback = function(self, selectedValuesTable)
        print("User selected multiple:", selectedValuesTable)
    end
})
```
Optionally, if you set `Tab = true`, the toggle list itself will open an entirely separate sub-tab. If `Tab = false`, it simply shows these items inline in the Settings UI.

# 6. Toggling the Entire UI
By default, the UI can be toggled on/off using a key (set in `Night.Config.UI.ToggleKeyCode`, default is `LeftAlt`).
You can also do it by script:

```lua
Night.Assets.Main.ToggleVisibility(true)  -- Show the UI
Night.Assets.Main.ToggleVisibility(false) -- Hide the UI
```

# 7. Uninjecting or Reloading
To completely remove **Night** from the game or your environment:

```lua
Night.Main.Uninject()
```
That call:
* Destroys all GUIs
* Disconnects all connections in `Night.Connections`
* Clears `getgenv().Night` entirely

# 8. Putting It All Together (Demo)
Below is a minimal “demo” script illustrating each step.
Assume you’re placing this inside `Night/Games/12345678.lua` or `Night/Games/Universal.lua`.

```lua
-- 1) Access the main references:
local Night      = getgenv().Night
local Assets     = Night.Assets
local Dashboard  = Night.Dashboard   -- The built-in Dashboard page

-- 2) Create your own Page (OPTIONAL). 
--    If you only need the Dashboard, you can skip this.
local ExamplePage = Assets.Pages.NewPage({
    Name = "Example Page",
    Icon = "rbxassetid://117431283631",
    Default = false
})

-- 3) Create a Tab in the Dashboard
local ExampleTab = Dashboard.NewTab({
    Name    = "Demo Tab",
    Icon    = "rbxassetid://11419703997",
    TabInfo = "Click me to open the demo tab window",
    Dashboard = Dashboard
})

-- 4) Create a Module in that Tab
local ExampleModule = ExampleTab.Functions.NewModule({
    Name = "HelloWorld",
    Description = "An example module that prints to console.",
    Icon = "rbxassetid://91498840989140",
    Flag = "HelloWorldFlag",
    Callback = function(self, isEnabled)
        if isEnabled then
            print("[HelloWorld Module] Enabled")
        else
            print("[HelloWorld Module] Disabled")
        end
    end
})

-- 5) Add a few Settings to it:

-- 5.1 Divider
ExampleModule.Functions.Settings.Divider({
    Text = "Just a section break",
    Flag = "HelloDivider"
})

-- 5.2 MiniToggle
ExampleModule.Functions.Settings.MiniToggle({
    Name = "Extra Toggle",
    Default = false,
    Flag = "ExtraToggleFlag",
    Callback = function(self, enabled)
        print("Extra Toggle is now:", enabled)
    end
})

-- 5.3 Slider
ExampleModule.Functions.Settings.Slider({
    Name = "Volume",
    Min = 0,
    Max = 100,
    Default = 25,
    Decimals = 0,
    Flag = "VolumeSliderFlag",
    Callback = function(self, value)
        print("Volume is now:", value)
    end
})

-- 5.4 TextBox
ExampleModule.Functions.Settings.TextBox({
    Name = "Some Text",
    PlaceHolderText = "Write here...",
    Default = "Night UI Rocks!",
    Flag = "SomeTextFlag",
    Callback = function(self, text)
        print("User typed:", text)
    end
})

-- 5.5 ToggleList
ExampleModule.Functions.Settings.ToggleList({
    Name = "Select a fruit",
    Default = "Apple",
    Options = {"Apple","Banana","Cherry"},
    SelectLimit = 1,
    Flag = "FruitListFlag",
    Callback = function(self, selection)
        print("FruitList user selected:", selection)
    end
})

-- Done!
-- This will appear as a new Tab on the Dashboard. The user can open/close the tab, 
-- enable/disable the module, and configure these settings. Configs automatically save.

-- 6) Optionally show/hide UI on demand:
Night.Assets.Main.ToggleVisibility(true)  -- Show UI
-- or
Night.Assets.Main.ToggleVisibility(false) -- Hide UI

```

# 9. Additional Notes & References
* **Mobile Support**: Night automatically checks if `UIS.TouchEnabled` is true, then resizes or adds additional mobile UI bits. For example, you can create your own mobile buttons:

```lua
-- Example of a "Mobile only" button:
local MobileBtn = Night.Background.Functions.CreateMobileButton({
    Name  = "SuperJump",
    Flag  = "MobileSuperJump",
    Callback = function(buttonData)
        print("User tapped the SuperJump mobile button!")
    end
})
```
* **Keybinds**: If a module’s user sets a keybind, it’s stored in `Module.Data.Keybind`. By default, pressing that key toggles the module on/off.
* **Config System**: Everything is automatically saved to JSON in `Night/Config/<filename>.json` under the relevant sub-tables (e.g., `Modules`, `Keybinds`, `Sliders`, etc.). The `Flag` property you provide to each module/setting is used as the key.

# 10 Complex / Old Wiki

```lua
-- BEFORE EXECUTING THE LOADER
getgenv().NightInit = {
    GameSave = "root", -- saves as the root place id
    CheckOtherConfig = true, -- check the root id and place id for config file
    Dev = true -- if true will enable dev mode to only load local files
}

-- AFTER EXECUTING THE LOADER
local Night = getgenv().Night -- Nights Global
local Main = Night.Main -- Nights main


Night.GameSave = game.PlaceId -- what the config will save as
Night.GameSave = Night.GameRootId -- for games with multi places

Main.Uninject() -- uninject
Main.Load("file", localfile) -- load(loader should call this), file(string, not required), if file exists will loadstring it, localfile(boolean, not required)
Main.ToggleVisibility(true) -- toggle ui visibility

local Background = Night.Background -- Background

local Assets = getgenv().Night.Assets

-- making pages
local Page = Assets.Pages.NewPage({
    Name = "Name", -- name(required), string
    Icon = "", -- icon(required), depends what your using, can use getcustomasset
    Default = true -- default(optional), boolean, if true will be the page night loads on
})

local Dashboard = Night.Dashboard

-- making tabs
local TabName = Assets.Dashboard.NewTab({
    Name = "Name", -- name(required), string
    Icon = "", -- icon(required), depends what your using, can use getcustomasset
    TabInfo = "Tab Info", -- tab info(optional), string
    Dashboard = Night.Dashboard -- dashboard(required), table, should always be Night.Dashboard
})

-- making modules
local Module = TabName.Functions.NewModule({
    Name = "Name", -- name(required), string
    Description = "Description", -- description(optional), string
    Icon = "", -- icon(required), depends what your using, can use getcustomasset
    Flag = "Flag", -- flag(required), string, what the module will save as in config file and module table
    Callback = function(self, enabled) -- callback(required), function, self being the moduledata(table) and enabled(boolean) being what the callback is
        print(self, enabled)
    end
})
-- Settings
-- Dividers
Module.Functions.Settings.Divider({Text = "Text", Flage = "Divider"}) -- text(required), string, text displayed, flag(required), string, what it will be saved as in settings table

-- TextBox
Module.Functions.Settings.TextBox({
    Name = "Name", -- Name(required), string 
    PlaceHolderText = "Place Holder Text", -- Place Holder Text(string, not required), text displayed when no text is in the textbox
    Flag = "Flag", -- Flag(required), string, what it will be saved as in settings table and in config file
    Divide = "Textbox", -- Divide(string, not required), creates a divider above the textbox
    Callback = function(self, text) -- Callback(function, required), self being the Textbox Data(table) and text(string) being the text in the textbox callback
        print(text)
    end
})

-- Mini Toggle
Module.Functions.Settings.MiniToggle({
    Name = "Name", -- Name(required), string
    Default = false, -- Default(not required), boolean, if true will be enabled by default if no config
    Flag = "Flag", -- Flag(required), string, what it will be saved as in settings table and in config file
    Divide = "Mini Toggle", -- Divide(string, not required), creates a divider above the mini toggle
    Callback = function(self, enabled) -- Callback(function, required), self being the MiniToggle Data(table) and enabled(boolean) being what the callback is
        print("Self:",self,"Enabled:",enabled)
    end
})

-- Slider
Module.Functions.Settings.Slider({
    Name = "Name", -- Name(required), string
    Min = 0, -- Min(required), number, minimum value
    Max = 100.5, -- Max(required), number, maximum value
    Default = 50, -- Default(not required, recommended), number, default value
    Decimals = 1, -- Decimals(not required), number, how many decimals will be displayed
    Divide = "Slider", -- Divide(string, not required), creates a divider above the slider
    Flag = "Flag", -- Flag(required), string, what it will be saved as in settings table and in config file
    Callback = function(self, value) -- Callback(function, required), self being the Slider Data(table) and value(number) being the value in the slider callback
        print("Self:",self,"Value:",value)
    end
})

-- ToggleLists
Module.Functions.Settings.ToggleList({
    Default = "Option 1", -- Default(not required, recommended), string, what will be selected by default
    Options = {"Option 1", "Option 2", "Option 3"}, -- Options(required), table, options to select from
    SelectLimit = 1, -- SelectLimit(not required), number, how many options can be selected
    Divide = "Normal ToggleList", -- Divide(string, not required), creates a divider above the ToggleList
    Flag = "NormalToggleList", -- Flag(required), string, what it will be saved as in settings table and in config file
    Tab = false, -- Tab(boolean, not required, default = true), if true will create a tab for the ToggleList
    Callback = function(self, value) -- Callback(function, required), self being the ToggleList Data(table) and value(string) being the value in the ToggleList callback
        print("Self:",self,"Value:",value)
    end
})

-- Multi Select ToggleList
Module.Functions.Settings.ToggleList({
    Default = "Option 1", -- Default(not required, recommended), string, what will be selected by default
    Options = {"Option 1", "Option 2", "Option 3"}, -- Options(required), table, options to select from
    SelectLimit = 2, -- SelectLimit(not required), number, how many options can be selected
    Divide = "Multi Select ToggleList", -- Divide(string, not required), creates a divider above the ToggleList
    Flag = "MultiSelectToggleList", -- Flag(required), string, what it will be saved as in settings table and in config file
    Tab = false, -- Tab(boolean, not required, default = true), if true will create a tab for the ToggleList
    Callback = function(self, value) -- Callback(function, required), self being the ToggleList Data(table) and value(table) being the value in the ToggleList callback
        print("Self:",self,"Value:",value, table.unpack(value))
    end
})

-- Idk what to call ts bit icl

local Tabs = Night.Dashboard.Tabs -- Tabs for dashboard, TabBackground and Tabs
local RealTabs = Tabs.Tabs -- Real Tabs for dashboard
local Tab = RealTabs.TabName
local Functions = Tab.Functions
local Modules = Tab.Modules

Funtions.ToggleTab(visible, animation, reopen) -- visible(boolean, toggles visiblity), animation(boolean, close and open animation), reopen(boolean, if true Night.CurrentOpenTab wont be set to nil)
Functions.Search(result) -- result(string), string, what to search for in the tab(in terms of the visibility this returns nil)
Functions.NewModule(data) -- read above

local Module = Modules.ModuleName
local ModuleData = Module.Data
local ModuleFunctions = Module.Functions
local SettingFuncs = ModuleFunctions.Settings
local ModuleSettings = Module.Settings

print(ModuleData.Enabled) -- if Module is enabled(boolean)
print(ModuleData.Keybind) -- keybind set(EnumItem, Enum.KeyCode)
print(ModuleData.SettingKeybind) -- if user is setting a keybind(boolean)

ModuleFunctions.Toggle(enabled, override) -- enabled(boolean, toggles the module), override(boolean, not required), will override the check for if module is enabled, example being if a module is enabled u can recall the callback as enabled if this is false u cant enable/disabe twice
SettingFuncs.Divider(data) -- read above for settings

local SettingFlag = ModuleSettings.SettingFlag -- example would be if i had a minitoggle with flag of mini would be ModuleSettings.Mini which is the setting data returned as self on setting callbackc
local SettingFunctions = SettingFlag.Functions -- u can experiment with this yourself by printing all the functions
```



