## C/C++ Standard Library
### std::srand and std::rand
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

This saves us from having to implement `rand()` ourselves. The RNG can be incremented via AIScript but AI Scripts are not run synchronously. Costs **2T2C2A**.

`srand()` can be implemented by overwriting the current random number.


### std::clock, <chrono>
elapsedTime is a low resolution clock which ticks up every 15 frames, but trivial to query compared to other timers since it is a built-in condition, may not want to use it normally however. countdownTimer ticks down at the same rate but maps may utilize this so it should be left untouched.

`0x006D0F38 replay_gameInit_randomSeed` from the replay header contains the initial random seed, which is actually the result of `std::time(0)` - the number of seconds since 1970-01-01. From here we can take the tick count from frame 1 and roughly compute (with GetTickCount()) a `std::chrono::system_clock` and provide `std::time`.

`std::clock` can simply be implemented as `frameCount * 42` or `frameCount * gameSpeedMsPerFrame[gameSpeed]` for accuracy.

The limitation is that the clock does not update while triggers are being executed. 

### Streams
fstreams can be done as an in-memory filesystem. ostream can be DisplayTextMessage. istream can be reading player sent messages (may have an issue discerning what was printed vs what is being read in for some cases).

## Windows & OS
### GetTickCount
~~`0x0051CE8C lastInputTickCount` gives `-GetTickCount()` updates every 10ms. Implementing OS level GetTickCount would be to read this and negate it w/ 32T32C33A. This is the most accurate clock we have access to for `std::chrono::steady_clock` and `std::chrono::high_resolution_clock`.~~ Unfortunately this is not usable since GetTickCount() is not synchronized between players, which would cause a desync. The alternative is to use `frameCount * gameSpeedMsPerFrame[gameSpeed]` or possibly just `frameCount * 42` assuming fastest speed.

### GetKeyState
`0x00596A18 VK_Array` gives key state for 256 VKeys. _Warning: This is client specific and needs to be synchronized with the other players somehow._

### GetCursorPos
`0x006cddc4 MousePointer` gives the cursor position. _Warning: This is client specific and needs to be synchronized with the other players somehow._

### Playing Sounds
`PlayWAV` trigger action.
