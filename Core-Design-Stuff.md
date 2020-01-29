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
Triggers will be first executed for All Players. Setup will ensure that it is run-once described below. This will ensure full compatibility and not require any computer player.

Run-once checking can be achieved by comparing `0x006509A0 triggerTimer` to 30. When all trigger execution begins, this number is automatically set to 30. Assuming we get called first in the list, we can reset it to 1 and prevent further execution of our program (jump directly to user triggers). There is no other way that this value can be set to 30 unless the user explicitly tampers with it, which guarantees that we run once.

### Optimization
This will always be a problem because the programs will always be slooowwwww. With triggers it is effectively worse than an interpreter. The goal here is optimize the operations and flow to use the least amount of processing power.

### Drawing
We haven't figured out a good drawing mechanism yet so this will require experimentation. One way is to draw with units running specific iscripts, or maybe draw with death animations since there are only 1700 units. 1700 units at 1 unit per pixel would be about 41x41 resolution. Player colours can be used as a palette, some colours can come from other images/iscripts or drawing functions.

Using text could be interesting and has a few colours but we only get 11 lines of it with 218 bytes per line, and is impacted by whether you are in remastered or classic mode.

## Operations
I don't know how large the space of LLVM IR is but I plan on implementing things as I encounter them.

## Progression
Can advance in the following way:

1. [ ] Only process the `main()` function, deal with simple operations and primitives.
2. [ ] Implement stack and memory management.
3. [ ] Variables.
4. [ ] Implement subset of current trigger actions as intrinsic functions.
5. [ ] Structs/unions
6. [ ] Branching
7. [ ] Implement all trigger conditions/actions as intrinsics.
8. [ ] Loops
9. [ ] Functions
10. [ ] Floating point values
11. [ ] Strings
12. [ ] stdio/iostream
13. [ ] ctime/chrono
14. [ ] In-memory filesystem
15. [ ] Exceptions
16. [ ] Fake threads
17. [ ] Localization

## Runtime Flow
Complexity will be in the form of `#T#C#A` where `#A` is the number of actions, `#C` is the number of conditions, and `#T` is the number of triggers. Some actions are appended to any other trigger, and some actions are part of the additional trigger. This helps identify which operations will be more performant than others.

### Main program
Call `main()` once, when main returns the program ends, just like an actual program. In order to stay in the program, it needs to keep itself in an infinite loop and use `yield()`.

`main()` will be called with a prologue and epilogue, initial triggers part of the normal TRIG section will kick off the execution. *All of these will have the condition `Memory at 0x006509A0 with mask 0xFFFF is equal to 30`.* On frame 1 we can kick off the cycle as follows:

#### First trigger cycle
##### Part 1 - Create a path to begin executing our embedded triggers (292 triggers)
1. For each of 8 players, copy 0x0051A288 + 12 * player to some scratch memory for further processing (32*8 triggers).
2. For each of 8 players, set 0x0051A288 + 12 * player to `0x005993D4 mapSTRsectionPointer` + offset for our embedded triggers. 32 triggers to copy, then 1 trigger with 8 actions to add the final offset to each.

* We save these to use later to restore the user's original map triggers from the program's epilogue. Each of these initial triggers can have a condition to prevent them from being fired twice. Downside is we'll be iterating on 292 triggers per update. We can resolve this by adding more setup code to skip and discard all 292 of them, and only run the user's triggers. Alternatively we can move the user's triggers to the STR section with everything else which may be easier to handle.

##### Part 2 - Prepare relocation triggers
Setting up relocation could potentially cost tens of thousands of triggers. The alternative is to set up a fast variable in scratch space, and setting up our triggers to update CP and the trigger next ptr to drastically reduce the trigger count from 32 per relocation to 2 per relocation. The first trigger in STR space should already point directly to this address so no relocation to point to this is necessary.

