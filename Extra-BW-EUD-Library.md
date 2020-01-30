## FastVars
As detailed in the design notes, FastVars(registers) should allow users to leverage their performance.

## FastVar Container
Having an array of FastVars as detailed in the notes would allow users to leverage their performance as well.

## Trigger Creation
Users should be able to write triggers directly in C++, retaining all of the original triggering mechanics. All conditions and actions will be intrinsic functions except for the following:

Omitted conditions:
- NoCondition
- Briefing
- Always
- Never

Omitted actions:
- NoAction
- PreserveTrigger
- Wait
- Comment

Instead of being intrinsics, these can be simulated in the program itself, so it will appear as if they are supported to the user.

## AIScript Compiler
The ability to build AIScript in code would be neat.

## Buttonset Compiler
Buttonset builder/helper.

## All Available Offsets and Structures
All available offsets with correct pointers/types/structures will be available as references.

