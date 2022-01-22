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
See [fast variables](https://github.com/heinermann/llvm-bw/wiki/Fast-Vars).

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

See [fast variable overlapped arrays](https://github.com/heinermann/llvm-bw/wiki/Fast-Vars#overlapped-array) for stack registers.

### Instruction Set
See [Instruction Implementation](https://github.com/heinermann/llvm-bw/wiki/Instruction-Implementation).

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

## References
- [\[EUD\] Virtual Triggers](http://www.staredit.net/topic/17546/)
- [Hacker's Delight](https://doc.lagout.org/security/Hackers%20Delight.pdf)
- [AIScript opcodes](https://docs.google.com/document/d/1KXbIDuIBnacWwpJJxSQePmIhc1GKuEgRZxtf8cLi_Qo)
- [Supported EUD Addresses](https://docs.google.com/spreadsheets/d/195jZK7Ap71eO1-qdVskC2xsVl7EbNdVp0hbh7N3D38A)
- [Facts about the SCR EUD emulator](http://www.staredit.net/topic/17514/)