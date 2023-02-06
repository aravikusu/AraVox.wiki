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
TODO