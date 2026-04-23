This page documents the nodes (and classes, and resources) contained within AraVox. If you are looking for examples on how to use them, check out the [usage example page](https://github.com/aravikusu/AraVox/wiki/Node-usage-examples).

# AraVoxCursor
extends: Node

## Signals
### `on_line(line: AraVox.Line)`
This signal is fired whenever you have a new line of text to display.

### `on_choice(choice: AraVox.Choice)`
This signal is fired when there's a choice to make. It gives you the choices so you can display them in your UI.
In order to continue the script after using it you are expected to call the `choose()` function.

### `on_action(action: AraVox.Action)`
This signal is fired when there's an Action to call. It'll give you the action so you can fire it at your discretion.

### `on_end`
This signal is fired when the script is done. That's all, folks!

## Exported props
### `dialogue_file: String`
The actual script file itself. It only accepts `.avx`.

### `dialogue_data: Dictionary`
This is the dictionary of values you want to supply to your script. For more info, see: [AraVox Concepts](https://github.com/aravikusu/AraVox/wiki/AraVox-Concepts#data).

### `config_override: String`
If you do not wish to have your `aravox_config.tres` in your folder root, specify the folder you want here.

Example:
```
assets/dialogue
```

The config currently only handles shorthands. Eee [AraVox Concepts](https://github.com/aravikusu/AraVox/wiki/AraVox-Concepts#shorthands) for more information regarding those.

## Functions
### `generate() -> void`
Generates the script provided in `dialogue_file` and sets it up so you can start your dialogue.

### `advance() -> void`
The main backbone of AraVoxCursor. It scans the next line in your current block, and then signals what you should do next.

### `choose(index: int) -> void`
The function that is expected to be called when you're making a choice. You send in the index, and it then picks that branch, adds it to the AraVoxCursor's internal script blocks and continues the dialogue from that point forward.

### `save_state() -> Dictionary:`
When called it returns a Dictionary that might look like this:

```json
{
    "blocks: [{ "position":  0, "branch_index": -1}],
    "pending_choice": false
}
```

It more or less just serializes your current position in the script. Idea is to use it to, well, be able to save and then pick back up later.

### `load_state(state: Dictionary) -> void`
You call this function with the Dictionary you got from `save_state`, and it recreates the position you had at the time. Again, idea being to be able to load your game.

While many games don't really let you save mid-dialogue or cutscene, some do, especially visual novels.
---

# AraVox.gd (Autoload)
This is the autoloaded script that contains all the AraVox Script generation logic. It's the backbone of AraVox, essentially.

## Functions
There are a decent amount, but you'll only really interact with two.
### `generate(script: String, data: Dictionary = {}, config_array: String = "res://aravox_config.tres") -> Array`
The function that takes your script and spits back out an array with... everything. It's an untyped Array since it contains a mishmash of AraVox.Line, Choice, Action, and Conditional. AraVoxCursor later parses these.

### register_action(name: String, function: Callable) -> void:
Registers an action for use with AraVox. Has to be called before you generate as otherwise invalid actions will assert fail.

## Classes
```gdscript
class Line:
	## The... speaker, of the line, as it were.
	var speaker: String = ""
	## The text line itself.
	var line: String = ""

class Choice:
	## The options the player interacts with.
	var options: Array[String] = []
	## Each element is an Array of (AraVoxLine | AraVoxChoice | AraVoxAction).
	var branches: Array = []

class Conditional:
	## Raw condition tokens e.g. ["$gold", "==", "5"]
	var condition_vars: Array[String] = []
	var if_block: Array = []
	var else_block: Array = []

class Action:
	## The actual function this action calls.
	var function: Callable
	## The function's properties, supplied by the script.
	var func_props: Array[String] = []
```

The only one of those you won't have to deal with if you use AraVoxCursor is Conditional, as it handles them on its own.

# Internal Resources
The resources listed below are used internally by AraVox.

## AraVoxMustache
How AraVox keeps track of the existing mustaches.
```gdscript
enum MustacheType {
	FUNCTION = 0,
	DATA = 1,
	SHORTHAND = 2,
	NONE = 99
}

## The choices the player interacts with.
var type: MustacheType = MustacheType.NONE
## The name of the Mustache. The name of the "function", essentially.
var name: String = ""
## All of the "variables" specified inside of the Mustache.
var vars: Array[String] = []
## The full, majestic 'stache in its entirety.
var full_stache: String = ""
```

The only other one at the moment is `AvxFile` which is exclusively used by the importer part of the plugin to properly handle and let you see .avx files in the Godot Editor.