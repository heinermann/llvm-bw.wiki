Originally part of [Core Design Stuff](https://github.com/heinermann/llvm-bw/wiki/Core-Design-Stuff).

## Subtraction
Deaths subtraction is unsigned. If the result of unsigned subtraction were to be below 0, then it is set to 0. To do signed subtraction below 0 you would need to add the negative instead. In order to do signed subtraction of A and B it would look like `A + ~B + 1`.

## Negation
Since it is not possible to subtract the variable from 0 (result would be 0 because of a BW check), we need to do `~V + 1`.

- `B = -A -> B = ~A + 1` -> 1T6A - Same as bitwise not with extra +1.
- ~~`A = -A -> B = ~A + 1; A = B` -> 2T10A (1T6A + 1T4A) - Same as above but copy B back to A.~~
- `A = -A` -> 3A - Same as bitwise not with extra +1.

## Bitwise Operators

### Not
We can subtract the variable from 0xFFFFFFFF to get a bitwise not.

- `B = ~A` -> 1T5A - 1 action for setting B to 0xFFFFFFFF, 1T4A for variable op (subtraction)
- ~~`A = ~A -> B = ~A; A = B` -> 2T9A (1T5A + 1T4A) - Same as above but also needs to copy B back to A. (see variable assignment)~~
- `A = ~A` -> 2A - Add 0xFFFFFFFF with mask b101010..., add 0xFFFFFFFF with mask b010101...

### And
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

### Or
Using the mask, set the target using itself as the mask.

i.e.
```
A |= B -> A = B with mask of B
A |= Constant -> A = Constant with mask of Constant
```

- `A |= Constant` -> 1A - Sets value to 0xFFFFFFFF with mask of Constant.
- `B = A | Constant` -> 1T5A - Copy A to B, apply above.
- `A |= B` -> 1T5A - Copy B to mask of SetDeaths in next trigger, set A to 0xFFFFFFFF using mask.

### Xor

- `A ^= Constant` -> 2A - Add constant with mask b01010101, add constant again with mask b10101010.
- `A ^= B` -> 3T10A - Set fastvar target and modifier to add (2A). Set fastvar mask to b01010101 and jump address (1T2A), jump to fastvar assignment (1T1A). Set fastvar mask to b10101010 and jump address (2A), jump to fastvar assignment (1T1A).
- `A = B ^ Constant` -> 1T6A - Copy B to A and apply above.

### XNor

- `A ^= Constant` -> 2A - Add ~constant with mask b01010101, add ~constant again with mask b10101010.


### Shift left

#### Method 1: Repeated adding (fastvar)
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

Costing (2n)T(2n+2)A where n is the number to shift by.

#### Method 2: Conditional bit checking (copy of mem)
The best use case for this is for making a copy from a memory location (non-fastvar).

32-n triggers with bitmask conditions, similar to loading immediates from memory but conditionally setting different target bits. Additional action to set the remaining bits.

Costs (32-n)T(32-n)C(32-n+1)A

#### Method 3: In-place arithmetic (mem by a constant)
1. For each bit shifted (from highest to lowest):
    1. Set the range [destination bit, source bit) to 0 using a mask. (source bit excluded)
    2. Add b0111... (destination bit = 0, followed by n ones until the source bit) with mask of b11...n in [destination bit, source bit].
    3. Repeat until source bit at position 0.
2. Set right-most n bits to 0 with a mask.

This costs (2(32-n)+1)A since you can just run all these actions in a single shared trigger.

#### Method 4: Parallel arithmetic (fastvar by a constant)
Efficient for small n, inefficient for large n.

1. Make n-1 additional copies of the value into other fastvars - 2(n-1)T(n+3)A, assume the targets are already dedicated write-only fastvars with proper masks pointing to the original fastvar with set.
2. For each copy including the original in index k:
    1. Set to 0 using repeated mask of b1...(n times) with a 0 replacing the 1 at index k. i.e. b011101110111...
    2. Do a maskless addition of b1...(n times) with a 0 replacing the 1 at index copies-k (reverse of previous step). i.e. b111011101110...
3. Add each copy back to the original. 2(n-1)T2(n-1)A

The outcome ends up being (4n-4)T(5n+1)A (?). This version is apparently quite inefficient.

#### Method comparison
[Comparison Doc](https://docs.google.com/spreadsheets/d/1FD2UyEpZN1GRMDjJnqOJFsBTKDlWfxrTn8B0_r5XA_s/edit?usp=sharing).


### Shift right
It's possible to divide by 2 by centering a small location over a large location, however I would want to avoid the use of locations if at all possible, it might be off because of map boundaries as well, plus copying the result would cost more anyway.

#### Method 1: Conditional bit checking (copy of mem)
The best use case for this is for making a copy from a memory location (non-fastvar).

32-n triggers with bitmask conditions, similar to loading immediates from memory but conditionally setting different target bits. Additional action to set the remaining bits.

Costs (32-n)T(32-n)C(32-n+1)A

#### Method 2: In-place arithmetic (mem by a constant)
Abuse the property of never dipping below zero in subtraction to bit shift efficiently.

1. Set the lowest n bits to 0.
2. For each bit shifted (from lowest to highest):
    1. Subtract b0111... (source bit = 0, followed by n ones until the destination bit) with mask of b11...n in [source bit, destination bit].
    2. Repeat until source bit at position 31.

This is a pretty effective (32-n + 1)A.


### Rotate left/right

ROL n = ROR 32 - n

#### Method 1: Conditional bit checking (copy of mem)
32T32C32A, similar to the copy method in bit shifting but all bits are accounted for.

#### Method 2: In-place arithmetic (mem)
1. Copy the least bits to a predefined fastvar with their appropriate shift. (nTnCnA)
2. Perform the most performant shift operation from above on the larger portion of the problem.
3. Set the temp fastvar to write the rotated bits back to the original value. (1T1A assuming modifier/mask/target were pre-set)

#### Method comparison
[Comparison Doc](https://docs.google.com/spreadsheets/d/1FD2UyEpZN1GRMDjJnqOJFsBTKDlWfxrTn8B0_r5XA_s/edit?usp=sharing).


## Comparisons and Branching
Comparisons with variables that require a branch need to call an additional trigger anyway, so it's best to utilize the trigger we already set up. This will require **1T1C5A** - the trigger housing the condition, the conditional statement, and 4 actions. 1 action to set the variable's comparison target address (either constant or another variable), 1 action to set the condition and comparison type (due to overlap with SetDeaths action we need to set this every time in both comparison and setting anyway), 2 actions to set the branch targets, and 1 action to self-modify the target to the true branch when the condition is met.

```
Constant/Variable >=/<=/== Variable - Condition is AtLeast, AtMost, Exactly
Constant/Variable >/</!= Variable - Branching is inverted with AtMost, AtLeast, Exactly
```

Using subtraction for >= is at least as expensive due to having to set up the original variable to subtract from(1A), subtract from it by jumping to a variable operation (1T4A), and compare it with a condition anyway(1C).

## Assigning misaligned memory
There will be cases where we need to assign stuff to memory that isn't aligned to a 32-bit boundary. In that case we may have to do bit shifting then masked assignment which will be very expensive.

Misaligned constants however will be free.

## Loading from memory
Loading from memory would be a 32T32C32A set of triggers with the bit masking to copy it to a variable. This makes it easier to manipulate and costs 1T4A to write it back. That's not to say that loading it is efficient in every case, for example bitwise and and or with assignment can be done in place.

### Load from memory + bitwise not/shr/shl
These operations can be combined, instead of writing 1 at the same position, for not we would write 0 if the source is 1. For shr/shl we would write at the shifted position.

### Load from memory + negation
Perform load from memory w/ bitwise not, add 1. 32T32C33A

## Multiplication
This would be a combination of bitwise shift left, with addition. Needs more thought.

## Additional References
- [6502 Maths](https://codebase64.org/doku.php?id=base:6502_6510_maths)
- [Reciprocal Multiplication, a tutorial](http://homepage.divms.uiowa.edu/~jones/bcd/divide.html)
- [The Entire World of Bit Twiddling Hacks](https://homolog.us/blogs/bioinfo/2014/12/04/the-entire-world-of-bit-twiddling-hacks/)
    - [Standford Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html)
    - [The Aggregate Magic Algorithms](http://aggregate.org/MAGIC/#Bit%20Reversal)
    - [JJ's Source for Low Level Binary Functions](https://jjj.de/bitwizardry/bitwizardrypage.html)
    - [HAKMEM](http://www.inwap.com/pdp10/hbaker/hakmem/hakmem.html)
