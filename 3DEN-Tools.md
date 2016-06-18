#### What is it?

Script tools that allows to create standard scenario assets quick.

#### Getting Started

1.  Create new scenario in 3DEN
2. Install dzn_tSFramework to mission folder
3. Re-load the scenario
4. Open console by pressing `~` key or via menu (`Tools - Debug Console`)
5. Paste code: `[] execVM "init3DEN.sqf"` and click `Local Exec`
6. After notification appeared - use `Ctrl + Space` keys to open 3DEN Tools menu

#### Tools
##### Units: Add NATO/RuAF Squad
Creates squad of 9 men, set name and rank for each of them. Make group playable and sets Behavior to 'Safe'.

##### DynAI: Add Zone
Creates dzn_dynai_core object (if absent), create GameLogic (synchronized with dzn_dynai_core) and synchronized trigger.

##### DynAI: Add CQB Behavior
Applies DynAI's CQB behavior to units. Select units and call this action to create synchrnozied GameLogic.

##### DynAI: Add Response Behavior
Applies DynAI's Group Response behavior to units. Select units and call this action to create synchrnozied GameLogic.

##### Gear: Add Kit Logic
Applies dzn_gear kits to units. Select units and call this action to create synchrnozied dzn_gear GameLogic.

##### tSF: Configure Scenario
Configures mission settings with defaults (respawn = Custom Position, disable ai, etc.).

##### tSF: Add Zeus
Creates Zeus Game Master module (#adminLogged, all addons).

##### tSF: Add Base Trigger
Creates baseTrg trigger for tSF's Mission Conditions module.

##### tSF: Add CCP
Creates tsf_CCP and linked trigger for tSF's CCP module