AraVox can be used by only using the autoloaded script - but there are two nodes that are meant to speed things up a bit.

## AraVoxController
- Signals: `script_generation_finished(script: Array[String)`
- Props: `dialogue_file`, `dialogue_data`, `shorthands_override`
- Functions: `generate`

### `dialogue_file`
The actual script file itself. It only accepts `.txt` and `.ara`.

### `dialogue_data`
This is the array of values you want to supply to your script.For more info, see: [AraVox Concepts](https://github.com/aravikusu/AraVox/wiki/AraVox-Concepts#data).

### `shorthands_override`
If you do not wish to have your `aravox_shorthands.tres` in your folder root, specify the folder you want here.

Example:
```
/assets/dialogue/
```

Again, see [AraVox Concepts](https://github.com/aravikusu/AraVox/wiki/AraVox-Concepts#shorthands) for more information regarding shorthands.
## AraVoxLabel

TODO

## Usage example
TODO

## AraVox.gd
- Functions: `generate(script: String, data: Array = [], shorthand_override: String = "") -> Array[String]`

This is the autoloaded script. As mentioned above, you can simply call its `generate` function directly instead of using the controller and label combo. You just supply the necessary variables yourself instead of letting the controller node do it.