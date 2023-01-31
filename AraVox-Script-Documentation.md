This page is strictly talking about the AraVox dialogue script. For info on how to invoke AraVox or use its nodes, check out those respective pages.

The AraVox Script syntax is meant to be easily digestible for non-programmers so that they can focus on the writing itself and have zero headaches when it comes to the in-game implementation of their script.

## Data
Data is referenced using the syntax: `$#`. The # being the index of the Data array that was sent in with the current script.

Example:

```
Somebody: I see that you are currently holding a $0.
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
You have acquired 200 %currency.
```
Result:
```
You have acquired 200 souls.
```

## Functions

### `rand{...}`:
A randomization function. Will pick one of the supplied options randomly.

Example: 

```
Somebody: rand{Hi there|Yo}!
```
Result: 
```
Hi there!
```

### `pl{value, option1, option2}`
Pluralize. Checks the supplied `value` and picks the appropriate word.

Example:
```
Somebody: I got 2 pl{2|banana|bananas}.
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

### `if{value1, operator, value2}`
Checks if the condition is true or not. 

Operator can be one of the following: `==`, `!=`, `>`, `<`. If the operator is not valid, an assertion error is thrown.
As always, data can be used.

Example:
```
if{$0|>|5}
```

Currently not implemented, and syntax is pending.