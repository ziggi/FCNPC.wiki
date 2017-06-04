[Home](Home) ▸ **Natives**

# Global
#### <a name="fcnpc_setupdaterate">FCNPC_SetUpdateRate`(rate)`</a>
> * **Parameters:**
>   * `rate`: The time in ms the NPCs update.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. A rate < `0` was given.
> * **Notes:**
>   * Defaults to `50` if not set manually in any script.
>   * A value < `5` will act as `5`, since the SA-MP server has a sleep time of 5ms.
>   * Actions that will happen every update: on foot and in vehicle driver and passenger synchronisation, processing death and death in vehicles, hydra thrust angle, setting NPC position when a passenger in a vehicle, aiming and [weapon states](http://wiki.sa-mp.com/wiki/Weapon_States).
>   * Some actions will happen every 5ms regardless of the update rate: processing playback, nodes, movement, aiming data, entering and exiting vehicles, vehicle and object surfing, reloading, shooting and melee attacks.

>   * If you change this in one of your running scripts, it will change in every other running script as well. In other words, this is a global value.

Set the update rate at which the plugin should [update](./Callbacks#onupdate) every NPC.

#### <a name="fcnpc_initmapandreas">FCNPC_InitMapAndreas`(address)`</a>
> * **Parameters:**
>   * `address`: The address returned by [MapAndreas_GetAddress](http://forum.sa-mp.com/showpost.php?p=3130004&postcount=153).
> * **Return values:**
>   * `1`: The function executed successfully. The NPCs can now use MapAndreas.
>   * `0`: The function failed to execute. MapAndreas is not inited and therefore the given address was `0`. Use [MapAndreas_Init](http://forum.sa-mp.com/showthread.php?t=275492) first.
> * **Notes:**
>   * The NPCs can't use MapAndreas if not set manually in any script.
>   * If you change this in one of your running scripts, it will change in every other running script as well. In other words, this is a global value.

Stores the memory address of MapAndreas in the FCNPC plugin so that the map data doesn't have to be loaded a second time and is only present in MapAndreas.

# General
#### <a name="fcnpc_create">FCNPC_Create`(name[])`</a>
> * **Parameters:**
>   * `name[]`: The playername the NPC should have. See [SetPlayerName](http://wiki.sa-mp.com/wiki/SetPlayerName) for any restrictions.
> * **Return values:**
>   * `Valid playerid`: The function executed successfully.
>   * `INVALID_PLAYER_ID`: The function failed to execute. An invalid name was given, or there was already another player connected with the given name, or the server was full, or `maxnpc` in `server.cfg` was reached.

Connect an NPC to the server.

#### <a name="fcnpc_destroy">FCNPC_Destroy`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to destroy.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not online, or the playerid given was not an NPC.

Disconnect an NPC from the server.

#### <a name="fcnpc_spawn">FCNPC_Spawn`(npcid, skinid, Float:x, Float:y, Float:z)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to spawn.
>   * `skinid`: The ID of the [skin](http://wiki.sa-mp.com/wiki/Skins) the NPC should use.
>   * `Float:x`: The X coordinate to position the NPC at.
>   * `Float:y`: The Y coordinate to position the NPC at.
>   * `Float:z`: The Z coordinate to position the NPC at.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not online, or the playerid given was not an NPC, or the NPC is already spawned.
> * **Notes:**
>   * The NPC will have `100.0` health, `0.0` armour, [weapon](http://wiki.sa-mp.com/wiki/Weapons) `Fist` with ammo `0` and ammoInClip `0`, [special action](http://wiki.sa-mp.com/wiki/SpecialActions) `SPECIAL_ACTION_NONE` and [player state](http://wiki.sa-mp.com/wiki/Playerstates) `PLAYER_STATE_ONFOOT`.
>   * If the NPC has already been spawned a **first** time or is dead, use [FCNPC_Respawn](#fcnpc_respawn) instead.

Spawn an NPC for the **first** time.

#### <a name="fcnpc_respawn">FCNPC_Respawn`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to respawn.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not online, or the playerid given was not an NPC, or the NPC is not yet spawned a **first** time.
> * **Notes:**
>   * If the NPC was previously dead, his health will be reset to `100.0` and his armour to `0.0`. If not, his health and armour will not change.
>   * The NPC will respawn on the position he is currently at, face the angle he has currently and perform the [special action](http://wiki.sa-mp.com/wiki/SpecialActions) he is performing currently.
>   * If the NPC was previously playing back a recording, it will be briefly paused and be then resumed again.
>   * The NPC's [player state](http://wiki.sa-mp.com/wiki/Playerstates) will be reset to `PLAYER_STATE_ONFOOT` no matter what. If he was previously in a vehicle, he will be put back in that vehicle on the seat he was previously and his [player state](http://wiki.sa-mp.com/wiki/Playerstates) will be set to `PLAYER_STATE_DRIVER` or `PLAYER_STATE_PASSENGER` accordingly. He will also assume the position and facing angle of the vehicle.
>   * If the NPC has not yet been spawned a **first** time, use [FCNPC_Spawn](#fcnpc_spawn) instead.

Respawn an NPC.

#### <a name="fcnpc_kill">FCNPC_Kill`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to kill.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not online, or the playerid given was not an NPC, or the NPC is already dead.
> * **Notes:**
>   * The killerid will be `INVALID_PLAYER_ID` and the [reason](http://wiki.sa-mp.com/wiki/Weapons) will be `Suicide`.
>   * The NPC will stop aiming, his [player state](http://wiki.sa-mp.com/wiki/Playerstates) will be set to `PLAYER_STATE_WASTED`, his [keys](http://wiki.sa-mp.com/wiki/Keys) will be set to `KEY_NONE` and the his velocity will be set to `0.0, 0.0, 0.0`.
>   * If the NPC was previously playing back a recording, it will be stopped and [OnFinishPlayback](./Callbacks#onfinishplayback) will be called. The NPC's [keys](http://wiki.sa-mp.com/wiki/Keys) will be reset to `KEY_NONE` again and the NPC's velocity will be reset to `0.0, 0.0, 0.0` again.
>   * If the NPC was previously playing back a node, it will be stopped and [OnFinishNode](./Callbacks#onfinishnode) will be called. The NPC's [keys](http://wiki.sa-mp.com/wiki/Keys) will be reset to `KEY_NONE` again and the NPC's velocity will be reset to `0.0, 0.0, 0.0` again.

Kill an NPC.

# Checks
#### <a name="fcnpc_isspawned">FCNPC_IsSpawned`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to check.
> * **Return values:**
>   * `1`: The function executed successfully. The NPC is spawned.
>   * `0`:
>     * The function executed successfully. The NPC is not spawned.
>     * The function failed to execute. An invalid playerid was given, or the playerid given was not online, or the playerid given was not an NPC.

Checks whether an NPC is spawned.

#### <a name="fcnpc_isdead">FCNPC_IsDead`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to check.
> * **Return values:**
>   * `1`: The function executed successfully. The NPC is dead.
>   * `0`:
>     * The function executed successfully. The NPC is not dead.
>     * The function failed to execute. An invalid playerid was given, or the playerid given was not online, or the playerid given was not an NPC.

Checks whether an NPC is dead ([player state](http://wiki.sa-mp.com/wiki/Playerstates) == `PLAYER_STATE_WASTED`).

#### <a name="fcnpc_isvalid">FCNPC_IsValid`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to check.
> * **Return values:**
>   * `1`: The function executed successfully. The given ID is a valid playerid, is online and is an NPC.
>   * `0`: The function executed successfully. The given ID is an invalid playerid, or the playerid given is not online, or the playerid given is not an NPC.

Checks whether a given ID is a valid NPC.

#### <a name="fcnpc_isstreamedin">FCNPC_IsStreamedIn`(npcid, forplayerid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to check.
>   * `forplayerid`: The ID of the player to check.
> * **Return values:**
>   * `1`: The function executed successfully. The NPC is streamed in for the given player.
>   * `0`:
>     * The function executed successfully. The NPC is not streamed in for the given player.
>     * The function failed to execute. An invalid playerid was given, or the playerid given was not online, or the playerid given was not an NPC, or the forplayerid given was invalid, or the forplayerid given was not online, or the given forplayerid is the NPC.

Checks whether an NPC is streamed in for the given player.

#### <a name="fcnpc_isstreamedinforanyone">FCNPC_IsStreamedForAnyone`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to check.
> * **Return values:**
>   * `1`: The function executed successfully. The NPC is streamed in for at least one player.
>   * `0`:
>     * The function executed successfully. The NPC is not streamed in for any player.
>     * The function failed to execute. An invalid playerid was given, or the playerid given was not online, or the playerid given was not an NPC.

Checks whether an NPC is streamed in for any player.

# Animations
#### <a name="fcnpc_setanimation">FCNPC_SetAnimation`(npcid, animationid, Float:fDelta = 4.1, loop = 0, lockx = 1, locky = 1, freeze = 0, time = 1)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to set the animation of.
>   * `animationid`: The ID of the animation.
>   * `Float:fDelta`: The speed to play the animation.
>   * `loop`: If set to 1, the animation will loop. If set to 0, the animation will play once.
>   * `lockx`: If set to 0, the player is returned to their old X coordinate once the animation is complete (for animations that move the player such as walking). 1 will not return them to their old position.
>   * `locky`: Same as above but for the Y axis. Should be kept the same as the previous parameter.
>   * `freeze`: Setting this to 1 will freeze the player at the end of the animation. 0 will not.
>   * `time`: Timer in milliseconds. For a never-ending loop it should be 0.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not an NPC.

Sets animation to NPC by changing sync data. Animation is replayed after restreaming. Needs to use FCNPC_ResetAnimation (with small delay) before replay the current animation.

#### <a name="fcnpc_setanimationbyname">FCNPC_SetAnimationByName`(npcid, name[], Float:fDelta = 4.1, loop = 0, lockx = 1, locky = 1, freeze = 0, time = 1)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to set the animation of.
>   * `name[]`: The name of the animation. Mask: `LIBNAME:ANIMNAME` (ex: `PED:WALK_DRUNK`).
>   * `Float:fDelta`: The speed to play the animation.
>   * `loop`: If set to 1, the animation will loop. If set to 0, the animation will play once.
>   * `lockx`: If set to 0, the player is returned to their old X coordinate once the animation is complete (for animations that move the player such as walking). 1 will not return them to their old position.
>   * `locky`: Same as above but for the Y axis. Should be kept the same as the previous parameter.
>   * `freeze`: Setting this to 1 will freeze the player at the end of the animation. 0 will not.
>   * `time`: Timer in milliseconds. For a never-ending loop it should be 0.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not an NPC.

Sets the animation to the NPC by changing sync data. Animation is replayed after restreaming. Needs to use FCNPC_ResetAnimation (with small delay) before replay the current animation.

#### <a name="fcnpc_resetanimation">FCNPC_ResetAnimation`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to reset the animation of.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not an NPC.

Resets the animation to the NPC by changing the sync data.

#### <a name="fcnpc_getanimation">FCNPC_GetAnimation`(npcid, &animationid = 0, &Float:fDelta = 4.1, &loop = 0, &lockx = 1, &locky = 1, &freeze = 0, &time = 1)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to get the animation of.
>   * `&animationid`: The name of the animation. Mask: `LIBNAME:ANIMNAME` (ex: `PED:WALK_DRUNK`).
>   * `&Float:fDelta`: The speed to play the animation.
>   * `&loop`: If set to 1, the animation will loop. If set to 0, the animation will play once.
>   * `&lockx`: If set to 0, the player is returned to their old X coordinate once the animation is complete (for animations that move the player such as walking). 1 will not return them to their old position.
>   * `&locky`: Same as above but for the Y axis. Should be kept the same as the previous parameter.
>   * `&freeze`: Setting this to 1 will freeze the player at the end of the animation. 0 will not.
>   * `&time`: Timer in milliseconds. For a never-ending loop it should be 0.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not an NPC.

Gets the animation from the NPC sync data.

#### <a name="fcnpc_applyanimation">FCNPC_ApplyAnimation`(npcid, animlib[], animname[], Float:fDelta = 4.1, loop = 0, lockx = 1, locky = 1, freeze = 0, time = 1)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to set the animation of.
>   * `animlib[]`: The animation library from which to apply an animation.
>   * `animname[]`: The name of the animation to apply, within the specified library.
>   * `Float:fDelta`: The speed to play the animation.
>   * `loop`: If set to 1, the animation will loop. If set to 0, the animation will play once.
>   * `lockx`: If set to 0, the player is returned to their old X coordinate once the animation is complete (for animations that move the player such as walking). 1 will not return them to their old position.
>   * `locky`: Same as above but for the Y axis. Should be kept the same as the previous parameter.
>   * `freeze`: Setting this to 1 will freeze the player at the end of the animation. 0 will not.
>   * `time`: Timer in milliseconds. For a never-ending loop it should be 0.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not an NPC.

Sends the RPC packets to the streamed players, works like ApplyAnimation (should be recalled after restreaming).

#### <a name="fcnpc_clearanimations">FCNPC_ClearAnimations`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to clear the animations of.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not an NPC.

Clears all animations for the given player by sending RPC packet to the streamed players, works like ClearAnimations.