This page is strictly talking about the AraVox dialogue script. For info on how to invoke AraVox or use its nodes, check out those respective pages.

The AraVox Script syntax is heavily inspired by [mustache](https://github.com/janl/mustache.js) templates. Particularly, the [handlebars](https://github.com/handlebars-lang/handlebars.js) implementation.

In order to invoke AraVox, you simply create a "mustache": `{{ }}`.

## Data
Data is prefixed by $. Using a syntac like `$#`. The # being the index of the Data array that was sent in with the current script.

Example:

```
Somebody: I see that you are currently holding a {{$0}}.
```

Result: if $0 of the supplied data in this case was "whip":
```
Somebody: I see that you are currently holding a whip.
```

## Shorthands
Shorthands are keywords that AraVox will look for and replace with their assigned value.

In the following example I have specified the keyword `%currency` to be switched to `souls`.

Example:
```
You have acquired 200 {{%currency}}.
```
Result:
```
You have acquired 200 souls.
```

## Functions
All functions are prefixed by `#`.

### `#rand options`:
A randomization function. Will pick one of the supplied options randomly.

Example: 

```
Somebody: {{#rand Hi there!, Yo!}}
```
Result: 
```
Hi there!
```

### `#pl value, option1, option2`
Pluralize. Checks the supplied `value` and picks the appropriate word.

Example:
```
Somebody: I got 2 {{#pl 2, banana, bananas}.
```
Result:
```
Somebody: I got 2 bananas.
```
You can make use of data values here as well, such as:
```
Somebody: I got $0 pl{$0|banana|bananas}.
```
Result if $0 is 1:
```
Somebody: I got 1 banana.
```

### `#if value1, operator, value2`
Will check if the statement is true or not.

Example:
```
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
```
{{#if $0}}
Somebody: Ah, so you have the item.
{{/if}}
```
In this case it will simply check if the value is true or false. The value must be a number.

You don't need to have an {{#else}}.

### `#choice options`
#choice is pretty unique both in how you use it and how AraVox interprets it. Let's take it step by step:
```
{{#choice Shop, Nothing}}
{{/choice}}
```
In this example, I have specified that I want the options `Shop` and `Nothing`. Of course, just doing this means that AraVox will interpret a choice, but nothing will come of it. Introducing branches:

```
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