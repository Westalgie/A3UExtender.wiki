# Utility Functions

### Spawn trader mission
Spawns a trader mission on a new save

    [] remoteExec ["SCRT_fnc_trader_prepareTraderQuest", 2];

### Export Crate To Arms Dealer
Grabs all the weapons out of a crate, grabs mags for them, then puts it into a formatted config array for the arms dealer (returns into your clipboard)

    [_target, "modPrefix", "categoryPrefix"] call A3U_fnc_exportCrate;

You can also have multiple crates and do this to export them one at a time

    //crate 1
    this addAction ["copy", {[(_this select 0), "RHS", "Rifles"] call A3U_fnc_exportCrate}];
    //crate 2
    this addAction ["copy", {[(_this select 0), "RHS", "Sniper Rifles"] call A3U_fnc_exportCrate}];

### Export Pylon Loadout For Config
_**(As of 10.2.2)**_

Grabs the current pylon loadout of an air vehicle and exports it for config (returns into your clipboard)

    [_target] call A3U_fnc_exportPylons;

### Draw cargo seats of vehicles, with index
(doesn't always work with sci-fi modded vehicles, due to weird setups)

    [cursorObject] call A3U_fnc_logisticsGrabSeats;

### Logging
    ["Message", _fncPath] call A3U_fnc_log;

### cfgPatches check
    ["cfgPatchesClass"] call A3U_fnc_hasAddon;

**Alternate Syntax**

    [["cfgPatchesClass1", "cfgPatchesClass2"]] call A3U_fnc_hasAddon;

### Weight Test
Logs occurence of each value over 10000 iterations

    [_values, _weights] call A3U_fnc_weightTest;

### Change player faction money/hr
Changes player's faction money and hr (takes effect immediately but ui won't update untill next tick)

    [0,0] remoteExec ["A3A_fnc_resourcesFIA",2]; //1 param - hq, 2 param - money

### Debug rivals
Sets up the rivals, and reveals their location on the commander menu

    [] remoteExecCall ["SCRT_fnc_rivals_activate", 2];
    [10000] call SCRT_fnc_rivals_addProgressToRivalsLocationReveal;