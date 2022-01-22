Originally part of [Core Design Stuff](https://github.com/heinermann/llvm-bw/wiki/Core-Design-Stuff).

## Subtraction
Deaths subtraction is unsigned. If the result of unsigned subtraction were to be below 0, then it is set to 0. To do signed subtraction below 0 you would need to add the negative instead. In order to do signed subtraction of A and B it would look like `A + ~B + 1`.

## Bitwise not
We can subtract the variable from 0xFFFFFFFF to get a bitwise not.

- `B = ~A` -> 1T5A - 1 action for setting B to 0xFFFFFFFF, 1T4A for variable op
- `A = ~A -> B = ~A; A = B` -> 2T9A (1T5A + 1T4A) - Same as above but also needs to copy B back to A. (see variable assignment)

## Negation
Since it is not possible to subtract the variable from 0 (result would be 0 because of a BW check), we need to do `~V + 1`.

- `B = -A -> B = ~A + 1` -> 1T6A - Same as bitwise not with extra addition.
- `A = -A -> B = ~A + 1; A = B` -> 2T10A (1T6A + 1T4A) - Same as above but copy B back to A.

## Bitwise and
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

## Bitwise or
Using the mask, set the target using itself as the mask.

i.e.
```
A |= B -> A = B with mask of B
A |= Constant -> A = Constant with mask of Constant
```

- `A |= Constant` -> 1A - Sets value to 0xFFFFFFFF with mask of Constant.
- `B = A | Constant` -> 1T5A - Copy A to B, apply above.
- `A |= B` -> 1T5A - Copy B to mask of SetDeaths in next trigger, set A to 0xFFFFFFFF using mask.

## Bitwise xor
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


## Bitwise shift left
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

## Bitwise shift right
It's possible to divide by 2 by centering a small location over a large location, however I would want to avoid the use of locations if at all possible, it might be off because of map boundaries as well.

Maybe [reading stuff](https://en.wikipedia.org/wiki/Division_algorithm) might help.

The straightforward way is to just use 31 triggers with bitmask conditions, similar to loading immediates from memory. This can be done in-place by operating lowest to highest bit. This costs 31T31C32A. The extra action is to set the high bit to 0 for unsigned numbers. The number of triggers decreases respectively by the number of bits being shifted.

## Rotate left/right
32T32C32A, same as bit shifting but with a looping bit.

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
