# Writing Mods

## Example Mods

You can find some example mods in the [scripts](https://github.com/zreezy/chalchiu-coromon/tree/main/scripts) folder.  

A `debug` mod is also included, which will dump all modules loaded by the game into the log.  
This is especially useful when you don't want to unpack the precompiled lua scripts the game uses, as just having information on the game modules is often enough to get started.

## Writing a Mod

Creating a mod is fairly simple.  
All you need to do is create a folder for your mod and place an `init.lua` inside of it.

The `init.lua` **is the only file that is explicitly loaded** by chalchiu.  
You can however use `require` to load any files from the same directory your mod resides in.

You are expected to return a table containing some information about your mod from your `init.lua`.

<table>
<tr>
<td>(Example) init.lua</td>
</tr>
<tr>
<td>

```lua
require("hooks") -- Will load the `hooks.lua` residing in the same directory

return {
  name        = 'Name', -- The name of your mod
  author      = '....', -- Who wrote the mod?
  version     = '....', -- Current version of your mod
  description = '....', -- The description of your mod
}
```

</td>
</tr>
</table>

## Utilities

There are some utilities you can use from within your mod.

### Hooks

Hooks are an essential part of mods, as they allow you to modify modules loaded by the game as well as allowing you to dictate when a certain piece of code is run.

Hooks in chalchiu allow you to intercept lua `require` calls, which allows you to e.g. modify the original table and replace certain game logic with your own.

All you need is the name of a `module` you want to hook. _(To get a list of modules you can use the [debug mod](https://github.com/zreezy/chalchiu-coromon/tree/main/scripts/debug))_

<table>
<tr>
<td>Registering a hook</td>
</tr>
<tr>
<td>

```lua
hooks.add("module.to.hook", function(table)
  -- `table` is the original table that would've been returned

  -- You can now fully alter the table, and e.g. overwrite some function:
  table["max"] = table["min"]
end)
```

</td>
</tr>
</table>

### Detours

The `detour` function allows you place a detour on any lua function and is often used together with [hooks](#hooks).

Detours can be useful for many things, e.g. modifying the players money when a save game is loaded.

<table>
<tr>
<td>Example Detour</td>
</tr>
<tr>
<td>

```lua
hooks.add("classes.localPlayer", function(table)
  detour(table, "getMoney", function(original, self, ...)
    -- `original` refers to the "original" (i.e. non detoured version) of the function
    local originalMoney = original(self, ...)
    return originalMoney * 1000
  end)
end)
```

</td>
</tr>
</table>

### Settings

`settings.define` declares your mod's settings. Values are loaded from `mods/<your mod>/settings.lua` (if it exists),
saved whenever they change, and shown on your mod's settings page in Mod Info.

Supported types: `boolean`, `number` (`min`, `max`, `step`), `choice` (`options`), `key` (a key name, for hotkeys)
and `string` (file only). `label` and `description` are shown in-game.

<table>
<tr>
<td>Defining settings</td>
</tr>
<tr>
<td>

```lua
local config = settings.define({
  { key = "multiplier", label = "XP multiplier", type = "choice", default = 2,
    options = { { value = 1, label = "Off" }, { value = 2, label = "2x" }, { value = 3, label = "3x" } } },
  { key = "sound", label = "Play a sound", type = "boolean", default = true },
  { key = "hotkey", label = "Key: Do the thing", type = "key", default = "numPad5" },
})

print(config.multiplier)      -- current value
config:set("sound", false)    -- validated and saved
config:onChange(function(key, value) end)
```

</td>
</tr>
</table>

### Hotkeys

`hotkeys.add` runs a function when a key is pressed. Pass a function instead of a key name to read the key from your
settings on every press, so rebinding in Mod Info works immediately.

<table>
<tr>
<td>Registering a hotkey</td>
</tr>
<tr>
<td>

```lua
hotkeys.add(function() return config.hotkey end, function()
  print("pressed!")
end, "Do the thing")
```

</td>
</tr>
</table>

### Game reference

[docs/game](Game-Reference) lists every game module, its functions (with parameter names) and settings, plus all globals,
for each supported game version. Run `python tools/gamedocs/gamedocs.py check scripts/coromon --version <version>`
to find references to modules or settings that no longer exist, and `lua5.1 tests/run.lua` to run the offline tests.

Hooks registered for a module the game has already loaded are applied immediately.

### Globals

Every mod is loaded in its own lua environment, thus it does not have write access to the global lua table.  

If you need explicit write access to the global table, you can use the `globals` variable, which refers to the global lua table used by the game.

> Most of the time you will not need this, however this can sometimes be useful, e.g. when you want to require one of the games files.

<table>
<tr>
<td>Simple Demonstration</td>
</tr>
<tr>
<td>

```lua
local not_math = require("math") -- This will fail as it will look for a `math.lua` inside of your mod!
local math = globals.require("math") -- This will load the same math as used by the game
```

</td>
</tr>
</table>
