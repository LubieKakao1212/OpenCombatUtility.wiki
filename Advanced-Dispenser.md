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

