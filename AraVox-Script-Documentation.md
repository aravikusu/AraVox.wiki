This page is strictly talking about the AraVox dialogue script. For info on how to invoke AraVox or use its nodes, check out those respective pages.

The AraVox Script syntax is heavily inspired by [mustache](https://github.com/janl/mustache.js) templates. Particularly, the [handlebars](https://github.com/handlebars-lang/handlebars.js) implementation.

In order to invoke AraVox, you simply create a "mustache": `{{ }}`.

## Data
Data is prefixed by $. Using a syntac like `$#`. The # being the index of the Data array that was sent in with the current script.

Example:

```handlebars
Somebody: I see that you are currently holding a {{$0}}.
```

Result: if $0 of the supplied data in this case was "whip":
```handlebars
Somebody: I see that you are currently holding a whip.
```

## Shorthands
Shorthands are keywords that AraVox will look for and replace with their assigned value.

In the following example I have specified the keyword `%currency` to be switched to `souls`.

Example:
```handlebars
You have acquired 200 {{%currency}}.
```
Result:
```handlebars
You have acquired 200 souls.
```

## Functions
All functions are prefixed by `#`.

### `#rand options`:
A randomization function. Will pick one of the supplied options randomly.

Example: 

```handlebars
Somebody: {{#rand Hi there!, Yo!}}
```
Result: 
```handlebars
Hi there!
```

### `#pl value, option1, option2`
Pluralize. Checks the supplied `value` and picks the appropriate word.

Example:
```handlebars
Somebody: I got 2 {{#pl 2, banana, bananas}.
```
Result:
```handlebars
Somebody: I got 2 bananas.
```
You can make use of data values here as well, such as:
```handlebars
Somebody: I got $0 {{pl$0|banana|bananas}}.
```
Result if $0 is 1:
```handlebars
Somebody: I got 1 banana.
```

### `#if value1, operator, value2`
Will check if the statement is true or not.

Example:
```handlebars
{{#if $0, >, $1}}
Somebody: Seems like you have enough money.
{{#else}}
Somebody: Sorry, come back when you have more money.
{{/if}}
```
In this example, we check if data value $0 is greater than $1. If it is, we print the first message. Else, the second.

The operator can be one of the following: `==`, `!=`, `>`, `<`. If the operator is not valid, an assertion error is thrown.
As always, data can be used.

There is actually a shorter way to write this function, because if you don't supply an operator or value2, the following works:
```handlebars
{{#if $0}}
Somebody: Ah, so you have the item.
{{/if}}
```
In this case it will simply check if the value is true or false. The value must be a number.

You don't need to have an {{#else}}.

### `#choice options`
#choice is pretty unique both in how you use it and how AraVox interprets it. Let's take it step by step:
```handlebars
{{#choice Shop, Nothing}}
{{/choice}}
```
In this example, I have specified that I want the options `Shop` and `Nothing`. Of course, just doing this means that AraVox will interpret a choice, but nothing will come of it. Introducing branches:

```handlebars
{{#choice Shop, Nothing}}
{{#branch}}
Aravix: I'd like to see your wares, please.
{{/branch}}
{{#branch}}
Aravix: Sorry, nothing.
{{/branch}}
{{/choice}}
```
Since I have two choices, I have specified two branches. You don't necessarily need to have as many branches as you have choices. In fact, you don't need to have any branches at all.

For more information regarding how to handle choices and branches outside of the script, check out the [choices and branches](https://github.com/aravikusu/AraVox/wiki/AraVox-Concepts#choices-and-branches) section on the AraVox Concepts page.

## #action func_name, props
#action lets you call any random function you might have connected to your AraVoxConfig action.

```handlebars
...
> Majima places a giant watermelon on the table.
> You accept this humble gift.
{{#action give_item, melon}}
...
```
In this scenario, a scene plays out where you are given a melon by your friend. You most likely want to be able to add this item to your inventory easily, and as such this Action called the `give_item` function with the property "melon". The idea being that in my connected Actions resource, this was a real function that added the melon item to my inventory.

Just like other functions, the properties you send in can be data. Just keep in mind that the first prop has to be the name of the function you're trying to call.

```handlebars
{{#action cool_function, $1}}
```

You can read a bit more about how to setup Actions in the [actions](https://github.com/aravikusu/AraVox/wiki/AraVox-Concepts#choices-and-branches) section on the AraVox Concepts page.