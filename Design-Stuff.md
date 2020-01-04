WIP Design stuff

## Goals
Be able to compile fully featured C++ and run it with Starcraft EUD triggers.

Compile the following programs:
1. [ ] Hello World
2. [ ] Pong
3. [ ] Tetris
4. [ ] BWAPI
5. [ ] Diablo 1 (lol)

## Compilation Flow
Since moving from IR to Triggers is complicated, I haven't thought of all possible scenarios yet so I'm going to start with the following:

1. Lower IR to intermediate trigger format without restrictions.
2. Lower intermediate triggers to actual triggers (64-action limit, other restrictions).

May change this strategy as I learn more.

## Problems to Solve

### Owning player
We need a way to guarantee execution once per cycle. May just opt to make the user select a computer player for now. An alternative is to run for all players and use a condition but that nukes any potential compatibility with triggers managed outside of this tool.

### Optimization
This will always be a problem because the programs will always be slooowwwww. With triggers it is effectively worse than an interpreter. The goal here is optimize the operations and flow to use the least amount of processing power.

## Operations
I don't know how large the space of LLVM IR is but I plan on implementing things as I encounter them.

## Progression
Can advance in the following way:

1. [ ] Only process the `main()` function, deal with simple operations and primitives.
2. [ ] Implement stack and memory management.
3. [ ] Variables.
4. [ ] Implement subset of current trigger actions as intrinsic functions.
5. [ ] Structs
6. [ ] Branching
7. [ ] Loops
8. [ ] Functions
9. [ ] Strings
10. [ ] stdio/iostream
11. [ ] ctime/chrono
12. [ ] In-memory filesystem
13. [ ] Exceptions
14. [ ] Fake threads
15. [ ] Localization

## Runtime Flow

### Main program
Call `main()` once, when main returns the program ends, just like an actual program. In order to stay in the program, it needs to keep itself in an infinite loop and use `yield()`.

### Yield
In order to return control flow back to BW and store the running position, we can have an intrinsic `yield()` function. This function hardcodes this trigger/block to be the end of the trigger list, but also writes the next block to the entry trigger (first trigger executed) so that control is resumed in the post-yield block.

### Functions
Functions will split everything before and after itself into two distinct blocks so that they fit nicely into separate triggers.

### Run-once
Run-once items such as initialization of globals, initialization of static variables in functions, etc. can go in its own trigger, and then dynamically remove itself from the trigger list.

### Preserve Trigger
Preserve trigger is a flag, which gives us 64 actions proper to work with.

### Variables
Variables only used in LHS of expressions or in comparisons can exist anywhere. For performance reasons we'll want to store variables used in RHS of expressions in the numeric value of a `SetDeaths` action. This way we can add, subtract, or apply this value to anywhere. It may live in its own trigger and the actual trigger action is modified to fit the needs of the caller.

It is possible to overlap the variable with both a condition and action, however there is one conflict with the structure which requires it be set each time for whether it is a condition or action, however this would always otherwise be set anyway depending on what operation (add/subtract/set) or condition (atLeast/atMost/exactly) anyway.


### Bitwise not
We can subtract the variable from -1 (0xFFFFFFFF) to get a bitwise not.

### Bitwise and
Using the super secret value mask, we can easily cut bits off using an inverted mask and setting the value to 0, or setting another variable using a mask on the current one. In the case of `A & B` we can set A to 0 using the mask of ~B.

Example:
```
A  = 10100110
B  = 01110100
~B = 10001011

Set A to 0 using mask of ~B = 00100100 = A & B

B = A & Constant -> B = A with mask of Constant
A &= Constant -> A = 0 with mask of ~Constant
```

### Bitwise or
Using the mask, set the target using itself as the mask.

i.e.
```
A |= B -> A = B with mask of B
A |= Constant -> A = Constant with mask of Constant
```

### Bitwise xor
This depends entirely on how the mask works. If it masks each value before adding them and also masks the result, then it will work as follows:

```
A  = 10100110
B  = 01110100

X = A + B using mask 01010101 = 00000100 + 01010100 using mask 01010101 = 01010000
Y = A + B using mask 10101010 = 10100010 + 00100000 using mask 10101010 = 10000010
X + Y = 11010010 = A ^ B
```

Some XOR properties:
- `A ^ B = (A | B) & ~(A & B)`
- `A ^ B = (A & ~B) | (~A & B)`

### Bitwise shift left
Adding a variable with itself constitutes a bitwise shift left and shifting by one can be done in one `SetDeaths` action (the action the variable resides in).

One way to do it would be to prime the action and have it called N times, i.e.

```
T1:
  1. Set the player value on the variable to point to itself. (or set current player, which may be easier in the long run)
  2. Set deaths modifier to Add on variable.
  3. Set Next block on variable trigger.
Tn:
  1. Set next block on variable trigger
V:
  1. SetDeaths: Add variable to itself

T1 -> V -> Tn -> V -> Tn -> V
```

This seems extensive, I'm hoping to find a cleaner way to do this.

### Bitwise shift right
It's possible to divide by 2 by centering a small location over a large location, however I would want to avoid the use of locations if at all possible, it might be off because of map boundaries as well.

Maybe [reading stuff](https://en.wikipedia.org/wiki/Division_algorithm) might help.


### Multiplication
This would be a combination of bitwise shift left, with addition. Needs more thought.


### Other ideas
Not sure where these could be useful (they certainly sound useful), so I'll catalog them here:

#### Start a trigger from a specific action instead of the beginning, ignore conditions
It's possible to run a trigger starting from a specific action by setting the trigger `flags |= 1` and setting currentAction to the action index you want to start from. This also skips the trigger conditions.

Potential use case may include a do/while surrounded by statements.

```cpp
int i = 0;
int a = 5;
do {
  //...
} while (some_condition);
```

The previous trigger will need to set this up, although the statements before the loop would ideally just go with the previous trigger unless it is already full of actions. This only works well for a 2-trigger loop, because finishing a trigger without breaking it resets the flag and position. It may also be possible to abuse `Wait(0)` which also sets that flag, it may be cheaper than SetDeaths to set the flag. This scenario might work better with the following as only two triggers:

```cpp
//... prior statements
while(1) {
  //... stuff
  if (some_condition) break;
  //... more stuff
}
```

Realistically it will be better (at least initially) to separate blocks as they are laid out in the IR and between function calls. Ignore conditions once is still useful for the simple `do {  } while( )`.

## References
- [\[EUD\] Virtual Triggers](http://www.staredit.net/topic/17546/)
- [Hacker's Delight](https://doc.lagout.org/security/Hackers%20Delight.pdf)
