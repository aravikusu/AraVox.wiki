This page documents the nodes contained within AraVox. If you are looking for examples on how to use them, check out the [usage example page](https://github.com/aravikusu/AraVox/wiki/Node-usage-examples).

## AraVoxController
extends: Control
- Signals: `script_generation_finished(script: Array[String)`
- Exported Props: `dialogue_file`, `dialogue_data`, `shorthands_override`
- Functions: `generate`

### `dialogue_file`
The actual script file itself. It only accepts `.txt` and `.ara`.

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

## AraVoxTextbox
extends: MarginContainer

---
AraVoxTextbox is meant to be a wrapper for your "dialogue UI"; it both displays and handles input for your text. The idea being that it acts as your main "dialogue UI". It contains a couple of exported values so you can make your UI look however you want while AraVoxTextBox handles the logic.

TODO

## AraVox.gd
- Functions: `generate(script: String, data: Array = [], shorthand_override: String = "") -> Array[String]`

This is the autoloaded script that contains all the AraVox Script generation logic. There are more functions, but the only one of real interest is `generate` as it uses all the other functions to generate your script. If you do not want to use the controller and textbox combo and come up with your own implementation, you can just call `AraVox.generate` with the necessary props.