This page documents the nodes contained within AraVox. If you are looking for examples on how to use them, check out the [usage example page](https://github.com/aravikusu/AraVox/wiki/Node-usage-examples).

## AraVoxController
extends: Control
- Signals: `script_generation_finished(script: Array[String)`
- Exported Props: `dialogue_file`, `dialogue_data`, `shorthands_override`
- Functions: `generate`

### `dialogue_file`
The actual script file itself. It only accepts `.txt`.

### `dialogue_data`
This is the array of values you want to supply to your script. For more info, see: [AraVox Concepts](https://github.com/aravikusu/AraVox/wiki/AraVox-Concepts#data).

### `shorthands_override`
If you do not wish to have your `aravox_shorthands.tres` in your folder root, specify the folder you want here.

Example:
```
assets/dialogue
```

Again, see [AraVox Concepts](https://github.com/aravikusu/AraVox/wiki/AraVox-Concepts#shorthands) for more information regarding shorthands.

---
AraVoxController's main purpose is to handle one specific script and the data specific to it. So you simply attach a AraVoxController to i.e, an NPC, or an object that should have dialogue.

## AraVox.gd
- Functions: `generate(script: String, data: Array = [], shorthand_override: String = "") -> AraVoxScript`

This is the autoloaded script that contains all the AraVox Script generation logic. There are more functions, but the only one of real interest is `generate` as it uses all the other functions to generate your script.

## AraVoxScript
The resource which AraVox creates upon generating your script.

```gdscript
var _script: Array[String]
var choices: Array[AraVoxChoice]
var actions: Array[AraVoxAction]
```
## AraVoxChoice
The resources which contains all the related data for a given choice.
```gdscript
## The choices the player interacts with.
var options: Array[String] = []
## An Array that contains an Array of strings...
## Godot doesn't have support for this typing.
var branches: Array
## The line where this choice actually appears on.
var appears_on: int = 0
## If it appears inside of an existing branch, this will be anything but -1.
var appears_in_branch: int = -1
```

## AraVoxAction
```gdscript
## The actual function this action calls.
var function: Callable
## The function's properties, supplied by the script.
var func_props: Array[String]
## The line that will trigger this action.
var fired_after: int
## To let you know that we have in fact fired it already.
var fired: bool = false

func call_action() -> void:
```

# Internal Resources
The resources listed below are used internally by AraVox, and while you can use them AraVox itself doesn't include any of them in the generated AraVoxScript.

## AraVoxBranch
The Resource AraVox makes use of to figure out how to properly build your branches you include in your choices.
```gdscript
## The actual text in this branch.
var branch: Array[String]
## If the branch has any choices in it, they go here.
var choices: Array[AraVoxChoice]
```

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