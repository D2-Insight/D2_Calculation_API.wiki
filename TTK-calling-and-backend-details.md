Ttk calculations most of the time are straight forward but what this api helps you with is variables in this, no matter the trait buff the weapon is receiving it will be handled appropriatly in a pvp enviroment. As an example is a guardian with a 25 over shield with the perk over under, after the shield is broken the perk buff will stop applying in the calcuation. Another example is quicksilver storm for bodyshot ttk, 10 shots don't kill but with the rocket that can be changed so that will also be taken into account.

Python: `WeaponInterface.get_ttk(float)`

Javascript: `getWeaponTtk(float).data`

Input arguments:
* `overshield`: a float that tells the calculator how much overshield the opposing guardian has

Output data:
* Returns an array of 11 structs called `ResillienceSummary` (one for each resillience value)
* Each `ResillienceSummary` has 3 fields `value`, `body_ttk` and `optimal_ttk`
* `value`: The resilience value this summary is referencing
* `body_ttk`: Contains two fields, `bodyshots` as an int for how many shots it took to kill and `time_taken` for the actuall ttk
* `optimal_ttk`: `headshots` and `bodyshots` are both integers telling you how many of each is needed for optimal, `time_taken` for the actuall ttk and `all_crit_range` as a flot for telling you if you hit all crits how far away could you achieve optimal ttk