1. Set up write-only fast variable in scratch space (10 actions). We'll call this "strPtr".
2. Set up write-only fast variable in scratch space (10 actions). We'll call this "strPtrPlayer".
3. Set up write-only fast variable in scratch space (10 actions). We'll call this "currentPtrPlayer".
4. For 32 triggers:
  1. Copy `0x005993D4 mapSTRsectionPointer` to strPtr. 
  2. Copy `0x005993D4 mapSTRsectionPointer`/4 to strPtrPlayer.
  3. Copy `0x005993D4 mapSTRsectionPointer`/4 to currentPtrPlayer.
  4. ~~In addition, set the next ptr for all of the above to strPtr.~~
5. Add the death table offset for players to strPtrPlayer and currentPtrPlayer (2 action).

#### Second trigger cycle
##### Part 1 - next ptr relocation
1. Set currentPtrPlayer's modifier to Set, and target to CurrentPlayer (2 actions).
2. Set currentPtrPlayer's next ptr to the next trigger (using addition since it already points to STR).
3. Next trigger, currentPtrPlayer will be applied and set CP to the string address.
4. Next trigger, set strPtr's modifier to Add (1 action)
5. Set strPtr's player to CurrentPlayer. (1 action)
6. Set strPtr's next to the next trigger in this block (1 action)
7. Add CP to have it point to the first relocation. (1 action)
8. Next trigger, strPtr will apply and add the offset.
9. Repeat steps 6 through 8 for every fixed memory address relocation.

##### Part 2 - group modifier relocation
Repeat Part 1, instead of strPtr use strPtrPlayer and go through the relocations for groups/players.

##### Part 3 - Finish setup
By this point all of the relocation stuff has been applied and we can start doing fancier things. Setting next pointers can be done directly because all of the SetDeaths actions' values and targets have been updated to be accurate and no longer need to be dereferenced.

1. Set a new fast variable executionPtr to strPtr. (1T4A execution as described below)
2. Add to executionPtr to point to the prologue. (1A)
3. For each of 8 players, set 0x0051A288 + 12 * player to executionPtr (1T4A * 8)

* executionPtr will be re-used later.

#### Third+ trigger cycle
##### Part 1 - Prologue (run once)
Initializing static variables, constructors, etc. Normal C++ globals stuff. Getting std::time and other things.

##### Part 2 - Prologue (run always)
Updating tick counts and time.

##### Part 3 - Application
This is just normal application code at this point.

##### Part 4 - Epilogue
Reset CurrentPlayer, anything we need to support user managed triggers. Set Prologue's next ptr to executionPtr (for `yield()`).

### Yield
In order to return control flow back to BW and store the running position, we can have an intrinsic `yield()` function. This function hardcodes this trigger/block to be the end of the trigger list, but also writes the next block to the entry trigger (first trigger executed) so that control is resumed in the post-yield block.

### Functions
Functions will split everything before and after itself into two distinct blocks so that they fit nicely into separate triggers.

### Run-once
Run-once items such as initialization of globals, initialization of static variables in functions, etc. can go in its own trigger, and then dynamically remove itself from the trigger list.

### Preserve Trigger
Preserve trigger is a flag, which gives us 64 actions proper to work with.

### Fast Variables (Registers)
Variables only used in LHS of expressions or in comparisons can exist anywhere. For performance reasons we'll want to store variables used in RHS of expressions in the numeric value of a `SetDeaths` action. This way we can add, subtract, or set this value to anywhere with only 1 trigger instead of 32. It lives in its own trigger and the actual trigger action is modified to fit the needs of the caller.

It is possible to overlap the variable with both a condition and action, however there is one conflict with the structure which requires it be set each time for whether it is a condition or action, however this would always otherwise be set anyway depending on what operation (add/subtract/set) or condition (atLeast/atMost/exactly). All other fields align perfectly, including player, value, and mask flag setting.

Direct variable assignment/addition/subtraction costs **1T4A**. 2 actions to modify the variable's target address and modifier (set/add/subtract), 1 action to set the NEXT pointer for the variable trigger, and 1 trigger with 1 action to actually run SetDeaths containing the variable's contents.

If only one operation is ever used and no comparisons, then it will be **1T3A**, as the modifier/type does not need to change.

