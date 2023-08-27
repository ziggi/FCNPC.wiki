## Requirements
* A [SA-MP version](https://www.sa-mp.com/download.php) which is compatible with the latest FCNPC version. Both the latest non-0.3.DL SA-MP version and the latest 0.3.DL SA-MP version are supported.
* Optionally, [foreach](https://github.com/Open-GTO/foreach) (include it before `FCNPC`), to add the ability to use: `foreach (new npcid : FCNPC)`.

## Download
The latest version can be found on the [releases page](/ziggi/FCNPC/releases) for both the latest non-0.3.DL SA-MP version and the latest 0.3.DL SA-MP version.

## Migration from 1.8.6 to 2.0.6
Just update your FCNPC.inc and change some callbacks and functions to a new look. You can see all reworked callbacks and functions [here](https://github.com/ziggi/FCNPC/releases/tag/v2.0.0-rc.1) (breaking changes section).

## Installation
* Add a `maxnpc` line in the `server.cfg` file if one does not already exist and set it to the maximum amount of NPCs you want. Make sure it is not more than `maxplayers`, else increase that value.
* Create a `plugins` folder in the root of the server directory if one does not already exist.
* Put the `FCNPC.dll` file (for Windows) or the `FCNPC.so` file (for Linux) in the `plugins` folder if you're using the non-0.3.DL SA-MP version, otherwise put the `FCNPC-DL.dll` file (for Windows) or the `FCNPC-DL.so` file (for Linux) in the `plugins` folder if you're using the 0.3.DL SA-MP version.
* Add a `plugins` line in the `server.cfg` file if one does not already exist.
* Add `FCNPC` (for Windows) or `FCNPC.so` (for Linux) to that line if you're using the non-0.3.DL SA-MP version, otherwise add `FCNPC-DL` (for Windows) or `FCNPC-DL.so` (for Linux) to that line if you're using the 0.3.DL SA-MP version. If there is already another plugin on that line, separate the plugins by using a space between them.
* Put the `FCNPC.inc` file in the `pawno/include` folder. It supports both the non-0.3.DL SA-MP version and the 0.3.DL SA-MP version.
* Put `#include <FCNPC>` in the filterscript/gamemode you want to use the plugin in.
* Enable [lag compensation](http://wiki.sa-mp.com/wiki/Lag_Compensation) in `server.cfg` if not done already. This is to ensure that [OnPlayerWeaponShot](http://wiki.sa-mp.com/wiki/OnPlayerWeaponShot) will be called, and as a result NPC vehicle damage will work.
* If your NPCs will use MapAndreas, initialize MapAndreas in your gamemode by putting the following line under [OnGameModeInit](http://wiki.sa-mp.com/wiki/OnGameModeInit) if not done already. You also don't need to load the MapAndreas plugin separately in `server.cfg`, since FCNPC loads this automatically!
```Pawn
MapAndreas_Init(MAP_ANDREAS_MODE_FULL);
```
* If your NPCs will use ColAndreas, initialize ColAndreas in your gamemode by putting the following line under [OnGameModeInit](http://wiki.sa-mp.com/wiki/OnGameModeInit) if not done already. You also don't need to load the ColAndreas plugin separately in `server.cfg`, since FCNPC loads this automatically!
```Pawn
CA_Init();
```

## Simplest Example Script
This example filterscript creates an NPC named `FirstNPC` and spawns him at the center of the map. More advanced examples can be found [here](../tree/master/sampsvr_files/filterscripts).
```Pawn
#define FILTERSCRIPT
#include <a_samp>
#include <FCNPC>

new myFirstNPC = INVALID_PLAYER_ID;

#if defined FILTERSCRIPT
public FCNPC_OnInit()
{
	myFirstNPC = FCNPC_Create("FirstNPC");
	FCNPC_Spawn(myFirstNPC, 0, 0.0, 0.0, 3.1);
	return 1;
}

public OnFilterScriptExit()
{
	FCNPC_Destroy(myFirstNPC);
	myFirstNPC = INVALID_PLAYER_ID;
	return 1;
}
#endif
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
On Windows, execute the following commands:
```bash
cd FCNPC
mkdir build
cd build
cmake .. -A Win32
```

On Linux, execute the following commands:
```bash
cd FCNPC
mkdir build
cd build
cmake ..
make
```