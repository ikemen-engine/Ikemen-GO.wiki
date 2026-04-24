# <a name="modules">External modules</a>

External Lua scripts (let's call them *modules*) are meant to implement features coded in Lua without directly modifying scripts distributed with the engine.

Default Lua scripts are available in `external/script`. Since these scripts are regularly updated and expanded between versions, changes made directly to them may not be forward compatible with future engine releases. For this reason, editing default scripts directly is usually not recommended unless you intentionally maintain your own branch of the engine scripts.

There are 3 ways to load external modules. Modules are loaded after all default scripts, in the following order:

1. Any file with `.lua` extension placed in `external/mods` will be loaded automatically, in alphabetical order.
2. Paths to Lua files can be added through `Common.Modules` in config.
3. A screenpack can load its own Lua file from `[Files]` via `module = path_to_lua_file`.

A module directory can also contain a `+system.def` file. If present, it will be appended to the main `system.def`, making it possible to add screenpack definitions from the module itself.

This should only be used for official motif parameters recognized by the engine. For new custom parameters, it is recommended to keep them in a dedicated `.def` or `.json` file and load them through dedicated embedded Lua helper functions. The goal is for modules to stay self-contained and work standalone.

Since external modules are loaded after default scripts, while still having access to everything initialized before them, they are portable and easy to share. They also avoid the problem of engine updates overwriting local edits.

Keep in mind however that modules are not guaranteed to stay forward compatible between stable releases. Functions, tables and script flow may change over time. The more intrusive the module is, the higher the chance that it will stop working after an update.

Because of this, it is usually better to target stable releases instead of trying to keep complex modules in sync with nightly builds.

Whenever possible, prefer hooks over direct overwrites. Hook-based extensions are usually easier to maintain and less likely to break than replacing large parts of default logic.

For reference code, see:
https://github.com/ikemen-engine/modules

This repository contains example external modules that can be used as a reference when structuring your own code, including modules that add new game modes and team mode features.

# <a name="modules_hook">Hook system</a>

The hook system lets external modules attach code to selected points in default Lua scripts without editing those scripts directly.

It is the preferred way to extend built-in scripts. Hooks do not guarantee forward compatibility, but they are usually safer and easier to maintain than directly overwriting engine functions or tables.

Hook lists are identified by string names. Some lists are provided by default by the engine, but modules can also define and use their own custom lists.

## <a name="hook_notes">General notes</a>

Hook execution order should be treated as undefined.

Hooks are stored in a Lua table and iterated with `pairs()`, so modules should not rely on one hook running before another unless they handle that explicitly on their own.

`hook.runFirst()` should be used only with hooks that are designed to act as overrides. Returning `nil` means "not handled", while any non-`nil` value stops further processing and is returned to the caller.

More hook entry points may be added in future.

If your external module needs access to a place that is not currently hookable, it is better to request a new hook than to patch default scripts directly.

Hooks are the preferred extension point. Direct overwrites should be treated as a fallback for cases where no suitable hook exists.

## <a name="hook_functions">Functions</a>

### `hook.add`

> Format: `hook.add(list, name, func)`  
>  
> Required arguments:  
> `list` = string Hook list name.  
> `name` = string Unique entry name within this list.  
> `func` = function Function to register.  
>  
> Return: none  

Adds a function to a hook list.

If another function with the same name already exists in the same list, it is replaced.

```lua
hook.add("main.f_default", "mymodule_defaults", function()
	main.myflag = true
end)
````

### `hook.run`

> Format: `hook.run(list, ...)`  
>  
> Required arguments:  
> `list` = string Hook list name.  
> `...` = any Extra arguments forwarded to every function in the list.  
>  
> Return: none  

Runs all functions registered in a given hook list.

If the list does not exist or is empty, nothing happens.

```lua
hook.add("main.f_default", "mod_a", function()
	print("A")
end)

hook.add("main.f_default", "mod_b", function()
	print("B")
end)
```

When `main.f_default` hook is executed, both functions are called.

### `hook.runFirst`

> Format: `hook.runFirst(list, ...)`  
>  
> Required arguments:  
> `list` = string Hook list name.  
> `...` = any Extra arguments forwarded to every function in the list.  
>  
> Return: any Returns the first non-`nil` value produced by a hook. Returns `nil` if nothing handled the call.  

Runs functions from a hook list until one of them returns a non-`nil` value.

This is meant for override-style entry points.

```lua
hook.add("start.f_selectMode.luaPath", "my_path", function(path)
	if gameMode() == "arcade" then
		return "external/mods/my_module/arcade.lua"
	end
end)
```

If this function returns a path, later hooks in the same list are not called.

### `hook.stop`

> Format: `hook.stop(list, name)`  
>  
> Required arguments:  
>  
> `list` = string Hook list name.  
> `name` = string Registered hook name.  
> Return: none  

Removes a hook from a list.

```lua
hook.stop("main.f_default", "mymodule_defaults")
```

Below is the list of hook entry points currently exposed by default scripts.

## <a name="hook_list_general">General hooks</a>

### `launchFight`

> Format: `hook.add("launchFight", name, func)`  
>  
> Callback arguments:  
> `common` = table Temporary Common lists for this match.  
> `t` = table Resolved `launchFight()` data.  
> `data` = table Original argument table passed to `launchFight()`.  

Called right before `start.f_selectLoading()` / `loadStart()`.

This hook can modify `common` in place. It is the correct place to append per-match `Common.*` entries from Lua.

```lua
hook.add("launchFight", "my_common_lua", function(common)
	common.lua = common.lua or {}
	table.insert(common.lua, "external/mods/my_module/common.lua")
end)
```

### `loop`

> Format: `hook.add("loop", name, func)`  
>  
> Callback arguments: none  

Called at the start of `global.lua` `loop()`.

### `loop#[gamemode]`

> Format: `hook.add("loop#[gamemode]", name, func)`  
>  
> Callback arguments: none  

Called at the start of `global.lua` `loop()`, but limited to the current game mode.

Replace `[gamemode]` with the actual mode name.

```lua
hook.add("loop#arcade", "my_arcade_logic", function()
	-- code executed only in arcade mode
end)
```

## <a name="hook_list_main">Main script hooks</a>

### `main.f_commandLine`

> Format: `hook.add("main.f_commandLine", name, func)`  
>  
> Callback arguments:  
> `t` = table Parsed quick-vs player entries.  
> `flags` = table Raw command line flags.  
> `t_teamMode` = table Team mode values for both sides.  
> `t_numChars` = table Team sizes for both sides.  
> `t_matchWins` = table Match win settings.  
> `t_params` = table Extra `loadStart()` params that will be appended later.  

Called during command line quick-vs setup, before loading starts.

### `main.f_commandLine.player`

> Format: `hook.add("main.f_commandLine.player", name, func)`  
>  
> Callback arguments:  
> `entry` = table Current parsed player entry.  
> `flags` = table Raw command line flags.  
> `num` = int Player number from `-pN`.  
> `player` = int Team side (`1` or `2`).  

Called once for every parsed `-pN` quick-vs entry.

Useful for custom command line parameters.

### `main.f_default`

> Format: `hook.add("main.f_default", name, func)`  
>  
> Callback arguments: none  

Called after base mode defaults are initialized.

### `main.t_itemname`

> Format: `hook.add("main.t_itemname", name, func)`  
>  
> Callback arguments:  
> `t` = table Current menu table.  
> `item` = int Selected item index.  

Called from mode handlers after default mode setup.

Useful for enabling or disabling extra mode-specific behavior from an external module.

### `main.menu.loop`

> Format: `hook.add("main.menu.loop", name, func)`  
>  
> Callback arguments: none  

Called at the start of the shared main menu loop.

### `menu.menu.loop`

> Format: `hook.add("menu.menu.loop", name, func)`  
>  
> Callback arguments: none  

Called at the start of submenu loops in `menu.lua`.

### `options.menu.loop`

> Format: `hook.add("options.menu.loop", name, func)`  
>  
> Callback arguments: none  

Called at the start of submenu loops in `options.lua`.

### `options.default`

> Format: `hook.add("options.default", name, func)`  
>  
> Callback arguments: none  

Called after restoring default option values.

Useful for resetting module-owned config values.

### `options.save`

> Format: `hook.add("options.save", name, func)`  
>  
> Callback arguments:  
> `reload` = bool Whether saving this options change will reload the engine.  

Called from `options.f_saveCfg()` after the main config file is saved and before any reload is triggered.

Useful for external modules that keep their own config files and should save them only when the user chooses to save settings from the Options menu.

## <a name="hook_list_select">Character / select.def hooks</a>

### `main.f_addChar.files`

> Format: `hook.add("main.f_addChar.files", name, func)`  
>  
> Callback arguments:  
> `char` = table Character data table being appended to `main.t_selChars`.  

Called after default file path resolution for a newly added playable character.

Useful for resolving custom file fields.

### `main.selectDef.options`

> Format: `hook.add("main.selectDef.options", name, func)`  
>  
> Callback arguments:  
> `t_selOptions` = table Parsed select.def options table.  
> `lineCase` = string Lowercased version of the parsed line.  

Called for each `[Options]` line in `select.def`.

Useful for parsing custom module parameters.

### `main.selectDef.defaults`

> Format: `hook.add("main.selectDef.defaults", name, func)`  
>  
> Callback arguments:  
> `t_selOptions` = table Parsed select.def options table.  

Called after default select.def option values are assigned.

Useful for injecting fallback values when custom options are missing.

## <a name="hook_list_select">Select screen / team menu hooks</a>

### `start.f_selectScreen`

> Format: `hook.add("start.f_selectScreen", name, func)`  
>  
> Callback arguments: none  

Called during the select screen loop.

### `start.f_selectVersus`

> Format: `hook.add("start.f_selectVersus", name, func)`  
>  
> Callback arguments: none  

Called during the versus screen loop.

### `start.f_selectReset`

> Format: `hook.add("start.f_selectReset", name, func)`  
>  
> Callback arguments: none  

Called near the end of `start.f_selectReset()`.

### `start.f_selectReset.side`

> Format: `hook.add("start.f_selectReset.side", name, func)`  
>
> Callback arguments:  
> `side` = int Team side (`1` or `2`).  
> `hardReset` = bool Whether this is a full reset.  
> `preserveProgress` = bool Whether mode progress is preserved.  
> `state` = table `start.p[side]` table for this side.  

Called once for each side during `start.f_selectReset()`.

Use this to reset module-owned side state.

### `start.f_selectChallenger.resume`

> Format: `hook.add("start.f_selectChallenger.resume", name, func)`  
>  
> Callback arguments:  
> `resume` = table Resume snapshot that will be restored.  
> `winnerSide` = int Winning side from challenger match.  
> `challengerState` = table Challenger select state snapshot.  

Lets modules preserve additional winner-side state when a challenger interrupts arcade flow and control returns to the resumed run.

### `start.f_selectMode.luaPath`

> Format: `hook.add("start.f_selectMode.luaPath", name, func)`  
>  
> Callback arguments:  
> `path` = string Current Lua path.  
>  
> Return: string or `nil`  

Called through `hook.runFirst()`.

Return a non-`nil` string to override the mode Lua path.

### `start.selectScreen.teamMenu`

> Format: `hook.add("start.selectScreen.teamMenu", name, func)`  
>  
> Callback arguments:  
> `side` = int Team side (`1` or `2`).  
> `list` = table Team menu items for this side.  
> `params` = table Resolved team menu item names.  
> `itemname_order` = table Resolved item render order.  

Called while building the team menu.

Use this to append custom team mode entries.

### `start.f_teamMenu.input`

> Format: `hook.add("start.f_teamMenu.input", name, func)`  
>  
> Callback arguments:  
> `side` = int Team side (`1` or `2`).  
> `t` = table Team menu items.  
> `t_cmd` = table Command owners for this menu.  
>  
> Return: any non-`nil` value if input was handled  

Called through `hook.runFirst()`.

Use it for custom left/right value handling on new team menu items.

### `start.f_teamMenu.drawItemValue`

> Format: `hook.add("start.f_teamMenu.drawItemValue", name, func)`  
>  
> Callback arguments:  
> `side` = int Team side (`1` or `2`).  
> `t` = table Team menu items.  
> `i` = int Current item index.  
> `x` = number Item draw X offset.  
> `y` = number Item draw Y offset.  
> `valueCfg` = table Team menu value config.  
>  
> Return: any non-`nil` value if drawing was handled  

Called through `hook.runFirst()`.

Use it to draw icons or custom values for module-defined team menu entries.

### `start.f_teamMenu.confirm`

> Format: `hook.add("start.f_teamMenu.confirm", name, func)`  
>  
> Callback arguments:  
> `side` = int Team side (`1` or `2`).  
> `t` = table Team menu items.  
> `t_cmd` = table Command owners for this menu.  
> Return: table or `nil`  

Called through `hook.runFirst()`.

Return a table to override default confirmation logic.

Recognized fields are copied into `start.p[side]`. In practice this is usually used for values such as `teamMode`, `numChars`, or module-specific flags.

```lua
hook.add("start.f_teamMenu.confirm", "my_mode", function(side, t, t_cmd)
	local cur = t[start.p[side].teamMenu]
	if cur == nil or cur.itemname ~= "mymode" then
		return nil
	end
	return {
		teamMode = cur.mode,
		numChars = 2,
		mymode = true,
	}
end)
```

## <a name="hook_list_loading">Selection / loading hooks</a>

### `start.f_selectMenu.selected`

> Format: `hook.add("start.f_selectMenu.selected", name, func)`  
>  
> Callback arguments:  
> `side` = int Team side (`1` or `2`).  
> `member` = int Team member slot.  
> `entry` = table Newly selected member entry.  
> `state` = table `start.p[side]`.  
> `player` = int Controlling player number.  

Called after a character is confirmed on the select screen.

### `start.launchFight.selected`

> Format: `hook.add("start.launchFight.selected", name, func)`  
>  
> Callback arguments:  
> `side` = int Team side (`1` or `2`).  
> `member` = int Team member slot.  
> `entry` = table Newly inserted member entry.  
> `state` = table `start.p[side]`.  
> `t` = table Resolved `launchFight()` data.  

Called after a character is inserted directly through `launchFight()`.

### `start.f_selectLoading.member`

> Format: `hook.add("start.f_selectLoading.member", name, func)`  
>  
> Callback arguments:  
> `v` = table Per-member loading table.  

Called for every selected fighter before `loadStart()` params are built.

This is the main hook for pre-match member setup. It can be used to assign maps, life overrides, attack data, module flags and other startup values.

```lua
hook.add("start.f_selectLoading.member", "my_maps", function(v)
	v.maps = v.maps or {}
	v.maps.myflag = 1
	v.maps.bonuslife = 250
end)
```

This produces `loadStart()` params like `p1.1.map.myflag=1`.

### `start.f_lifeRecovery`

> Format: `hook.add("start.f_lifeRecovery", name, func)`  
>  
> Callback arguments:  
> `lifeMax` = number Fighter max life.  
> `fighter` = table Fighter stats/state table from match results.  
> Return: number or `nil`  

Called through `hook.runFirst()`.

Return a value to override the default between-match life recovery formula.

Return `nil` to keep default behavior.

## <a name="hook_list_challenger">Post-match screen hooks</a>

### `game.result_init`

> Format: `hook.add("game.result_init", name, func)`  
>  
> Callback arguments: none  

Called on the first frame of the win / results screen.

### `game.result`

> Format: `hook.add("game.result", name, func)`  
>  
> Callback arguments: none  

Called from the second frame onward on the win / results screen.

### `game.victory_init`

> Format: `hook.add("game.victory_init", name, func)`  
>  
> Callback arguments: none  

Called on the first frame of the victory screen.

### `game.victory`

> Format: `hook.add("game.victory", name, func)`  
>  
> Callback arguments: none  

Called from the second frame onward on the victory screen.

### `game.continue_init`

> Format: `hook.add("game.continue_init", name, func)`  
>  
> Callback arguments: none  

Called on the first frame of the continue screen.

### `game.continue`

> Format: `hook.add("game.continue", name, func)`  
>  
> Callback arguments: none  

Called from the second frame onward on the continue screen.

### `game.hiscore_init`

> Format: `hook.add("game.hiscore_init", name, func)`  
>  
> Callback arguments: none  

Called on the first frame of the hiscore screen.

### `game.hiscore`

> Format: `hook.add("game.hiscore", name, func)`  
>  
> Callback arguments: none  

Called from the second frame onward on the hiscore screen.

### `game.challenger_init`

> Format: `hook.add("game.challenger_init", name, func)`  
>  
> Callback arguments: none  

Called on the first frame of the challenger screen.

### `game.challenger`

> Format: `hook.add("game.challenger", name, func)`  
>  
> Callback arguments: none  

Called from the second frame onward on the challenger screen.
