### Description
***
Repulsor is a device which can be used to pull, push or move entities around. It requires power to operate. See [Version Differences](https://github.com/LubieKakao1212/OpenCombatUtility/wiki#1122) for more info

### Repulsor component methods
***
All methods return either true when no errors occur or false and error message

Methods:
- `recalibrate(modeId:sring)` / `recalibrateByIdx(mode:int)`  
  - 0 / `opencu:repulsor` - point pulse, pushes or pulls Entities relative to a point  
  - 1 / `opencu:vector` - vector pulse, pushes Entities in a specific direction  
  - 2 / `opencu:stasis` - stasis pulse, slows down Entities in range 

- `setRadius(radius:number)` sets the radius of each pulse, increased radius increases power usage

- `setForce(force:number)` sets the force of each pulse, increased force increases power usage
  - -1 < force < 1
  - negative force pulls instead of pushing in point mode <br/>
  - negative force inverts direction in vector mode

- `setVector(x:number, y:number, z:number)` sets direction vector, direction vector will be normalized, only has effect in vector mode
- `pulse(x:number, y:number, z:number)` executes pulse with x, y, z offset


### Until 1.3.1:
---

Recalibration:
- Recalibration also resets pulse parameters
- `recalibrateByIdx(mode:int)` was `recalibrate(mode:int)`
- `recalibrate(modeId:sring)` was `recalibrateById(modeId:sring)`

Filter settings:
- Filter settings persist recalibration <br/>
- `addToFilter(name:string)` adds specified name to filter <br/>
- `removeFromFilter(name:string)` removes specified name from filter <br/>
- `getFilter()` returns list of names in the filter <br/>
- `setWhitelist(name:string)` changes behaviour of filter <br/>
  - false - only Entities with name NOT on filter list will be affected (default) <br/>
  - true - only Entities with name on filter list will be affected