The cost of setting one of these up from scratch is about 24A to fill in all necessary fields. If not using a fixed address, 48A (using CP and adding to CP). If only using the variable for arithmetic/assignment (no comparisons) then this can be reduced to 12A (24A for dynamic). If only used for comparisons it will be 16A (32A for dynamic).

Fast variables with overlapped condition component has an action to self-modify the next pointer of the trigger (for the true path, and leave it as-is for the false path). This is actually how branching will work in general.

### Stack and dynamic variables
The "current player" argument is the stack pointer, but it's also the only thing that can be used to dereference things, so it has a lot of potential for optimization and also error. For the sake of preserving my sanity let's keep the stack pointer as a global variable, so that we can call a trigger to set the stack pointer. Instead of having to set up the operation, we can simply always have this global stack pointer setting trigger use "set" on the "current player". This reduces action count by 2, so it then only requires setting the return trigger as an action, leading to a cost of **1T2A** to actualize, and **1A** to update the stack pointer. This mechanism allows us to have both stack and dynamic memory pointers which can overwrite the current player. We can limit the stack size (as in normal applications) to 1MB (but configurable). I'm not sure how we would detect an overflow in this case.

The stack will point to a massive block of memory in the STR section. Of course there will be a limit (configurable at compile time). Hoping compression will prevent the map's MPQ archive from becoming bloated. We can also instantiate these at runtime to achieve maximum compression.

### Memory model
Memory model will be as follows:

```
'TRIG' + size
+- App relocation/setup
+- Other user-added map triggers

'STR ' + size
+- Untouched string section
+- Program launch cleanup and startup (global init, etc)
+- Program's triggers
+- Global variable triggers
+- Register space
+- Stack variable space
+- Stack space (fixed size)
+- Dynamic space
```

Since a fast variable is not a contiguous model, code would break if we tried to apply it to everything.

