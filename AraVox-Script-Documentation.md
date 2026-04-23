This page is strictly talking about the AraVox dialogue script. For info on how to invoke AraVox or use its nodes, check out those respective pages.

The AraVox Script syntax is heavily inspired by [mustache](https://github.com/janl/mustache.js) templates. Particularly, the [handlebars](https://github.com/handlebars-lang/handlebars.js) implementation.

In order to invoke AraVox, you simply create a "mustache": `{{ }}`.

## Data `$`
Data is prefixed by `$`. Using a syntax like `{{$data}}`. You first need to supply data to dialogue_data in AraVoxCursor. This is a dictionary.

Example dialogue_data in AraVoxCursor:
```json
{
    "level": 99
}
```

```handlebars
You attained Runecrafting level {{$level}}!
{{#if $level, ==, 99}}
# stuff for level 99
{{/if}}
```
In the case above, the first line would print out: "You attained Runecrafting level 99!", and the if-function below would fire.

## Shorthands `%`
Shorthands are keywords that AraVox will look for and replace with their assigned value. They are always prefixed by %. Just like data, you wrap them in a mustache: `{{%shorthand}}`

Example `shorthands` inside of an AraVoxConfig connected to AraVoxCursor:
```json
{
    "main_character": "The Drink"
}
```

Example:
```handlebars
[%main_character] People call me {{%main_character}}.
```
Result:
```handlebars
[The Drink] People call me The Drink.
```

## Speaker `[]`
A lot of the time in your dialogue you will have people talking to eachother, and it's very likely you'll want to display a name. That brings us to the Speaker tag, which looks like : `[]`. 
In order to use it, you do this:

```handlebars
[Aravix] I am the speaker of this line.
```

When AraVoxCursor gives you the next line to show, it will wrap it in a `AraVox.Line`, which cleanly gives you the speaker and the line they said in named props:

```gdscript
class Line:
    speaker: String
    line: String
```

Speaker tags support shorthands and data, too.
```handlebars
[%shorthand_speaker]
[$data_speaker]
```

## Functions
AraVox comes with a handful of built-in functions that you can utilize in your scripts.
All functions have to be wrapped in a mustache `{{}}`, prefixed by `#`: `{{#function_name}}`

### Random `#rand options`:
A randomization function. Will pick one of the supplied option at random.

Example: 

```handlebars
[Strange Pumpkin] Give me the {{#rand pizza, french fries}}.
```
Potential result: 
```handlebars
[Strange Pumpkin] Give me the french fries.
```

### Plural `#pl value, singular, plural`
Checks the supplied value, then picks either the first parameter if the supplied value is 1, otherwise it picks the second.

Example:
```handlebars
[Aravix] I have {{$cat_amount}} {{#pl $cat_amount, cat, cats}.
```
Result:
```handlebars
[Aravix] I have 1 cat.
```

### If-Else `#if value1, operator, value2`
Will check if the statement is true or not.

Example:
```handlebars
{{#if $boxes_smashed, >, $box_target}}
[Computer] Congratulations! You won this round.
{{#else}}
[Computer] Apologies, but you didn't beat the target in time. Would you like to try again?
{{/if}}
```

In this example, we check if data value `$boxes_smashed` is greater than `$box_target`. If it is, we print the first message. Else, the second.

The operator can be one of the following: `==`, `!=`, `>`, `<`. If the operator is not valid, an assertion error is thrown.
As always, you can choose to use data or not.

There is actually a shorter way to write this function, because if you don't supply an operator or value2, the following works:
```handlebars
{{#if $found_flute}}
[Person that wants to wake up someone] Ah! You found the flute. Time to wake up the big guy blocking the bridge.
{{/if}}
```
In this case it will simply check if the value is true or false. The value must be a number.

You don't need to have an `{{#else}}`.

### Choice (and branches) `#choice options`
#choice is pretty unique both in how you use it and how AraVox interprets it. Let's take it step by step:
```handlebars
[Majima] Do you want this watermelon?
{{#choice Absolutely, Hell no}}
{{/choice}}
```
In this example, I have specified that I want the options `Absolutely` and `Hell no`. Of course, just doing this means that AraVox will interpret a choice, but nothing will come of it. Introducing branches:

```handlebars
[Majima] Do you want this watermelon?
{{#choice Absolutely, Hell no}}
{{#branch}}
[Aravix] Absolutely! Hand it over!
{{/branch}}
{{#branch}}
[Aravix] What? Hell no! Ew.
{{/branch}}
{{/choice}}
```
Since I have two choices, I have specified two branches. You don't necessarily need to have as many branches as you have choices. In fact, you don't need to have any branches at all. AraVoxCursor will signal you to "make a choice" and then want an index back in its `choice()` function. Long as you know which choices should have branches, you can deal with them whichever way you want.

## Action `#action func_name, props`
#action lets you call any random function you registered in AraVox.

Building off of the last example.
```handlebars
...
> Majima places a giant watermelon on the table.
> You accept this humble gift.
{{#action give_item, melon}}
...
```
In the example, we are on the branch if you said 'Absolutely'. You most likely want to be able to add this item to your inventory easily, and as such this Action called the `give_item` function with the property "melon". The idea being that I had previously called `AraVox.register_action()` with the name `give_item` and its corresponding function. If you try to call an action that you haven't registered it'll assert fail.

Just like other functions, the properties you send in can be data. Just keep in mind that the first prop has to be the name of the function you're trying to call.

```handlebars
{{#action cool_function, $cool_data}}
```