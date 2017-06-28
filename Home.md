Everything in the plugin is prefixed with `FCNPC_`.<br />
Questions can be asked in the [forum thread](http://forum.sa-mp.com/showthread.php?t=428066), or in the [Russian forum thread](http://forum.sa-mp.com/showthread.php?t=602965).
* [Definitions](./Definitions)
* [Callbacks](./Callbacks)
* [Natives](./Natives)

## Requirements
* A [samp version](https://www.sa-mp.com/download.php) which is compatible with the latest FCNPC version.
* Optionally, [MapAndreas v1.2.1](http://forum.sa-mp.com/showthread.php?t=275492).
* Optionally, [foreach](https://github.com/Open-GTO/foreach), to add the ability to use: `foreach (new npcid : FCNPC)`.

## Download
The latest version can be found on the [releases page](/ziggi/FCNPC/releases).

## Installation
* Create a `plugins` folder in the root of the server directory if one does not already exist.
* Put the `fcnpc.dll` file (for Windows) or the `fcnpc.so` file (for Linux) in the `plugins` folder.
* Add a `plugins` line in the `server.cfg` file if one does not already exist.
* Add `fcnpc` (for Windows) or `fcnpc.so` (for Linux) to that line. If there is already another plugin on that line separate the plugins by using a space between them.
* Put the `FCNPC.inc` file in the `pawno/include` folder.
* Put `#include <FCNPC>` in the filterscript/gamemode you want to use the plugin in.
* If your NPCs will use MapAndreas, initialize MapAndreas as follows if not done already. If your script is a gamemode, put the following lines under [OnGameModeInit](http://wiki.sa-mp.com/wiki/OnGameModeInit). If it is a filterscript, put them under [OnFilterScriptInit](http://wiki.sa-mp.com/wiki/OnFilterScriptInit).
```Pawn
MapAndreas_Init(MAP_ANDREAS_MODE_FULL);
FCNPC_InitMapAndreas(MapAndreas_GetAddress());
```
* Declare the following callbacks in all the scripts you want to use this plugin and make sure they return the correct value, if not done already. Otherwise erroneous damage values will occur and NPCs will take more damage than normal!
```Pawn
public OnPlayerGiveDamage(playerid, damagedid, Float: amount, weaponid, bodypart)
{
	return 0; //0 allows this callback to be called in other scripts.
}

public OnPlayerTakeDamage(playerid, issuerid, Float: amount, weaponid, bodypart)
{
	return 0; //0 allows this callback to be called in other scripts.
}

public OnPlayerWeaponShot(playerid, weaponid, hittype, hitid, Float:fX, Float:fY, Float:fZ)
{
	return 1; //1 allows the bullet to cause damage.
}

public OnPlayerStreamIn(playerid, forplayerid)
{
	return 1; //Return value is not important here
}

public OnPlayerStreamOut(playerid, forplayerid)
{
	return 1; //Return value is not important here
}
```

## FCNPC Developers
If you would like to help develop this plugin, you need to download the sources and build the project.
### Sources
To download the sources, use the following git command:
```bash
git clone --recursive https://github.com/ziggi/FCNPC.git
```
Note the use of the `--recursive` argument, because this repository contains submodules.

### Building
To build the project you can use [Visual Studio](https://www.visualstudio.com/). To generate the project you can use [CMake](https://cmake.org/).<br />
On Windows, execute the following commands. This example is for Visual Studio 15 2017:
```bash
cd FCNPC
mkdir build
cd build
cmake .. -G "Visual Studio 15 2017"
```

On Linux, execute the following commands:
```bash
cd FCNPC
mkdir build
cd build
cmake ..
make
```