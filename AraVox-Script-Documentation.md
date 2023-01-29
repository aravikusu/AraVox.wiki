This page is strictly talking about the AraVox dialogue script. For info on how to invoke AraVox or use its nodes, check out those respective pages.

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
## Functions:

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

### `pl{value: int, option1: String, option2: String}`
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