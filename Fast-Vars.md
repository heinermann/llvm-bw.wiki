## Fast Variables (Registers)
Variables only used in LHS of expressions or in comparisons can exist anywhere. For performance reasons we'll want to store variables used in RHS of expressions in the numeric value of a `SetDeaths` action. This way we can add, subtract, or set this value to anywhere with only 1 trigger instead of 32. It lives in its own trigger and the actual trigger action is modified to fit the needs of the caller.

It is possible to overlap the variable with both a condition and action, however there is one conflict with the structure which requires it be set each time for whether it is a condition or action, however this would always otherwise be set anyway depending on what operation (add/subtract/set) or condition (atLeast/atMost/exactly). All other fields align perfectly, including player, value, and mask flag setting.

Direct variable assignment/addition/subtraction costs **1T4A**. 2 actions to modify the variable's target address and modifier (set/add/subtract), 1 action to set the NEXT pointer for the variable trigger, and 1 trigger with 1 action to actually run SetDeaths containing the variable's contents.

If only one operation is ever used and no comparisons, then it will be **1T3A**, as the modifier/type does not need to change.

## Setup
For overlapped read (R) and write (W).
```
// W: Next is assumed to be overwritten by the caller so we don't need to set it on init
SetMemory(Base + 20, SetTo, 0); // W: condition type (no condition)
SetMemory(Base + 24, SetTo, 0); // W: condition flags (enabled)
SetMemory(Base + 328, SetTo, 0xFFFFFFFF); // W: action mask
// R: Next is assumed to be overwritten by the caller so we don't need to set it on init
SetMemory(Base + 340, SetTo, 0xFFFFFFFF); // R: condition mask
// R/W: group (target) @Base+344 is expected to be overwritten by the caller
// R/W: number/amount @Base+348 is expected to be initialized elsewhere
// R/W: type/action/type2/unitType/comparison/condition @Base+352 is expected to be overwritten by the caller
SetMemory(Base + 356, SetTo, 0x43530000); // R/W: "SC" to enable bitmasking
SetMemory(Base + 372, SetTo, 0); // R: second condition type (no condition)
SetMemory(Base + 376, SetTo, 0); // R: second condition flags (enabled)
SetMemory(Base + 384, SetTo, 0); // W: second action type (no action)
SetMemory(Base + 388, SetTo, 0); // W: second action flags (enabled)
SetMemory(Base + 676, SetTo, <Mem address of R: next>); // R: Action to self-modify the next pointer
// R: number @Base+680 will be overwritten by the caller
SetMemory(Base + 684, SetTo, 0x072D0000); // R: "SetDeaths" and "SetTo" part of the self-modify action
SetMemory(Base + 688, SetTo, 0); // R: Mask setting
SetMemory(Base + 716, SetTo, 0); // R: second action type (no action)
SetMemory(Base + 720, SetTo, 0); // R: second action flags (enabled)
SetMemory(Base + 2376, SetTo, 4); // W: Preserve trigger
// W: currentAction @Base+2404 will be reset by Starcraft on its own
SetMemory(Base + 2708, SetTo, 4); // R: Preserve trigger
// R: currentAction @Base+2736 will be reset by Starcraft on its own
```
One of these setups takes 16A, so one trigger can set up to 4 fast variables.

Fast variables with overlapped condition component has an action to self-modify the next pointer of the trigger (for the true path, and leave it as-is for the false path). This is how branching will work in general.

### Write-only setup
```
// W: Next is assumed to be overwritten by the caller so we don't need to set it on init
SetMemory(Base + 20, SetTo, 0); // W: condition type (no condition)
SetMemory(Base + 24, SetTo, 0); // W: condition flags (enabled)
SetMemory(Base + 328, SetTo, 0xFFFFFFFF); // W: action mask
// W: group (target) @Base+344 is expected to be overwritten by the caller
// W: number/amount @Base+348 is expected to be initialized elsewhere
// W: type/action/type2/unitType/comparison/condition @Base+352 is expected to be overwritten by the caller (Set/Add/Subtract)
SetMemory(Base + 356, SetTo, 0x43530000); // R/W: "SC" to enable bitmasking
SetMemory(Base + 384, SetTo, 0); // W: second action type (no action)
SetMemory(Base + 388, SetTo, 0); // W: second action flags (enabled)
SetMemory(Base + 2376, SetTo, 4); // W: Preserve trigger
// W: currentAction @Base+2404 will be reset by Starcraft on its own
```
This takes 7A. One possible optimization is if only one operation is being used (Set/Add/Subtract) then we can add one action to setup and take one action away from usage.

