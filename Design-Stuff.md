WIP Design stuff

## Goals
Be able to compile fully featured C++ and run it with Starcraft EUD triggers.

Compile the following programs:
1. [ ] Hello World
2. [ ] Pong
3. [ ] Tetris
4. [ ] BWAPI
5. [ ] Diablo 1 (lol)

## Flow
Since moving from IR to Triggers is complicated, I haven't thought of all possible scenarios yet so I'm going to start with the following:

1. Lower IR to intermediate trigger format without restrictions.
2. Lower intermediate triggers to actual triggers (64-action limit, other restrictions).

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

## References
- [\[EUD\] Virtual Triggers](http://www.staredit.net/topic/17546/)

