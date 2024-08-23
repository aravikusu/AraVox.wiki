This pages talks a bit more in detail about recurring concepts in AraVox.

## Data
Data in AraVox is, simply put, an Array that contains values that you want the current script to utilize. They can be more or less anything - but keep in mind that AraVox will cast the values into Strings.

If I have supplied the following Array with my script: `[15, "bananas", 13.5]` you will be able to access them in the script by writing `$0`, `$1`, `$2`. You are essentially just pointing at the indexes of the data Array.

## Shorthands
A shorthand is defined as: 
```
a method of writing rapidly by substituting characters, abbreviations, or symbols for letters, sounds, words, or phrases
```

This is also true in AraVox. However, in order to use Shorthands you must first set them up so AraVox knows that they exist.

AraVox contains a custom resource called `AraVoxConfig`. It's a resource that contains two properties, one of which is called `shorthands`, which is a Dictionary. Since Godot does not allow typed Dictionaries it will allow any value, but AraVox will cast them as Strings.

If I were to add an entry to my shorthands resource with the key `%currency` and the value `souls` AraVox will replace any written instances of "%currency" with "souls".

Note that shorthands can be anything - they don't need to have a prefix. But I would recommend a prefix just to make them stand out in your dialogue scripts.

AraVox will look for a `aravox_config.tres` in your folder root. You can override this, however; see the [node reference](https://github.com/aravikusu/AraVox/wiki/Node-reference) for more.

## Actions
To put it in simple terms, an Action is a function call to an actual function you have written in one of your script files. Specifically, the functions in the Resource you have connected to the `AraVoxConfig`'s `action` property. This is a powerful Mustache that lets you effectively do whatever you want - be it show visual effects at certain moments, giving the player something, starting a battle, saving the game, etc. As long as you connect everything correctly you can make any function you want.

In order to get started with Actions, you must first create a script that extends Resource. You add your functions here, which much all follow this layout:

```gdscript
func your_func_here(props: String[Array]) -> void
...
```
You then create a .tres file of this Resource, and connect it to the `actions` on your `aravox_config.tres`. You can then start calling these functions in your actual AraVox script, like this:

```handlebars
{{#action your_func_here, Hello there}}
```
The first prop is **_always_** the action name. Any prop that follows will be used as a prop to your function.
AraVox will then parse your action Mustache into an AraVoxAction, which is returned in the `AraVoxScript`'s `actions` prop.

Note that AraVox has quite a few fail-safes in place regarding Actions:
- You must have an AraVoxConfig set up.
- You must have a Resource connected to the config's `actions` prop.
- If it can't find the function you're trying to call in the connected Resource, it will also throw an error.

It is, however, up to your own discretion to send in the data that you expect to your functions.

You can read more about how the AraVoxAction looks in the [node reference](https://github.com/aravikusu/AraVox/wiki/Node-reference). It's also recommended to look through the example as it has an action connected.

## Choices and branches
Choices and branching dialogue trees are important in order to create fun and dynamic dialogue for your game. And as such, AraVox has support for it.

Since I don't want you to jump between pages, let's use this script example:

```handlebars
Annoying Man: I have come to talk about your cars extended warranty.
{{#choice Fine, Go away}}
{{#branch}}
Aravix: Ugh, fine. What is it?
...
{{/branch}}
{{#branch}}
Aravix: No. Go away.
...
{{/branch}}
{{/choice}}
```

AraVox removes choices and branches from the main script, and returns them as part of the `choices` prop on the AraVoxScript resource.

Every AraVoxChoice in the `choices` array is a single `{{#choice}}` mustache from the script. The `appears_on` prop is the line of text that this choice appears on, according to the script. `appears_in_branch` is pretty self-explanatory: it indicates if it *appears in a branch*.
Since a choice can have many branching paths, and some of them might have more choices within them, this is specifically here to make sure that you can easily control when to show your choices. By default it's -1, which means it isn't part of a branch at all.

How you use these are up to you, but you can always check the included example for ideas. You can read more about the example [here](https://github.com/aravikusu/AraVox/wiki/More-regarding-the-example).

Do remember to look at the [node reference](https://github.com/aravikusu/AraVox/wiki/Node-reference) (or check the code itself) if this isn't making sense.