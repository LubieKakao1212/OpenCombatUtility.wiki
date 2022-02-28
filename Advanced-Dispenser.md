## Dispenser Types
***
`Dropper` always shoots items, can only set aim

`Dispenser` can only set aim

`Dispenser (Tier 2)`

`Dispenser (Tier 3)`


## Advanced Dispenser Methods
***
`aim(yaw:number, pitch:number)` sets target aim for the dispenser

`isAligned(): bool` returns if dispenser is aligned i.e. current aim is equa to target aim

`aimpingStatus(): number` returns angle between current aim and target aim

`setForce(force:number): bool, string` sets current force, returns false and error message if given value was to high or to low, otherwise false

`setSpread(spread:number): bool, string`  sets current spread, returns false and error message if given value was to high or to low, otherwise false

`getMinSpread(): number` returns minimum aplicable spread

`getMaxSpread(): number` returns maximum aplicable spread

`dispense()` dispenses an item from inventory