Write only setups can be used for restoring position after `yield()` or to hold on to `CurrentPlayer` overrides.

### Read-only setup
```
// R: Next is assumed to be overwritten by the caller so we don't need to set it on init
SetMemory(Base + 340, SetTo, 0xFFFFFFFF); // R: condition mask
// R: group (target) @Base+344 is expected to be overwritten by the caller
// R: number/amount @Base+348 is expected to be initialized elsewhere
// R: type/action/type2/unitType/comparison/condition @Base+352 is expected to be overwritten by the caller
SetMemory(Base + 356, SetTo, 0x43530000); // R: "SC" to enable bitmasking
SetMemory(Base + 372, SetTo, 0); // R: second condition type (no condition)
SetMemory(Base + 376, SetTo, 0); // R: second condition flags (enabled)
SetMemory(Base + 676, SetTo, <Mem address of R: next>); // R: Action to self-modify the next pointer
// R: number @Base+680 will be overwritten by the caller
SetMemory(Base + 684, SetTo, 0x072D0000); // R: "SetDeaths" and "SetTo" part of the self-modify action
SetMemory(Base + 688, SetTo, 0); // R: Mask setting
SetMemory(Base + 716, SetTo, 0); // R: second action type (no action)
SetMemory(Base + 720, SetTo, 0); // R: second action flags (enabled)
SetMemory(Base + 2708, SetTo, 4); // R: Preserve trigger
// R: currentAction @Base+2736 will be reset by Starcraft on its own
```
Using 10A. Like the above, if only one operation is performed then we can optimize for usage by adding another action for setup.

Read only setups can be used for when the result is only used for branching.

## Overlapped Array
For registers and integer stack variables, fast variables are perfect. We can create overlapped fast var arrays overlapping each other every 528 bytes per [this code](https://gist.github.com/heinermann/743a6822925812f26099dbf16f7ad0cd). 528 is important because it is divisible by 12*4 without any conflicts with other overlapped triggers. This allows us to add/sub/set different variables *without* changing current player, leading to fewer triggers. For example we can set the current player to the first variable, and to refer to the second - instead of using deaths of unitType 0, we can use deaths of unitType 11. Since the unit type field can go up to 65535, we can have 5957 variables using this mechanism (and otherwise alter current player if more is needed).

Example with stack variables:
```
%s1 += 5;
%s2 += 5;
%s3 -= 1;

Without the addressing scheme above would compile to (assume current player is pointing to the stack variable location):
SetDeaths(203155, Add, 132, 0); // Current player, getting it to point to the next fast var
SetDeaths(CurrentPlayer, Add, 5, 0);
SetDeaths(203155, Add, 132, 0);
SetDeaths(CurrentPlayer, Add, 5, 0);
SetDeaths(203155, Add, 132, 0);
SetDeaths(CurrentPlayer, Add, 0xFFFFFFFF, 0);

With the addressing scheme would compile to (assume current player is pointing to the stack variable location):
SetDeaths(CurrentPlayer, Add, 5, 11);
SetDeaths(CurrentPlayer, Add, 5, 22);
SetDeaths(CurrentPlayer, Add, 0xFFFFFFFF, 33);
```

The benefit of the second approach is we don't need to change CurrentPlayer.

## Data Layout
See [this spreadsheet](https://docs.google.com/spreadsheets/d/1faRnTs3lh8fjERNzqA_C-q1I-UrFSWGMqXKxXiU10i4/edit?usp=sharing).

