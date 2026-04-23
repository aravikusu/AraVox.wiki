This page previously explained pretty in-depth about how to use AraVox, and what the example did in "more words".
With the release of 2.0 it was made entirely redundant as AraVoxController no longer exists (superseded by AraVoxCursor).

The example has been revamped quite a bit and is now significantly easier to follow, and the example script itself has been improved to offer my guidance.

But I will still talk a bit about it, for the people who would like to have a more thorough description of it.
*This page is intended to be read either as you go through the Example scene, or if you've already gone through it.*

The Example scene, has a _ready() function. It looks like this:

```gdscript
func _ready() -> void:
	AraVox.register_action("food_choice", Callable(food_choice))
	
	cursor.generate()
	cursor.advance()
```

(The `cursor` var is simply an `@onready var cursor: AraVoxCursor = $AraVoxCursor`.)

The _ready() function does three things. It first registers an action called "food_choice" into AraVox. It then later calls the generate() (to generate the script) and later advance() functions on AraVoxCursor to actually kick-start the cursor's guidance.

The cursor, is of course, loaded with the script `example_script.avx` (located in the same folder) in `dialogue_file` and a `config_override` pointing at the example's folder as that is where the `aravox_config.tres` is located.

It also has the following data:

```json
{
    "amount": 1,
    "choice": 0
}
```

The _process() function simply handles inputs for advancing/making choices. 

After that it's all about listening to signals that AraVox sends out:

- Whenever AraVoxCursor sends `on_line`, it uses the AraVox.Line it receives and sets the Speaker into its label, as well as the line's text into the approproate label.
- Whenever it sends `on_choice`, it flips the `choices_are_being_made` boolean and shows the choice box, and allows those inputs. When the user presses `ui_accept`, we confirm the choice, stop making choices, and use the `choose` function on AraVoxCursor to tell it which choice we made. The cursor then figures out what to do next.
- Whenever it sends `on_action`, we simply use the `call_action` on the AraVox.Action. No extra bells and whistles for this example. In the case of this script, it calls `food_choice`, which sets which choice you made in the dialogue_data, which the script will later read.
- And finally, `on_end`, we simply show "SCRIPT END".

And that's that. No need to iterate indexes and keep track of a bunch of arrays anymore. Just listen to the signals, and call it a day.