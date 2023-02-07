### **Overview**
DPS is something that is previously exclusive to manual calculations and Google Sheets which have a bad interface for programmatic applications.
With this, if you have properly initialized a weapon in the API and(optionally) set up the activity/player PL along with the enemy type you can call the dps function and get data back in sub 2 ms at the high end.

Python: `WeaponInterface.get_dps(bool)`

JavaScript: `getWeaponDps(bool)`

### Input arguments
* `use_rpl`: RPL aka recommended power level is a multiplier applied to basically everything in the damage pipeline for the game, removing it make activities more comparable to each other but including it gives actual in-game values.

### Output fields
* `dps_per_mag`: An array of floats that represent the dps at the end of that mag(includes time/dmg of previous mags)
* `time_damage_data`: Array of tuples with the first index being the time of dmg event with the second being the amount of damage for that event (ideal for graphing)
* `total_damage`: sometimes a more insightful metric for boss damage than dps and is just the sum of all dmg
* `total_time`: how long it took to empty reserves
* `total_shots`: the amount of *ammo* fired, weapons like fusions only increment this number by 1

Backend:
On every shot, all buffs are re-evaluated as would be done in game. Depending on how some perks are setup they can add more damage events to the `time_damage_data` and if a weapon has a delayed explosion, that will also split the event to account for the proper timings.