# Arma 3 Chemical warfare
###  Getting started
This mod adds chemical weapons to the game, exposure is calculated depending on several parameters such as gas strength, distance, wind direction, and (humidity).
You can find the formula here:
https://www.geogebra.org/calculator/nkrjehzb
This graph will give you a rough estimate of how long will it take for an unprotected unit to die from gas exposure, note that this calculation is assuming the gas spreads instantly.

## Customizations
You can customize several aspects of the mod and easily add in your uniforms.
### Editing gas types
Gas parameters can be edited at any time by changing the following:
`gasSarin` `gasTear` and `gasVX`
you can do this at any time by overwriting them with your personal values.
By default the gas values are:
* gasSarin = [150, 1800, 2, 60, true,0, 2];
* gasTear = [10, 60, 4, 10, true, 1, 1];
* gasVX = [150, 1800, 1, 90, false, 0, 2];

The values in the array represent in order:
1. Maximum radius
2. Time it will stay active
3. Decay value for the gas
4. Time to spread
5. Is wind affected
6. Gas type ID
7. Minimum protection

The gas ID is 0 for lethal gas, and 1 for tear gas.

***

### Adding your uniforms/masks
By default, the mod adds in 3 gas masks and utilizes Contact assets predominantly, though you can add in your uniforms anytime by adding their class name to:
* CBRN_uniformArray 
* CBRN_maskArray

If this is done in the `init.sqf` file then they will be recognized, else you have to call the `setupUniforms` functions:
* `[CBRN_uniformArray,CBRN_maskArray] call CBRN_fnc_setupUniforms;`

Example: We want to add "myUniform" and "myGoggles" to the recognized uniforms, we can do this by writing (in the init file):

In the init.sqf file:
CBRN_uniformArray = ["myUniform"];

CBRN_maskArray = ["myGoggles"];


They will now be integrated in the recognized protective gear.

Else if you want it to add stuff on the fly use:

`[["uniform1","uniform2"],["mask1","mask2"]] call CBRN_fnc_setupUniforms;`

This will add 2 uniforms and 2 masks to the protected equipment list

***

### Creating custom areas
You can create areas at any time by spawning the `makeGasArea` function.
Use the following parameters:
1. Position
2. Gas array
3. Logic (optional)

Example: [position player, gasSarin] **spawn** CBRN_fnc_makeGasArea;

***

### Managing the AI
The AI will react to gas and will flee to a safe shelter, you can prevent them from moving either by ticking the **Ignore chemicals** checkbox in the group or by typing 
* group setVariable ["ignoreCBRN", true];

_Curators have special functions for this._