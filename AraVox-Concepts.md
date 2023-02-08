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

AraVox contains but one custom resource: `AraVoxShorthands`. It's a simple resource that simply contains one property: `shorthands`, which is a Dictionary. Since Godot does not allow typed Dictionaries it will allow any value, but AraVox will cast them as Strings.

If I were to add an entry to my shorthands resource with the key `%currency` and the value `souls` AraVox will replace any written instances of "%currency" with "souls".

Note that shorthands can be anything - they don't need to have a prefix. But I would recommend a prefix just to make them stand out in your dialogue scripts.

AraVox will look for a `aravox_shorthands.tres` in your folder root. You can override this, however; see the [node reference](https://github.com/aravikusu/AraVox/wiki/Node-reference) for more.

## Choices and branches
Choices and branching dialogue trees are important in order to create fun and dynamic dialogue for your game. And as such, AraVox has support for it.

Since I don't want you to jump between pages, let's use this script example:

```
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

AraVox removes choices and branches from the main script, and returns them in a separate prop in the object that AraVox returns upon completed generation of the script.
```
{
   "script": [...],
   "choices": [...]
}
```
The `choices` array contains choice objects. They looks like this:
```
{
   "options": ["Fine", "Go away"],
   "branches": [[]],
   "appears_on": 5,
   "appears_in_branch": -1
}
```

Every object in the `choices` array is a single `{{#choice}}` mustache from the script. The `appears_on` prop is the line of text that this choice appears on, according to the script. `appears_in_branch` is pretty self-explanatory: it indicates if it *appears in a branch*.
Since a choice can have many branching paths, and some of them might have more choices within them, this is specifically here to make sure that you can easily control when to show your choices. By default it's -1, which means it isn't part of a branch at all.

How you use these are up to you, but the `AraVoxTextbox` node does the following:

- When it detects input, it checks if there is an option that `appears_on` this line. If it finds one, it throws up the `options` in the textbox's ChoiceBox.
- When the user has selected a choice, it receives a `signal` as to which choice it was, and then checks the `branches` array for which path to take.

A note regarding branches. Currently AraVox will assume that option #1 means branch #1, and so on. This means that if you have three choices, but only two branches for it, only the first two choices have will a branch attached.