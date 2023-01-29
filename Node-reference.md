AraVox can be used by only using the autoloaded script - but there are two nodes that are meant to speed things up a bit.

## AraVoxController
- Signals: `script_generation_finished(script: Array[String)`
- Props: `dialogue_file`, `dialogue_data`, `shorthands_override`
- Functions: `generate`

## AraVoxLabel

TODO

## Usage example


## AraVox.gd
- Functions: `generate(script: String, data: Array = [], shorthand_override: String = "") -> Array[String]`

This is the autoloaded script. As mentioned above, you can simply call its `generate` function directly instead of using the controller and label combo. You just supply the necessary variables yourself instead of letting the controller node do it.