## Fast Variables (Registers)
Variables only used in LHS of expressions or in comparisons can exist anywhere. For performance reasons we'll want to store variables used in RHS of expressions in the numeric value of a `SetDeaths` action. This way we can add, subtract, or set this value to anywhere with only 1 trigger instead of 32. It lives in its own trigger and the actual trigger action is modified to fit the needs of the caller.

It is possible to overlap the variable with both a condition and action, however there is one conflict with the structure which requires it be set each time for whether it is a condition or action, however this would always otherwise be set anyway depending on what operation (add/subtract/set) or condition (atLeast/atMost/exactly). All other fields align perfectly, including player, value, and mask flag setting.

Direct variable assignment/addition/subtraction costs **1T4A**. 2 actions to modify the variable's target address and modifier (set/add/subtract), 1 action to set the NEXT pointer for the variable trigger, and 1 trigger with 1 action to actually run SetDeaths containing the variable's contents.

If only one operation is ever used and no comparisons, then it will be **1T3A**, as the modifier/type does not need to change.

## Setup
The cost of setting one of these up from scratch is about 24A to fill in all necessary fields. If not using a fixed address, 48A (using CP and adding to CP). If only using the variable for arithmetic/assignment (no comparisons) then this can be reduced to 12A (24A for dynamic). If only used for comparisons it will be 16A (32A for dynamic).

Fast variables with overlapped condition component has an action to self-modify the next pointer of the trigger (for the true path, and leave it as-is for the false path). This is actually how branching will work in general.

## Overlapped Array
For registers and integer stack variables, fast variables are perfect. We can create overlapped fast var arrays overlapping each other every 528 bytes per [this code](https://gist.github.com/heinermann/743a6822925812f26099dbf16f7ad0cd). 528 is important because it is divisible by 12*4 without any conflicts with other overlapped triggers. This allows us to add/sub/set different variables *without* changing current player, leading to fewer triggers. For example we can set the current player to the first variable, and to refer to the second - instead of using deaths of unitType 0, we can use deaths of unitType 11. Since the unit type field can go up to 65535, we can have 5957 variables using this mechanism (and otherwise alter current player if more is needed).

Example with stack variables:
```
%s1 += 5;
%s2 += 5;
%s3 -= 1;

Without the addressing scheme above would compile to (assume current player is pointing to the stack variable location):
SetDeaths(203155, Add, 1, 0);
SetDeaths(CurrentPlayer, Add, 5, 0);
SetDeaths(203155, Add, 1, 0);
SetDeaths(CurrentPlayer, Add, 5, 0);
SetDeaths(203155, Add, 1, 0);
SetDeaths(CurrentPlayer, Add, 0xFFFFFFFF, 0);

With the addressing scheme would compile to (assume current player is pointing to the stack variable location):
SetDeaths(CurrentPlayer, Add, 5, 11);
SetDeaths(CurrentPlayer, Add, 5, 22);
SetDeaths(CurrentPlayer, Add, 0xFFFFFFFF, 33);
```

## Data Layout