For registers and integer stack variables however, fast variables are perfect. We can create overlapped fast var arrays overlapping each other every 528 bytes per [this code](https://gist.github.com/heinermann/743a6822925812f26099dbf16f7ad0cd). 528 is important because it is divisible by 12*4 without any conflicts with other overlapped triggers. This allows us to add/sub/set different variables *without* changing current player, leading to fewer triggers. For example we can set the current player to the first variable, and to refer to the second - instead of using deaths of unitType 0, we can use deaths of unitType 11. Since the unit type field can go up to 65535, we can have 5957 variables using this mechanism (and otherwise alter current player if more is needed).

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


### Subtracting Deaths
Deaths subtraction is unsigned. If the result of unsigned subtraction were to be below 0, then it is set to 0. To do signed subtraction below 0 you would need to add the negative instead. In order to do signed subtraction of A and B it would look like `A + ~B + 1`.

### Bitwise not
We can subtract the variable from 0xFFFFFFFF to get a bitwise not.

- `B = ~A` -> 1T5A - 1 action for setting B to 0xFFFFFFFF, 1T4A for variable op
- `A = ~A -> B = ~A; A = B` -> 2T9A (1T5A + 1T4A) - Same as above but also needs to copy B back to A. (see variable assignment)

### Negation
Since it is not possible to subtract the variable from 0 (result would be 0 because of a BW check), we need to do `~V + 1`.

- `B = -A -> B = ~A + 1` -> 1T6A - Same as bitwise not with extra addition.
- `A = -A -> B = ~A + 1; A = B` -> 2T10A (1T6A + 1T4A) - Same as above but copy B back to A.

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

- `A &= Constant` -> 1A - Sets the value to 0 with mask of ~Constant.
- `B = A & Constant` -> 1T5A - Copy A to B and do the above. It would be more costly to set up the variable to use a mask (2 additional actions for setup, and 2 more for teardown).
- `A &= B` -> 1T6A - Copy ~B to mask of SetDeaths in next trigger, set A to 0 using mask.

### Bitwise or
Using the mask, set the target using itself as the mask.

i.e.
```
A |= B -> A = B with mask of B
A |= Constant -> A = Constant with mask of Constant
```

- `A |= Constant` -> 1A - Sets value to 0xFFFFFFFF with mask of Constant.
- `B = A | Constant` -> 1T5A - Copy A to B, apply above.
- `A |= B` -> 1T5A - Copy B to mask of SetDeaths in next trigger, set A to 0xFFFFFFFF using mask.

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

Without using a variable mask it could probably work like this:
```
// 
M = A & 10101010 // 1T5A
N = B & 10101010 // 1T5A
M += N // 1T4A
M = 0 with mask of 01010101 // 1A

O = A & 01010101 // 1T5A
P = B & 01010101 // 1T5A
O += P // 1T4A
O = 0 with mask of 10101010 // 1A

M += O // 1T4A
```
This costs a heavy 7T34A.

If we allowed setting the mask on variables it would look more like
```
X = A & 10101010 // 1T5A
// init mask // 2A
X += (B & 10101010) &= 10101010 // 1T4A
// teardown mask // 2A

Y = A & 01010101 // 1T5A
// init mask // 2A
Y += (B & 01010101) &= 01010101 // 1T4A
// teardown mask // 2A

X += Y // 1T4A
```
Costing 5T30A. So it appears that being able to set the mask will come in handy.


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

This is at least better than bitwise shift right, at (2n)T(2n+2)A. However if n > 16 it may be better to use the same algorithm as bitwise shift right.

This seems extensive, I'm hoping to find a cleaner way to do this. It may be easier initially to simply use the 31T31C32A algorithm.

### Bitwise shift right
It's possible to divide by 2 by centering a small location over a large location, however I would want to avoid the use of locations if at all possible, it might be off because of map boundaries as well.

Maybe [reading stuff](https://en.wikipedia.org/wiki/Division_algorithm) might help.

The straightforward way is to just use 31 triggers with bitmask conditions, similar to loading immediates from memory. This can be done in-place by operating lowest to highest bit. This costs 31T31C32A. The extra action is to set the high bit to 0 for unsigned numbers. The number of triggers decreases respectively by the number of bits being shifted.

### Rotate left/right
32T32C32A, same as bit shifting but with a looping bit.

### Comparisons and Branching
Comparisons with variables that require a branch need to call an additional trigger anyway, so it's best to utilize the trigger we already set up. This will require **1T1C5A** - the trigger housing the condition, the conditional statement, and 4 actions. 1 action to set the variable's comparison target address (either constant or another variable), 1 action to set the condition and comparison type (due to overlap with SetDeaths action we need to set this every time in both comparison and setting anyway), 2 actions to set the branch targets, and 1 action to self-modify the target to the true branch when the condition is met.

```
Constant/Variable >=/<=/== Variable - Condition is AtLeast, AtMost, Exactly
Constant/Variable >/</!= Variable - Branching is inverted with AtMost, AtLeast, Exactly
```

Using subtraction for >= is at least as expensive due to having to set up the original variable to subtract from(1A), subtract from it by jumping to a variable operation (1T4A), and compare it with a condition anyway(1C).

### Assigning misaligned memory
There will be cases where we need to assign stuff to memory that isn't aligned to a 32-bit boundary. In that case we may have to do bit shifting then masked assignment which will be very expensive.

Misaligned constants however will be free.

### Loading from memory
Loading from memory would be a 32T32C32A set of triggers with the bit masking to copy it to a variable. This makes it easier to manipulate and costs 1T4A to write it back. That's not to say that loading it is efficient in every case, for example bitwise and and or with assignment can be done in place.

#### Load from memory + bitwise not/shr/shl
These operations can be combined, instead of writing 1 at the same position, for not we would write 0 if the source is 1. For shr/shl we would write at the shifted position.

#### Load from memory + negation
Perform load from memory w/ bitwise not, add 1. 32T32C33A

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

#### Abusing AIScript opcodes
IIRC AIScript is writable. We can additionally utilize all of the AIScript opcodes as needed, writing to AIScript dynamically and use RunAIScript. The downside is it isn't synchronized with trigger runtime. I'm not sure exactly what is useful in here yet.

It can be used to write to some memory that is otherwise unavailable to EUDs, but not beyond the scope of the AIScript (Specifically between 0x0068FEE8 and 0x00692628). Region information in particular may be useful.

It can also be used to call a different create unit function, `create_unit` unit type at (x,y) for the script player. Units with cloaking ability will automatically be cloaked. There are fewer restrictions on where the unit can be created than the trigger CreateUnit action.

The `debug` opcode might be useful for printing text. The string should not exceed 220 bytes. It will be displayed as if it were a chat message from the player.

AIScripts are run before triggers, so using RunAIScript will have the code execute on the next trigger cycle.

- [AIScript opcodes](https://docs.google.com/document/d/1KXbIDuIBnacWwpJJxSQePmIhc1GKuEgRZxtf8cLi_Qo)

#### Random number
The RNG in Starcraft can be altered by randomizing a switch with an action with the following formula:
```
rng = 0x15A4E35 * rng + 1
```

Random numbers can be generated easily by randomizing one switch and reading this number. In order to preserve the switch usage, we can have two triggers, as follows:

```
Conditions:
  Switch(256, IsSet)
Actions:
  SetSwitch(256, Randomize)
  SetSwitch(256, Set)

Conditions:
  Switch(256, IsUnset)
Actions:
  SetSwitch(256, Randomize)
  SetSwitch(256, Reset)
```

This saves us from having to implement rand() ourselves. The RNG can be incremented via AIScript but AI Scripts are not run synchronously. Costs **2T2C2A**.

#### GetTickCount() and time stuff
~~`0x0051CE8C lastInputTickCount` gives `-GetTickCount()` updates every 10ms. Implementing OS level GetTickCount would be to read this and negate it w/ 32T32C33A. This is the most accurate clock we have access to for `std::chrono::steady_clock` and `std::chrono::high_resolution_clock`.~~ Unfortunately this is not usable since GetTickCount() is not synchronized between players, which would cause a desync. The alternative is to use `frameCount * gameSpeedMsPerFrame[gameSpeed]` or possibly just `frameCount * 42` assuming fastest speed.

elapsedTime is a low resolution clock which ticks up every 15 frames, but trivial to query compared to other timers since it is a built-in condition, may not want to use it normally however. countdownTimer ticks down at the same rate but maps may utilize this so it should be left untouched.

`0x006D0F38 replay_gameInit_randomSeed` from the replay header contains the initial random seed, which is actually the result of `std::time(0)` - the number of seconds since 1970-01-01. From here we can take the tick count from frame 1 and roughly compute (with GetTickCount()) a `std::chrono::system_clock` and provide `std::time`.

`std::clock` can simply be implemented as ~~`GetTickCount() - programStartTickCount`~~ `frameCount * 42`.

The limitation is that the clock does not update while triggers are being executed. 

#### Streams
fstreams can be done as an in-memory filesystem. ostream can be DisplayTextMessage. istream can be reading player sent messages (may have an issue discerning what was printed vs what is being read in for some cases).

### Failed Ideas
#### Switches
Switches have the ability to set/reset/toggle/randomize any bits. This can be useful and I'd like to fit it in somehow. It may require reserving 32 switches.

Since we have the mask now, we can compare and set bits individually, making switches useless (except for invoking RNG increments).

#### Locations
It's possible to do `(A + B) / 2` in a single action by utilizing locations. The only restriction is that the values will lock to the map bounds, and the fact that it utilizes a location which may actually make it more expensive than the 31-trigger bitwise shift right. This may be circumvented by using inverted locations however.

Unfortunately copying variables to and reading the result will cost more than the addition and division algorithms from earlier.

## References
- [\[EUD\] Virtual Triggers](http://www.staredit.net/topic/17546/)
- [Hacker's Delight](https://doc.lagout.org/security/Hackers%20Delight.pdf)
- [AIScript opcodes](https://docs.google.com/document/d/1KXbIDuIBnacWwpJJxSQePmIhc1GKuEgRZxtf8cLi_Qo)
