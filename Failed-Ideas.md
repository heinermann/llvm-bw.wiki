## Switches
Switches have the ability to set/reset/toggle/randomize any bits. This can be useful and I'd like to fit it in somehow. It may require reserving 32 switches.

Since we have the mask now, we can compare and set bits individually, making switches useless (except for invoking RNG increments).

## Locations
It's possible to do `(A + B) / 2` in a single action by utilizing locations. The only restriction is that the values will lock to the map bounds, and the fact that it utilizes a location which may actually make it more expensive than the 31-trigger bitwise shift right. This may be circumvented by using inverted locations however.

Unfortunately copying variables to and reading the result will cost more than the addition and division algorithms from earlier.
