This pages talks a bit more in detail about recurring concepts in AraVox.

## Data ($)
Data in AraVox is a Dictionary that contains values that you want the current script to utilize. They can be more or less anything - but keep in mind that AraVox will cast the values into Strings.

As an example, if my `dialogue_data` dictionary looks like this:
```json
{
    "power_level": 1337,
    "vaporwave_mode": true
}
```
...I would then simply access them in the script by writing `$power_level`, `$vaporwave_mode`.

Example when using data as a normal dialogue component:
```handlebars
[Aravix] I'll have you know that my levels of nostalgia right now are {{$nostalgia_level}}.
[Nappa] That's not quite over 9000.
```

Example when using data as a function parameter:

```handlebars
{{#if $vaporwave_mode}}
[Aravix] I have a sudden urge to blast old music at 25% speed with heavy distortion...
{{/if}}
``` 

If I have supplied the following Array with my script: `[15, "bananas", 13.5]` you will be able to access them in the script by writing `$0`, `$1`, `$2`. You are essentially just pointing at the indexes of the data Array.

## Shorthands (%)
A shorthand is defined as: 
```
a method of writing rapidly by substituting characters, abbreviations, or symbols for letters, sounds, words, or phrases
```

This is also true in AraVox. However, in order to use Shorthands you must first set them up so AraVox knows that they exist.

AraVox contains a custom resource called `AraVoxConfig`. It's a resource that currently only contains one parameter, which is called `shorthands`, and it is a Dictionary.

If I were to add an entry to my shorthands resource with the key `currency` and the value `souls`, you can then call that shorthand in your script.

```handlebars
You picked up 500 {{%currency}}!
```

A shorthand is always prefixed by %. The shorthand will simply be replaced with whichever value you put in.

AraVox will look for a `aravox_config.tres` in your folder root. You can override this, however; see the [node reference](https://github.com/aravikusu/AraVox/wiki/Node-reference) for more.

## Actions
To put it in simple terms, an Action is a function call. That means that you can register a function, let's say "camera_shake", into AraVox, and then make use of an Action to call this function in your script.

Registering an action in AraVox is easy. Example below:

```gdscript
...
func camera_shake(props: String[Array]) -> void
    #cool camera shake code
    var intensity: float = float(props[0])

func _ready() -> void:
    AraVox.register_action("camera_shake", Callable(camera_shake)
...
```

To some that might be obvious, but I'll still explain: You simply create a function. AraVox has a built-in function called register_action. It looks like:

```gdscript
func register_action(name: String, action: Callable) -> void:
```

Simply send in the name you want to use in your scripts, and then a Callable with the function itself. AraVox will then store it, and if they see you call an action with that name in your script, you'll be alerted when it's time to fire it.

An Action function's signature looks like:
```gdscript
func action_function(props: Array[String]) -> void:
```

And, finally, to actually call an Action in AraVox, just write it like so:

```handlebars
{{#action camera_shake, 1.5, 0.5, 1.0}}
```
I registered the Action as "camera_shake", so I simply call that, then comma separated values for each prop I want bundled with into the function itself.

And that's all there is to it.

You can read more about how the Action looks in the [node reference](https://github.com/aravikusu/AraVox/wiki/Node-reference).

## Choices and branches
Choices and branching dialogue trees are important in order to create fun and dynamic dialogue for your game. And as such, AraVox has support for it.

Since I don't want you to jump between pages, let's use this script example:

```handlebars
[Annoying Man] I have come to talk about your cars extended warranty.
{{#choice Fine, Go away}}
{{#branch}}
[Aravix] Ugh, fine. What is it?
...
{{/branch}}
{{#branch}}
[Aravix] No. Go away.
...
{{/branch}}
{{/choice}}
```

You don't need a choice for every branch, as the implementation is entirely up to you. When it's time to make a choice in the script, AraVoxCursor will signal you and give you your choices. After that it expects you to call the `choice()` function on AraVoxCursor with the index of the choice you made.

Meaning, if you have 5 choices but only 3 branches, as long as you know where you want them to go, the amount of branches doesn't matter.

---

How you use these are up to you, but you can always check the included example for ideas. You can read more about the example [here](https://github.com/aravikusu/AraVox/wiki/More-regarding-the-example).

Do remember to look at the [node reference](https://github.com/aravikusu/AraVox/wiki/Node-reference) (or check the code itself) if this isn't making sense.