## Description
Advanced Dispenser is highly configurable extension of the vanilla dispenser. Composes of a Dispenser Frame block, and a "dispenser" item which needs to be put inside the GUI of the dispenser.
It requires power to operate. See [Version Differences](https://github.com/LubieKakao1212/OpenCombatUtility/wiki#1122) for more info

## Dispenser Types
***
`Dropper` always shoots items, can only set aim

`Dispenser` can only set aim

`Dispenser (Tier 2)`

`Dispenser (Tier 3)`


## Advanced Dispenser Methods
***
`aim(yaw:number, pitch:number)` sets target aim for the dispenser

`isAligned(): bool` returns true if current aim is equal to target aim

`aimingStatus(): number` returns angle between current aim and target aim

`setForce(force:number): bool, string` sets current force, returns false and an error message if given value was too high or too low, otherwise true

`setSpread(spread:number): bool, string`  sets current spread, returns false and an error message if given value was too high or too low, otherwise true

`getMinSpread(): number` returns minimum aplicable spread

`getMaxSpread(): number` returns maximum aplicable spread

`dispense()` dispenses an item from inventory

## NBT based dispenser configuration
***
This feature is not available in 1.12.2

Any item with a specific nbt tag will be recognised as a dispenser.

Required nbt structure:
- Dispenser
  - Mapping: String
  - Spread: double or an array containing two doubles
  - Force: double
  - Speed: double

Avialable mappings:
- opencu:dispenser
- opencu:dropper

Spread can be constant (double) or configurable (double array)

Speed is alignment speed in degrees per second
