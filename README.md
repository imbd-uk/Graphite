# Graphite

A clean, minimal UI library for Roblox. Everything is built in code, scales with the screen, and cleans up after itself.

- Window with dragging, minimise, a toggle key and a close confirmation
- Tabs, sections and 15 element types
- Notifications with buttons
- Command bar and console
- Built-in Settings tab: themes, accent colour, UI scale, transparency, configs
- Saved configs and shareable config codes
- Tooltips, top-bar search, locked elements, reset to default
- Player list with spectate and custom actions
- ESP preview, stats bar, mobile toggle button
- Controller support
- Animated background, with a frame-rate setting

---

## Contents

- [Installation](#installation)
- [Quick start](#quick-start)
- [Window](#window)
- [Tabs and sections](#tabs-and-sections)
- [Elements](#elements)
  - [Shared options and methods](#shared-options-and-methods)
  - [Label](#label) · [Paragraph](#paragraph) · [Button](#button) · [Buttons](#buttons) · [Toggle](#toggle) · [Slider](#slider) · [TextBox](#textbox) · [Dropdown](#dropdown) · [Keybind](#keybind) · [ColorPicker](#colorpicker) · [Choice](#choice) · [ReorderList](#reorderlist) · [PlayerList](#playerlist) · [ESPPreview](#esppreview)
- [Notifications](#notifications)
- [Command bar and console](#command-bar-and-console)
- [Flags and configs](#flags-and-configs)
- [Themes](#themes)
- [Settings tab](#settings-tab)
- [Stats bar and mobile button](#stats-bar-and-mobile-button)
- [Controller](#controller)
- [ESP](#esp)
- [Configuration](#configuration)
- [Icons](#icons)
- [Errors and cleanup](#errors-and-cleanup)
- [License](#license)

---

## Installation

Graphite runs on the client only. It parents itself to the player's `PlayerGui`.

### Loadstring (one line)

Where `loadstring` and `game:HttpGet` are available, you don't need to add any scripts:

```lua
local UI = loadstring(game:HttpGet('https://raw.githubusercontent.com/imbd-uk/Graphite/main/main'))()
```

Graphite downloads its icon list from this repo the first time it needs an icon. If the client can write files, it saves just the icons it used to `Graphite/Icons.json`, so later runs don't download anything. Use `UI` exactly like the [Quick start](#quick-start) below; just leave out the `require` line.

### ModuleScript (Roblox Studio)

A normal Roblox game can't use `loadstring` or `HttpGet` on the client, so add the files instead:

1. Create a **ModuleScript** named `Graphite` in `ReplicatedStorage` and paste in the contents of `main`.
2. Create a **ModuleScript** named `Icons` **inside** `Graphite` and paste in the contents of `icons`.
3. Require it from a **LocalScript**, for example in `StarterPlayerScripts`.

```
ReplicatedStorage
└── Graphite      (ModuleScript)
    └── Icons     (ModuleScript)
```

If the icon list can't be found or downloaded, Graphite still works. It prints one warning and leaves the icons blank.

## Quick start

```lua
local ReplicatedStorage = game:GetService('ReplicatedStorage')
local UI = require(ReplicatedStorage:WaitForChild('Graphite'))

local Window = UI:Create({
	Name = 'Graphite',
	Version = 'v1.0',
	Key = Enum.KeyCode.RightShift
})

local Home = Window:CreateTab({ Name = 'Home', Icon = 'home' })
local Main = Home:CreateSection({ Name = 'Main' })

Main:Toggle({
	Name = 'Sprint',
	Description = 'Hold shift to run.',
	Flag = 'Sprint',
	Default = true,
	Callback = function(Value: boolean)
		print('Sprint', Value)
	end
})

Main:Slider({
	Name = 'Walk speed',
	Flag = 'WalkSpeed',
	Min = 16,
	Max = 100,
	Default = 16,
	Suffix = ' studs',
	Callback = function(Value: number)
		print('Speed', Value)
	end
})

Window:Notify({ Title = 'Loaded', Message = 'Press Right Shift to toggle the UI.', Type = 'Success' })
```

All options use PascalCase. Every option is optional; anything you leave out uses its default.

---

## Window

### `UI:Create(Options) -> Window`

| Option | Type | Default | Description |
|---|---|---|---|
| `Name` | string | `'Graphite'` | Title shown in the top bar and on the loading screen. |
| `Version` | string | `''` | Your script's version, shown next to the title, e.g. `'v1.0'`. |
| `Key` | KeyCode | `RightShift` | Shows and hides the window. Players can change it in Settings. |
| `TabLocation` | string | `'Side'` | `'Side'` puts the tabs in a sidebar, `'Top'` in a strip under the title bar. |
| `LoadingScreen` | boolean | `true` | Shows the animated loading screen first. |
| `LoadingTime` | number | `1.6` | Seconds the loading screen stays up. |
| `Parent` | Instance | `PlayerGui` | Where the ScreenGui goes. |

Graphite's own version is in `UI.Version` (for example `'1.0.0'`). It's printed to the output the first time a window is made, so bug reports can say which build they're on. Turn that off with `UI.Config.PrintVersion = false`.

**Top tabs:** with `TabLocation = 'Top'` the tabs sit centred in a strip under the title bar, with your avatar and display name at the right end, and the pages are a centred column. When there are more tabs than fit, they line up from the left and the strip scrolls with the mouse wheel; switching tabs scrolls the open one into view. `Config.TopTabs` sets the strip height, page width, whether the profile shows and whether the tabs are centred.

```lua
local Window = UI:Create({
	Name = 'My Game',
	Version = 'v1.0',
	TabLocation = 'Top'
})
```

**Remembered between sessions:** the window reopens where it was last dragged and on the tab that was open last (by tab name, Settings included). Turn either off with `Config.RememberPosition` and `Config.RememberTab`.

**Search:** type in the top-bar search box to find any element by name or description. Up and Down move through the results, Enter jumps to the highlighted one, and clicking the box on a minimised window opens it back up.

### Window methods

| Method | Description |
|---|---|
| `Window:CreateTab(Options)` | Adds a tab. See [Tabs and sections](#tabs-and-sections). |
| `Window:Notify(Options)` | Shows a notification. See [Notifications](#notifications). |
| `Window:Toggle(Visible?)` | Shows or hides the window. With no argument it flips. |
| `Window:Minimise(State?)` | Collapses the window to its top bar. |
| `Window:SetKey(KeyCode?)` | Changes the toggle key. |
| `Window:SetTheme(Name)` | Switches theme: `'Graphite'`, `'Paper'`, `'Midnight'` or one you added. |
| `Window:SetAccent(Color3?)` | Overrides the theme's accent colour. `nil` goes back to the theme's. |
| `Window:SetScale(Percent)` | UI scale, 50–150. |
| `Window:SetTransparency(Percent)` | Window transparency, 0–80. |
| `Window:SetPlexusFps(Fps)` | Frame rate of the animated background, 30–120. |
| `Window:SetNotificationPosition(Position)` | `'BottomRight'`, `'TopRight'`, `'BottomLeft'` or `'TopLeft'`. |
| `Window:SetRegion(Text?)` | Text at the end of the stats bar, e.g. `'EU'`. |
| `Window:SetStatsVisible(Visible)` | Shows or hides the stats bar. |
| `Window:SetStatsPosition(Position)` | `'TopRight'`, `'TopLeft'` or `'TopCentre'`. |
| `Window:SetMobileButton(Visible)` | Shows or hides the mobile toggle button. |
| `Window:Destroy()` | Removes the window and disconnects everything it made. |

---

## Tabs and sections

```lua
local Combat = Window:CreateTab({ Name = 'Combat', Icon = 'swords' })
local Aim = Combat:CreateSection({ Name = 'Aim' })
```

| `CreateTab` option | Type | Default | Description |
|---|---|---|---|
| `Name` | string | `'Tab'` | Tab name in the sidebar. |
| `Icon` | string | `''` | A [Lucide](https://lucide.dev/icons) icon name, or an `rbxassetid://` image. |

| `CreateSection` option | Type | Default | Description |
|---|---|---|---|
| `Name` | string | `'Section'` | Heading shown above the section's elements. |
| `Collapsible` | boolean | `true` | Clicking the heading folds the section away. |
| `Folded` | boolean | `false` | Starts folded. Once a player folds or opens a section, their choice is remembered instead. |

`Section:SetFolded(true)` folds a section from code, and `Section.Folded` says whether it is folded. Search still finds elements in folded sections and opens the section when you jump to one. An element hidden with `:SetVisible(false)` stays hidden when its section opens.

`Tab:Select()` opens a tab from code. The Settings tab is added for you as the last tab.

---

## Elements

Elements are created on a section: `Section:Toggle({...})`, `Section:Slider({...})` and so on. Each call returns the element object.

### Shared options and methods

These work on every element:

| Option | Type | Description |
|---|---|---|
| `Name` | string | The element's title. |
| `Description` | string | Grey text under the title. Leave it out for a shorter row. |
| `Callback` | function | Runs when the value changes or the element is used. |
| `Flag` | string | Saves the value in configs. See [Flags and configs](#flags-and-configs). |
| `Tooltip` | string | Shown when hovering over the row. |
| `Locked` | boolean | Greys the element out and blocks input. |
| `LockReason` | string | Message shown when someone clicks a locked element. |
| `Resettable` | boolean | `false` hides the reset icon on this element. |
| `ResetTo` | any | What resetting puts back, if it shouldn't be `Default`. |

| Method | Description |
|---|---|
| `:SetCallback(Function)` | Replaces the callback. |
| `:SetName(Text)` | Changes the title. |
| `:SetDescription(Text)` | Changes the description. |
| `:SetVisible(Visible)` | Shows or hides the row. |
| `:SetLocked(Locked, Reason?)` | Locks or unlocks the element. |
| `:SetTooltip(Text?)` | Sets or removes the tooltip. |
| `:Destroy()` | Removes the element. |

Elements with a value also have `:Set(Value, Silent?)`. Pass `Silent = true` to change the value without running the callback. The current value is in `Element.Value`.

**Reset to default:** toggles, sliders, text boxes, dropdowns, keybinds, colour pickers and choices show a small reset icon after their title once the value is changed. It appears while the row is hovered or selected with a controller (always on touch screens), and clicking it puts the default back and runs the callback. From code, `:Reset()` does the same and `:IsChanged()` says whether the value differs from the default. Controls in the Settings tab reset to Graphite's defaults.

### Label

A row of text with no control.

```lua
local Status = Main:Label({ Name = 'Status', Description = 'Waiting...' })
Status:Set('Status', 'Ready')
```

| Option | Default |
|---|---|
| `Name` | `'Label'` |
| `Description` | `''` |

**Methods:** `:Set(Name?, Description?)`

### Paragraph

A block of text that wraps and grows to fit. Good for notes, changelogs and instructions.

```lua
Main:Paragraph({
	Name = 'About',
	Content = 'Paragraphs wrap their text and grow to fit it.'
})
```

| Option | Default |
|---|---|
| `Name` | `'Paragraph'` |
| `Content` | `''` |

**Methods:** `:Set(Title?, Content?)`

### Button

```lua
Main:Button({
	Name = 'Print',
	Description = 'Prints to the output.',
	Callback = function()
		print('Pressed')
	end
})
```

| Option | Default |
|---|---|
| `Name` | `'Button'` |
| `Description` | `''` |

**Methods:** `:Press()` runs the callback as if clicked.

### Buttons

Several buttons in one row. Leave `Name` empty for a full-width row. Give it a `Name` to put the buttons on the right of a titled row.

```lua
Main:Buttons({
	Buttons = {
		{ Name = 'Save', Callback = function() print('Save') end },
		{ Name = 'Load', Callback = function() print('Load') end },
		{ Name = 'Delete', Style = 'Danger', Callback = function() print('Delete') end }
	}
})
```

| Option | Default | Description |
|---|---|---|
| `Name` | `''` | Empty for a full-width row. |
| `Description` | `''` | |
| `Buttons` | `{}` | List of `{ Name, Callback, Style }`. `Style` is `'Danger'` (red text) or `'Muted'` (grey text). |

**Methods:** `:SetButtonCallback(Name, Callback)`, `:SetButtonText(Name, Text)`

### Toggle

```lua
local Chams = Main:Toggle({
	Name = 'Chams',
	Flag = 'Chams',
	Default = false,
	Callback = function(Value: boolean)
		print('Chams', Value)
	end
})
```

| Option | Default |
|---|---|
| `Name` | `'Toggle'` |
| `Description` | `''` |
| `Default` | `false` |

**Callback:** `(Value: boolean)`

**Methods:** `:Set(Value, Silent?)`

#### Toggle add-ons

A toggle can carry its own keybind and colour swatch next to the switch.

```lua
Chams:AddKeybind({ Default = Enum.KeyCode.C, Flag = 'ChamsKey' })

Chams:AddColorPicker({
	Default = Color3.fromRGB(255, 90, 90),
	Flag = 'ChamsColour',
	Callback = function(Colour: Color3)
		print(Colour:ToHex())
	end
})
```

| `AddKeybind` option | Default | Description |
|---|---|---|
| `Default` | none | Starting key. |
| `Mode` | `'Toggle'` | `'Toggle'` flips the toggle; `'Hold'` keeps it on while the key is held. |
| `Flag` | none | Saves the key in configs. |
| `Changed` | none | `function(Key: KeyCode?)`, runs when the player rebinds it. |

| `AddColorPicker` option | Default |
|---|---|
| `Default` | `Color3.fromRGB(91, 140, 255)` |
| `Transparency` | none; a number from 0 to 1 adds a transparency bar (see [ColorPicker](#colorpicker)) |
| `Flag` | none |
| `Callback` | `function(Colour: Color3, Transparency: number?)` |

### Slider

```lua
Main:Slider({
	Name = 'Field of view',
	Flag = 'FieldOfView',
	Min = 70,
	Max = 120,
	Default = 70,
	Increment = 5,
	Callback = function(Value: number)
		workspace.CurrentCamera.FieldOfView = Value
	end
})
```

| Option | Default | Description |
|---|---|---|
| `Name` | `'Slider'` | |
| `Description` | `''` | |
| `Min` | `0` | |
| `Max` | `100` | |
| `Default` | `50` | |
| `Increment` | `1` | Values snap to this step. |
| `Suffix` | `''` | Added after the number, e.g. `' studs'`, `'%'`. |

Players can drag the slider or click the number to type a value.

**Callback:** `(Value: number)`

**Methods:** `:Set(Value, Silent?)`

### TextBox

```lua
Main:TextBox({
	Name = 'Nickname',
	Flag = 'Nickname',
	Placeholder = 'Type a name...',
	Callback = function(Text: string, EnterPressed: boolean)
		print(Text, EnterPressed)
	end
})
```

| Option | Default | Description |
|---|---|---|
| `Name` | `'Text Box'` | |
| `Description` | `''` | |
| `Placeholder` | `'Enter text...'` | Shown while empty. |
| `Default` | `''` | Starting text. |
| `ClearOnFocus` | `false` | Clears the box when clicked. |

**Callback:** `(Text: string, EnterPressed: boolean)`, runs when the box loses focus.

**Methods:** `:Set(Text, Silent?)`

### Dropdown

```lua
-- Single choice
Main:Dropdown({
	Name = 'Team',
	Flag = 'Team',
	Options = { 'Prisoner', 'Police', 'Criminal' },
	Default = 'Police',
	Callback = function(Option: string)
		print(Option)
	end
})

-- Multi-select
Main:Dropdown({
	Name = 'Weapons',
	Multi = true,
	Options = { 'Pistol', 'Rifle', 'Shotgun', 'Knife' },
	Default = { 'Pistol' },
	Callback = function(Selected: { string })
		print(table.concat(Selected, ', '))
	end
})

-- Players in the server, kept up to date
Main:Dropdown({
	Name = 'Teleport To',
	Players = true,
	ExcludeSelf = true,
	Callback = function(Player: Player?)
		if Player then print(Player.Name) end
	end
})
```

| Option | Default | Description |
|---|---|---|
| `Name` | `'Dropdown'` | |
| `Description` | `''` | |
| `Options` | `{}` | The list to pick from. |
| `Default` | none | An option, or a list of options when `Multi` is on. |
| `Multi` | `false` | Lets players pick more than one. |
| `Players` | `false` | Fills the list with the players in the server and updates it as they join and leave. |
| `ExcludeSelf` | `false` | With `Players`, leaves the local player out. |
| `Search` | auto | Adds a search box. On by default for player lists and lists longer than 8. |

**Callback:** `(Value)`, which is the option, a list of options (`Multi`) or a `Player` (`Players`).

**Methods:**
- `:Set(Value, Silent?)`
- `:Refresh(NewOptions, KeepValue?)` replaces the list. With `KeepValue`, the selection stays if it's still in the list.

### Keybind

```lua
Main:Keybind({
	Name = 'Aim Assist',
	Mode = 'Hold',
	Default = Enum.KeyCode.Q,
	Flag = 'AimKey',
	Callback = function(Active: boolean)
		print('Aiming', Active)
	end
})
```

| Option | Default | Description |
|---|---|---|
| `Name` | `'Keybind'` | |
| `Description` | `''` | |
| `Default` | none | Starting key. |
| `Mode` | `'Press'` | See below. |
| `Changed` | none | `function(Key: KeyCode?)`, runs when the player rebinds it. |

| Mode | Callback receives | Behaviour |
|---|---|---|
| `'Press'` | the `KeyCode` | Fires each time the key is pressed. |
| `'Toggle'` | `Active: boolean` | Each press flips it on or off. |
| `'Hold'` | `Active: boolean` | On while the key is held. |
| `'Always'` | `Active: boolean` | Always on. |

Players click the box and press a key to rebind it. Backspace clears it; Escape cancels.

**Methods:**
- `:Set(KeyCode?, Silent?)`
- `:SetMode(Mode)`
- `:SetActive(Active, Silent?)`
- `:GetState()`
- `:SetChanged(Callback)`

### ColorPicker

```lua
Main:ColorPicker({
	Name = 'Highlight colour',
	Flag = 'Highlight',
	Default = Color3.fromRGB(91, 140, 255),
	Callback = function(Colour: Color3)
		print(Colour:ToHex())
	end
})
```

| Option | Default |
|---|---|
| `Name` | `'Colour Picker'` |
| `Description` | `''` |
| `Default` | `Color3.fromRGB(91, 140, 255)` |
| `Transparency` | none |

Click the swatch to open a saturation/value square, a hue bar, and hex and RGB boxes. Both boxes can be typed in: a hex code like `#FF5050`, or any three numbers from 0 to 255 like `255, 80, 80` or `255 80 80`. Anything else puts the old value back.

**Transparency:** give `Transparency` a number from 0 (solid) to 1 (invisible) and the picker gets a transparency bar next to the hue bar, plus a third box where you can type the transparency as a percentage (0% solid, 100% invisible, like the Transparency slider in Settings). The callback then gets the transparency as well, the hex box shows eight digits (the last two are the opacity, as in `#FF5050BF`), and configs save both.

```lua
Main:ColorPicker({
	Name = 'Fill colour',
	Default = Color3.fromRGB(255, 80, 80),
	Transparency = 0.25,
	Callback = function(Colour: Color3, Transparency: number)
		Highlight.FillColor = Colour
		Highlight.FillTransparency = Transparency
	end
})
```

**Callback:** `(Colour: Color3)`, or `(Colour: Color3, Transparency: number)` with a transparency bar

**Methods:** `:Set(Colour, Silent?)`, `:SetTransparency(Value, Silent?)`. The current transparency is in `Element.Transparency`.

### Choice

A row of pill buttons where one is selected. Optional two-colour swatches sit next to each pill.

```lua
Main:Choice({
	Name = 'Mode',
	Options = { 'Easy', 'Normal', 'Hard' },
	Default = 'Normal',
	Callback = function(Option: string)
		print(Option)
	end
})
```

| Option | Default | Description |
|---|---|---|
| `Name` | `'Choice'` | |
| `Description` | `''` | |
| `Options` | `{}` | Keep it to a few short options. |
| `Default` | none | |
| `Swatches` | `{}` | `{ [Option] = { Color3, Color3 } }`, a split swatch shown next to that option. |

**Callback:** `(Option)`

**Methods:** `:Set(Option, Silent?)`

### ReorderList

A list the player puts in their own order: they drag a row to a new place, or use its up and down arrows. The numbers are each item's place, so it suits anything done in an order, like which slot each gun goes in.

```lua
local Slots = Main:ReorderList({
	Name = 'Gun Slots',
	Description = 'Drag to choose which slot each gun goes in',
	Items = { 'Pistol', 'Shotgun', 'Assault Rifle', 'Sniper' },
	Flag = 'GunSlots'
})

Main:Button({
	Name = 'Pick Up All Guns',
	Callback = function()
		for _, Gun in Slots:Get() do
			PickUp(Gun) -- the player's first gun goes in slot 1
		end
	end
})
```

The list can follow something that changes, like an inventory. Items that leave keep their place, so when one comes back it goes back to the same spot. Items the list has never had go at the bottom.

```lua
local Order = Main:ReorderList({ Name = 'Use Order', Flag = 'UseOrder' })


local function Refresh()
	local Names = {}

	for _, Tool in LocalPlayer.Backpack:GetChildren() do
		table.insert(Names, Tool.Name)
	end

	Order:SetItems(Names)
end


Refresh()
LocalPlayer.Backpack.ChildAdded:Connect(Refresh)
LocalPlayer.Backpack.ChildRemoved:Connect(Refresh)

-- The tools themselves, in the player's order
local Tools = Order:Sort(LocalPlayer.Backpack:GetChildren(), function(Tool)
	return Tool.Name
end)
```

| Option | Default | Description |
|---|---|---|
| `Name` | `'Reorder List'` | |
| `Description` | `''` | |
| `Items` | `{}` | Usually strings. Each one shows once. |
| `Default` | the order of `Items` | The order the reset button puts back. |
| `Numbered` | `true` | Shows each item's place. |
| `Arrows` | `true` | Up and down buttons on each row, for touch screens and controllers. |
| `NewItems` | `'Bottom'` | Where items new to the list go: `'Bottom'` or `'Top'`. |

**Callback:** `(Order: { any })`, once each time the order changes. It doesn't fire on every row passed during a drag, or from `:SetItems`.

**Methods:** `:Get()` returns the order. `:Set(Order, Silent?)` puts the items in that order; any left out stay after the ones given. `:Move(Item, Place)` moves one item, 1 being the top. `:SetItems(Items)` changes which items are in the list, keeping the player's order. `:Sort(List, GetName?)` returns any list sorted into the player's order; `GetName` turns each thing into its item, and things not in the list go last.

Configs save the whole remembered order, including items that aren't in the list right now.

### PlayerList

Every player in the server, with their avatar, team and your own action buttons. A search box at the top filters the list by display name or username as you type.

```lua
local People = Home:CreateSection({ Name = 'Players' })

People:PlayerList({
	ShowSelf = true,
	Spectate = true,
	Actions = {
		{
			Name = 'Kick',
			Style = 'Danger',
			Callback = function(Player: Player)
				-- send a request to your server here
			end
		}
	}
})
```

| Option | Default | Description |
|---|---|---|
| `ShowSelf` | `false` | Includes the local player, tagged "You". |
| `Spectate` | `true` | Adds a Spectate button that moves the camera to that player. |
| `Search` | `true` | Shows the search box. Case doesn't matter, and a leading `@` is ignored. |
| `Actions` | `{}` | List of `{ Name, Callback(Player), Style }`. `Style` is `'Danger'` for red text. |

**Methods:** `:SetActionCallback(Name, Callback)`, `:SetVisible(Visible)`, `:Destroy()`

### ESPPreview

A row that opens a panel with a grey blocky avatar and the ESP drawn on it. It runs the same drawing code as the real ESP, so every change shows straight away. The avatar is R6 if you're R6 and R15 otherwise.

[UI:CreateESP](#esp) adds one for you under its toggles. To put one somewhere else, pass the ESP:

```lua
Visuals:ESPPreview({ Name = 'ESP Preview', ESP = ESP })
```

| Option | Default | Description |
|---|---|---|
| `Name` | `'ESP Preview'` | |
| `Description` | `''` | |
| `ESP` | none | The ESP to show. Without one, the preview keeps its own settings from `Config.ESP`. |
| `Rig` | `'Auto'` | `'Auto'` (your own rig type), `'R6'` or `'R15'`. |

**Methods:** `:Set(Option, Value)` takes any [ESP option](#options); with an ESP attached it changes the real ESP too. `:SetRig(Rig)`, `:SetOpen(Open)`.

---

## Notifications

```lua
Window:Notify({
	Title = 'Server Hop',
	Message = 'Join a different server?',
	Type = 'Info',
	Persistent = true,
	Buttons = {
		{ Name = 'Join', Style = 'Primary', Callback = function() print('Hopping') end },
		{ Name = 'Cancel' }
	}
})
```

| Option | Default | Description |
|---|---|---|
| `Title` | `'Notification'` | |
| `Message` | `''` | |
| `Type` | `'Info'` | `'Info'`, `'Success'`, `'Warning'` or `'Error'`. Sets the icon and colour. |
| `Duration` | `5` | Seconds before it closes. |
| `Persistent` | `false` | Stays until closed or a button is pressed. |
| `Buttons` | `{}` | List of `{ Name, Callback, Style, KeepOpen }`. `Style` is `'Primary'` or `'Danger'`. `KeepOpen` stops the notification closing when pressed. |

Up to 4 show at once. Players can move them in Settings.

---

## Command bar and console

Press `;` to open the command bar. It suggests commands as you type: the up and down arrows pick a suggestion, Tab completes it and Escape closes the bar. Results and errors are written to the console.

```lua
Window:AddCommand({
	Name = 'speed',
	Aliases = { 'ws' },
	Arguments = '<amount>',
	Description = 'Set your walk speed',
	Callback = function(Args: { string }, Text: string)
		local Amount = tonumber(Args[1])
		if not Amount then error('Give a number, e.g. speed 50') end

		local Humanoid = game.Players.LocalPlayer.Character.Humanoid
		Humanoid.WalkSpeed = Amount

		return ('WalkSpeed set to %d.'):format(Amount)
	end
})
```

| Option | Default | Description |
|---|---|---|
| `Name` | `'command'` | What players type. |
| `Aliases` | `{}` | Other names for it. |
| `Arguments` | `''` | Hint shown in suggestions, e.g. `'<player>'`. |
| `Description` | `''` | Shown in suggestions. |
| `Silent` | `false` | Doesn't open the console or log a result. |
| `Callback` | none | `function(Args: { string }, Text: string)`. Return a string to log it. `error()` logs a failure. |

Built-in commands: `help` (alias `cmds`), `clear` (alias `cls`) and `console`.

| Method | Description |
|---|---|
| `Window:AddCommand(Options)` | Adds a command and returns it. |
| `Window:RemoveCommand(Name)` | |
| `Window:FindCommand(Name)` | Finds a command by name or alias. |
| `Window:RunCommand(Text)` | Runs a command line from code. |
| `Window:ToggleCommandBar(State?)` | |
| `Window:SetCommandKey(KeyCode)` | |
| `Window:ToggleConsole(State?)` | |
| `Window:Log(Text, Result?, Success?)` | Writes a line to the console. |
| `Window:ClearConsole()` | |
| `UI:FindPlayer(Query)` | Finds a player by the start of their username or display name. `'me'` is the local player. |

---

## Flags and configs

Give an element a `Flag` and its value is saved in configs:

```lua
Main:Toggle({ Name = 'Sprint', Flag = 'Sprint' })
```

Every element with a flag is in `Window.Flags`:

```lua
print(Window.Flags.Sprint.Value)
```

Players manage configs in the Settings tab: save, load, delete, choose one to load on start, and copy or paste share codes. From code:

| Method | Returns | Description |
|---|---|---|
| `Window:SaveConfig(Name)` | `ok, error?` | Saves every flag. |
| `Window:LoadConfig(Name)` | `ok, error?` | Loads a saved config. |
| `Window:DeleteConfig(Name)` | | Also clears autoload if it pointed at this config. |
| `Window:ListConfigs()` | list | Saved configs with their save times. |
| `Window:SetAutoload(Name?)` | | Config loaded on start. `nil` turns it off. |
| `Window:ExportConfig()` | string | A share code with the current values. |
| `Window:ImportConfig(Code)` | `ok, error?` | Applies a share code. |

When the client has `writefile`/`readfile`, Graphite saves to files:

| File | What's in it |
|---|---|
| `Graphite/<Window name>/Settings.json` | Everything in the Settings tab. Loaded when the window opens. |
| `Graphite/<Window name>/Configs/*.json` | Saved configs. |
| `Graphite/Icons.json` | Only the icons that have been used. |

Without file functions, settings and configs are kept in memory for the session. Flags that load before their element exists are applied as soon as it's created.

---

## Themes

There are three built-in themes: **Graphite** (default), **Paper** (light) and **Midnight** (blue). Players pick one in Settings, or you can switch from code:

```lua
Window:SetTheme('Midnight')
Window:SetAccent(Color3.fromRGB(255, 120, 80))
```

Add your own with `UI:AddTheme`. Any colour you leave out comes from Graphite.

```lua
UI:AddTheme('Forest', {
	Background = Color3.fromRGB(10, 15, 12),
	Surface = Color3.fromRGB(17, 24, 20),
	SurfaceRaised = Color3.fromRGB(25, 34, 28),
	Accent = Color3.fromRGB(120, 220, 150),
	AccentText = Color3.fromRGB(10, 15, 12)
})
```

Theme colours: `Background`, `Surface`, `SurfaceRaised`, `SurfaceHover`, `Footer`, `Text`, `TextMuted`, `TextDisabled`, `Accent`, `AccentText`, `AccentHover`, `Info`, `Success`, `Warning`, `Error`, `Stroke`.

---

## Settings tab

Each window gets a Settings tab, saved per player:

- **Appearance:** theme, accent colour, UI scale, transparency, animated background and its frame rate
- **Interface:** toggle key, mobile button, ping and FPS bar, its position, notification position
- **Command Bar:** command bar options, such as closing after running
- **Configs:** save, load, delete, autoload, share codes
- **Reset:** puts every setting back to its default

Turn it off with `UI.Config.Settings.Enabled = false` before creating the window.

---

## Stats bar and mobile button

**Stats bar:** a small bar at the top of the screen showing FPS, ping, session time and an optional region. Players can turn it off in Settings.

```lua
Window:SetRegion('EU')
Window:SetStatsPosition('TopCentre')
```

**Mobile button:** a small button for touch devices. Tap it to show or hide the window, and drag it to move it. By default it only appears on touch devices. Players can turn it on or off in Settings.

---

## Controller

Graphite works with a gamepad out of the box:

| Button | Does |
|---|---|
| **Select** (View / Back) | Opens the window, or jumps into it if it's open but nothing in it is selected; pressed again, closes it |
| **D-pad / left stick** | Moves between controls |
| **A** | Uses the selected control: flips a toggle, presses a button, opens a dropdown or colour picker, focuses a text box |
| **B** | Closes an open dropdown or colour picker and goes back to its row; otherwise closes the window. Cancels a keybind that's waiting for a key |
| **X** | Resets the selected control to its default |
| **LB / RB** | Previous / next tab |

On a slider or in the colour picker, the d-pad changes the value instead of moving. Hold it to repeat; sliders speed up after a moment. Once the value reaches either end, the same direction moves on to the next control. The selected control gets an outline in the accent colour, and selection stays inside the window.

Keybinds are keyboard keys, so they can't be rebound with a controller. Locked rows can still be selected, and pressing A shows why they're locked.

Change the buttons or turn it off with `UI.Config.Gamepad` (see [Configuration](#configuration)).

---

## ESP

Boxes, corner boxes, skeletons, health bars, names and distance, drawn with the executor's **Drawing** library so they sit over the game. On a client without `Drawing` it draws with frames in a gui of its own instead (`GuiFallback`).

### Built-in settings

Give `CreateESP` a `Parent` and it builds its own settings into your UI, with a [preview](#esppreview). A tab gets two sections, **ESP** and **ESP Settings**; a section gets every control added to it.

```lua
-- Its own tab
local Visuals = Window:CreateTab({ Name = 'Visuals', Icon = 'eye' })
local ESP = UI:CreateESP({ Parent = Visuals })

-- Or inside a section you've already made, on any tab
local ESP = UI:CreateESP({ Parent = Home:CreateSection({ Name = 'ESP' }) })
```

Players get toggles for the box, corner boxes, chams, skeleton, tracers, names, distance, held item and health bar. The settings section has a colour picker for each part (box, corners, chams, skeleton, tracer and text; the chams picker's transparency bar is the chams fill), plus max distance, thickness, box outlines, tracer origin, chams through walls, text size, font, text outline and display names. Show team, team colours and teammate colour appear only while the game has teams. The controls use flags (`ESP.Boxes`, `ESP.BoxColour` and so on), so they save with configs. Options you pass become the starting values:

```lua
local ESP = UI:CreateESP({
	Parent = Visuals,
	Corners = true,
	Chams = true,
	Skeleton = true,
	ShowTeam = false
})
```

You can also add the settings later with `ESP:AddControls(TabOrSection)`. Leave `Parent` out for an ESP with no UI.

### Your own controls

Every setting can be changed live, so it's easy to wire to controls of your own instead:

```lua
Visuals:Toggle({
	Name = 'Skeleton',
	Flag = 'EspSkeleton',
	Callback = function(Value: boolean)
		ESP:Set('Skeleton', Value)
	end
})
```

Every other player is added automatically, including players who join later.

### Options

All of them are in `UI.Config.ESP` too, as the defaults.

| Option | Default | Description |
|---|---|---|
| `Enabled` | `false` | Turns the whole ESP on or off. Off by default, so nothing draws until the player turns it on. |
| `Players` | `true` | Adds every other player automatically. Set at creation only. |
| `Boxes` | `true` | Full box around each target. |
| `Corners` | `false` | Corner brackets instead of `Boxes`. The two would draw over each other, so turning one on turns the other off. Passed together, corners win. |
| `Chams` | `false` | Fills each character in its colour, through walls by default. Uses a Highlight, and Roblox draws at most 31 at once, so in a full server some players go without. |
| `Skeleton` | `false` | Lines between the joints. Works on R6 and R15. |
| `Tracers` | `false` | A line from the edge of the screen to each target. |
| `Names` | `true` | Name above the box. |
| `Distance` | `true` | Distance under the box. |
| `HeldItem` | `false` | The name of the tool the target is holding, under the distance. |
| `HealthBar` | `true` | Bar on the left of the box. Drains from the top and goes green, yellow, red. |
| `ShowTeam` | `true` | `false` hides players on your team. |
| `TeamColours` | `false` | Colours each player with their Roblox team colour. |
| `Colour` | white | Colour for everyone else, and for any part below left without its own. |
| `TeamColour` | green | Colour for teammates, when `TeamColours` is off. |
| `BoxColour` | none | Box colour. Leave it out to use `Colour`. |
| `CornerColour` | none | Corner box colour. |
| `ChamsColour` | none | Chams fill and outline colour. |
| `SkeletonColour` | none | Skeleton colour. |
| `TracerColour` | none | Tracer colour. |
| `TextColour` | none | Colour for the name, distance and held item. |
| `ColourFunction` | none | `function(Target) -> Color3?` for your own rules. See below. |
| `MaxDistance` | `1000` | Studs. `0` for no limit. |
| `Thickness` | `1` | Line thickness. |
| `TextSize` | `14` | |
| `Font` | `2` | Drawing font: `0` UI, `1` System, `2` Plex, `3` Monospace. |
| `Outline` | `true` | Dark outline around text. |
| `BoxOutline` | `true` | A dark edge around boxes and corner boxes, so they read on any background. |
| `OutlineColour` | black | Colour of that edge. |
| `TracerOrigin` | `'Bottom'` | Where tracers start: `'Bottom'`, `'Centre'` or `'Top'` of the screen, or `'Mouse'`. |
| `ChamsFill` | `0.5` | Chams fill transparency. `1` leaves only the outline. |
| `ChamsOutline` | `0` | Chams outline transparency. |
| `ChamsThroughWalls` | `true` | `false` fills only the parts you can see. |
| `NoItemText` | `''` | Shown as the held item when the target holds nothing. `''` hides the line. |
| `TextGap` | `4` | Pixels between the box and the name or distance, so they clear the health bar. |
| `BoxRatio` | `1.8` | Box height compared with its width. |
| `CornerLength` | `0.25` | Corner arm length, as a share of the box. |
| `HealthBarWidth` | `2` | Pixels. |
| `HealthBarGap` | `3` | Pixels between the bar and the box. |
| `HealthColour` | green | Full health. |
| `MidHealthColour` | yellow | Half health. |
| `LowHealthColour` | red | Nearly empty. |
| `HealthBarBackground` | black | The backing behind the bar. |
| `UseDisplayName` | `true` | Shows display names instead of usernames. |
| `DistanceFormat` | `'%dm'` | How the distance reads. The number is in studs. |
| `Parent` | none | A tab or section to build the settings into. Set at creation only. |
| `GuiFallback` | `true` | Without `Drawing`, draws with frames instead. `false` to draw nothing. |
| `FlagPrefix` | `'ESP'` | Start of the controls' flag names. `''` to not save them with configs. |

### Colours

Each part of a target (box, corners, chams, skeleton, tracer, text) takes the first of these that applies:

1. `ColourFunction`, if it returns a `Color3`
2. The `Colour` given to `ESP:Add`
3. The player's team colour, when `TeamColours` is on
4. `TeamColour` for teammates
5. The part's own colour (`BoxColour`, `ChamsColour` and so on)
6. `Colour`

The first four colour the whole target, so team colours still read at a glance.

`ColourFunction` is where game-specific rules go. It receives the `Player` (or the model, for targets you added). Return `nil` to fall through to the rules below it.

```lua
ESP:Set('ColourFunction', function(Target)
	if Target:IsA('Player') and Target:GetAttribute('Role') == 'Boss' then
		return Color3.fromRGB(248, 113, 113)
	end
end)
```

### Methods

| Method | Description |
|---|---|
| `ESP:Set(Option, Value)` | Changes any option above. Built-in controls update to match. |
| `ESP:AddControls(Parent)` | Builds the settings into a tab or section. Returns the controls by option name. |
| `ESP:Add(Target, Info?)` | Adds a player or any model (an NPC, a vehicle). `Info` can have `Name` and `Colour`. Models are removed when they're destroyed. |
| `ESP:Remove(Target)` | Stops drawing a target. |
| `ESP:Destroy()` | Removes every drawing and disconnects everything. An ESP with a `Parent` is destroyed with its window; one without is yours to destroy. |
| `ESP.Controls` | The built-in controls by option name (`ESP.Controls.Skeleton`, `ESP.Controls.Preview`). |

```lua
ESP:Add(workspace.Boss, { Name = 'Boss', Colour = Color3.fromRGB(251, 191, 36) })
```

Targets are hidden while they're dead, off screen or beyond `MaxDistance`; chams stay while any of the body is on screen. Highlights don't draw inside viewports, so the [preview](#esppreview) tints its avatar in the chams colour instead, and shows `Config.ESPPreview.HeldItem` as its held item. `UI.Drawing` is the Drawing library the ESP uses; set it before `UI:CreateESP` to use a different one. `UI:GuiDrawing(Parent)` returns the frame-based stand-in that the preview and the fallback use.

---

## Configuration

All tunable values live in the `Config` table at the top of the module. You can edit them there or through `UI.Config` before calling `UI:Create`:

```lua
local UI = require(ReplicatedStorage.Graphite)

UI.Config.ToggleKey = Enum.KeyCode.Insert
UI.Config.CommandBar.Enabled = false
UI.Config.Stats.Enabled = false
UI.Config.Settings.Folder = 'MyGame'

local Window = UI:Create({ Name = 'My Game' })
```

| Key | Default | Description |
|---|---|---|
| `PrintVersion` | `true` | Prints `UI.Version` to the output the first time a window is made. |
| `IconsUrl` | this repo's `icons` file | Where a loadstring copy downloads its icon list. |
| `IconsCache` | `'Icons.json'` | File (inside `Settings.Folder`) that keeps the icons in use. |
| `ToggleKey` | `RightShift` | Default key to show and hide the window. |
| `WindowSize` | `UDim2.fromScale(0.4, 0.5)` | Window size, in screen scale, before `SizeScale`. |
| `RememberPosition` | `true` | The window reopens where it was last dragged. |
| `RememberTab` | `true` | The window reopens on the tab that was open last. |
| `TabLocation` | `'Side'` | Default for `UI:Create`'s `TabLocation`: `'Side'` or `'Top'`. |
| `TopTabs` | | `Height` (strip height, as a share of the window), `ContentWidth` (page width), `ShowProfile`, `Centred` |
| `SizeScale` | `0.8` | Size of the whole UI at 100% scale. Studio's small viewport makes the UI look smaller than it is in game, so check sizes in a real game. |
| `TextScale` | `1` | Multiplies all text sizes. |
| `TweenTime` | `0.18` | Length of UI animations. |
| `LoadingScreen` | `true` | |
| `LoadingTime` | `1.6` | |
| `NotificationDuration` | `5` | |
| `MaxNotifications` | `4` | |
| `DropdownMaxVisible` | `6` | Rows shown before a dropdown scrolls. |
| `DropdownSearchAfter` | `8` | Lists longer than this get a search box. |
| `SecondaryText` | | Size of the grey description text. |
| `Tooltip` | | `Enabled`, `Delay`, `TextHeight`, `MaxWidth` |
| `Search` | | Top-bar search: `Enabled`, `MaxResults`, sizes |
| `Locked` | | `Dim`, `Message`, `NoticeTime` |
| `Reset` | | `Enabled` (the reset icon), `Icon` |
| `Gamepad` | | `Enabled`, `ToggleKey`, `BackKey`, `ResetKey`, `PreviousTab`, `NextTab`, repeat timing, slider and colour step sizes, `StickDeadzone`, `Outline` |
| `CommandBar` | | `Enabled`, `Key`, `Position`, `CloseAfterRunning`, `MaxSuggestions`, `HistorySize`, `BuiltInCommands` |
| `Console` | | `OpenOnRun`, `MaxEntries` |
| `MobileButton` | | `Enabled`, `Show` (`'Auto'` or `'Always'`), size and drag settings |
| `ESPPreview` | | Panel size, camera, lighting, `Rig`, `RigColour`, `RigAngle`, `Health` (the preview rig's health), `HeldItem` (the preview rig's held item text) |
| `ESP` | | Defaults for `UI:CreateESP`. See [ESP](#esp). |
| `ESPControls` | | Section names, `Preview`, `TeamSettings` (`'Auto'` shows them only while the game has teams, or `'Always'`), slider ranges and the fallback gui's `GuiDisplayOrder` |
| `Stats` | | `Enabled`, `Position`, `UpdateRate`, `GoodPing`, `OkPing`, `Region` |
| `PlayerList` | | `ShowSelf`, `Spectate`, `SelfTag`, `EmptyText`, `Search`, `SearchAspect`, `NoResultsText` |
| `ReorderList` | | `Numbered`, `Arrows`, `NewItems`, `EmptyText` (defaults for every reorder list) |
| `Sections` | | `Collapsible` (default for every section), `RememberFolded` |
| `Settings` | | `Enabled`, `Folder`, default theme, scale, transparency and background values |
| `Plexus` | | The animated background: `WindowArea` (`'Pages'`, `'Sidebar'` or `false`), `WindowOpacity`, mesh and motion values |

The default colours are in `UI.Theme`.

---

## Icons

Tab icons and other icons use [Lucide](https://lucide.dev/icons) names, for example `'home'`, `'settings'`, `'swords'`, `'eye'` or `'user'`. You can also pass any `rbxassetid://` image. An unknown name prints a warning and shows no icon.

---

## Errors and cleanup

- Callbacks run in a protected call. If one errors, Graphite shows an error notification with the element's name, and the UI keeps working.
- Every connection is tracked. `Window:Destroy()` disconnects everything, stops the background animation and removes the GUI.
- The animated background pauses while the window is hidden or minimised. It respects Roblox's Reduced Motion setting.

---

## License

Released under the [MIT License](LICENSE).
