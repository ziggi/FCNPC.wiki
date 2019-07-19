[Home](Home) ▸ **Natives**

# THIS SECTION WILL BE COMPLETED ONCE FCNPC 2.0 IS STABLE AND IS RELEASED, TO PREVENT DOING WORK TWICE, SINCE A LOT HAS CHANGED FOR THAT VERSION

# Global

#### <a name="fcnpc_settickrate">FCNPC_SetTickRate`(rate)`</a>
> * **Parameters:**
>   * `rate`: The time in ms the plugin updates.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. A rate < `0` was given.
> * **Notes:**
>   * Defaults to `5` if not set manually in any script.
>   * The plugin uses this value to keep track of the time passed. Therefore it has to be the same as the SA-MP server [sleep time](http://wiki.sa-mp.com/wiki/Server.cfg) set in `server.cfg`.
>   * If you change this in one of your running scripts, it will change in every other running script as well. In other words, this is a global value.

Set the tick rate at which the plugin should update.
***

#### <a name="fcnpc_gettickrate">FCNPC_GetTickRate`()`</a>
> * **Parameters:** This function has no parameters.
> * **Return values:** The tick rate.

Get the tick rate set in [FCNPC_SetTickRate](#fcnpc_settickrate).
***

#### <a name="fcnpc_setupdaterate">FCNPC_SetUpdateRate`(rate)`</a>
> * **Parameters:**
>   * `rate`: The time in ms the NPCs update.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. A rate < `0` was given.
> * **Notes:**
>   * Defaults to `50` if not set manually in any script.
>   * A value < the plugin [update time](#fcnpc_settickrate) in ms will act as the plugin update time.
>   * Some actions will still happen every plugin tick regardless of the update rate.
>   * If you change this in one of your running scripts, it will change in every other running script as well. In other words, this is a global value.

Set the update rate at which the plugin should [update](./Callbacks#fcnpc_onupdate) every NPC.
***

#### <a name="fcnpc_getupdaterate">FCNPC_GetUpdateRate`()`</a>
> * **Parameters:** This function has no parameters.
> * **Return values:** The update rate.

Get the update rate set in [FCNPC_SetUpdateRate](#fcnpc_setupdaterate).
***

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

Connect an NPC to the server. Or, if an NPC are already connected to the server, returns his ID.
***

#### <a name="fcnpc_destroy">FCNPC_Destroy`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to destroy.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not online, or the playerid given was not an NPC.

Disconnect an NPC from the server.
***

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
***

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
***

#### <a name="fcnpc_kill">FCNPC_Kill`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to kill.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not online, or the playerid given was not an NPC, or the NPC is already dead.
> * **Notes:**
>   * The killerid will be `INVALID_PLAYER_ID` and the [reason](http://wiki.sa-mp.com/wiki/Weapons) will be `Suicide`.
>   * The NPC will stop aiming, his [player state](http://wiki.sa-mp.com/wiki/Playerstates) will be set to `PLAYER_STATE_WASTED`, his [keys](http://wiki.sa-mp.com/wiki/Keys) will be set to `KEY_NONE` and the his velocity will be set to `0.0, 0.0, 0.0`.
>   * If the NPC was previously playing back a recording, it will be stopped and [OnFinishPlayback](./Callbacks#fcnpc_onfinishplayback) will be called. The NPC's [keys](http://wiki.sa-mp.com/wiki/Keys) will be reset to `KEY_NONE` again and the NPC's velocity will be reset to `0.0, 0.0, 0.0` again.
>   * If the NPC was previously playing back a node, it will be stopped and [OnFinishNode](./Callbacks#fcnpc_onfinishnode) will be called. The NPC's [keys](http://wiki.sa-mp.com/wiki/Keys) will be reset to `KEY_NONE` again and the NPC's velocity will be reset to `0.0, 0.0, 0.0` again.

Kill an NPC.

# Checks
#### <a name="fcnpc_isspawned">FCNPC_IsSpawned`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to check.
> * **Return values (bool):**
>   * `true`: The function executed successfully. The NPC is spawned.
>   * `false`:
>     * The function executed successfully. The NPC is not spawned.
>     * The function failed to execute. An invalid playerid was given, or the playerid given was not online, or the playerid given was not an NPC.

Checks whether an NPC is spawned.
***

#### <a name="fcnpc_isdead">FCNPC_IsDead`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to check.
> * **Return values (bool):**
>   * `true`: The function executed successfully. The NPC is dead.
>   * `false`:
>     * The function executed successfully. The NPC is not dead.
>     * The function failed to execute. An invalid playerid was given, or the playerid given was not online, or the playerid given was not an NPC.

Checks whether an NPC is dead ([player state](http://wiki.sa-mp.com/wiki/Playerstates) == `PLAYER_STATE_WASTED`).
***

#### <a name="fcnpc_isvalid">FCNPC_IsValid`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to check.
> * **Return values (bool):**
>   * `true`: The function executed successfully. The given ID is a valid playerid, is online and is an NPC created by FCNPC.
>   * `false`: The function executed successfully. The given ID is an invalid playerid, or the playerid given is not online, or the playerid given is not an NPC created by FCNPC.

Checks whether a given ID is a valid NPC. This function returns 0 in `OnPlayerConnect` for newly created NPC.
***

#### <a name="fcnpc_isstreamedin">FCNPC_IsStreamedIn`(npcid, forplayerid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to check.
>   * `forplayerid`: The ID of the player to check.
> * **Return values (bool):**
>   * `true`: The function executed successfully. The NPC is streamed in for the given player.
>   * `false`:
>     * The function executed successfully. The NPC is not streamed in for the given player.
>     * The function failed to execute. An invalid playerid was given, or the playerid given was not online, or the playerid given was not an NPC, or the forplayerid given was invalid, or the forplayerid given was not online, or the given forplayerid is the NPC.

Checks whether an NPC is streamed in for the given player.
***

#### <a name="fcnpc_isstreamedinforanyone">FCNPC_IsStreamedInForAnyone`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to check.
> * **Return values (bool):**
>   * `true`: The function executed successfully. The NPC is streamed in for at least one player.
>   * `false`:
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
***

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
***

#### <a name="fcnpc_resetanimation">FCNPC_ResetAnimation`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to reset the animation of.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not an NPC.

Resets the animation to the NPC by changing the sync data.
***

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
***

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
***

#### <a name="fcnpc_clearanimations">FCNPC_ClearAnimations`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to clear the animations of.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not an NPC.

Clears all animations for the given player by sending RPC packet to the streamed players, works like ClearAnimations.

# Move Paths
#### <a name="fcnpc_createmovepath">FCNPC_CreateMovePath`()`</a>
> * **Return values:**
>   * `FCNPC_INVALID_MOVEPATH_ID`: The function failed to execute. Memory allocation failure.
>   * The function returns created move path id.

Creates new move path.
***

#### <a name="fcnpc_destroymovepath">FCNPC_DestroyMovePath`(pathid)`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid move path id was given.

Destroys move path from the memory.
***

#### <a name="fcnpc_isvalidmovepath">FCNPC_IsValidMovePath`(pathid)`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
> * **Return values (bool):**
>   * `true`: The function executed successfully. The move path is valid.
>   * `false`: The function failed to execute. An invalid move path id was given.

Checks whether a move path is valid.
***

#### <a name="fcnpc_addpointtomovepath">FCNPC_AddPointToMovePath`(pathid, Float:x, Float:y, Float:z)`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
>   * `Float:x`: The X coordinate to position the point at.
>   * `Float:y`: The Y coordinate to position the point at.
>   * `Float:z`: The Z coordinate to position the point at.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid move path id was given.

Adds point to the move path.
***

#### <a name="fcnpc_addpointstomovepath">FCNPC_AddPointsToMovePath`(pathid, Float:points[][3], const size = sizeof(points))`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
>   * `Float:points[][3]`: The array of the array of coordinate points.
>   * `size`: The size of the `points` array. Default is `sizeof(points)`.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid move path id was given.

Adds points to the move path.
***

#### <a name="fcnpc_addpointstomovepath2">FCNPC_AddPointsToMovePath2`(pathid, Float:points_x[], Float:points_y[], Float:points_z[], const size = sizeof(points_x))`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
>   * `Float:points_x[]`: The array of the X coordinate points.
>   * `Float:points_y[]`: The array of the Y coordinate points.
>   * `Float:points_z[]`: The array of the Z coordinate points.
>   * `size`: The size of the `points` arrays. Default is `sizeof(points_x)`.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid move path id was given.

Adds points to the move path.
***

#### <a name="fcnpc_removepointfrommovepath">FCNPC_RemovePointFromMovePath`(pathid, pointid)`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
>   * `pointid`: The ID of the move path point.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid move path id or point id was given.

Removes point from the move path.
***

#### <a name="fcnpc_isvalidmovepathpoint">FCNPC_IsValidMovePathPoint`(pathid, pointid)`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
>   * `pointid`: The ID of the move path point.
> * **Return values (bool):**
>   * `true`: The function executed successfully. The move path point is valid.
>   * `false`: The function failed to execute. An invalid move path id or point id was given.

Checks whether a move path point is valid.
***

#### <a name="fcnpc_getmovepathpoint">FCNPC_GetMovePathPoint`(pathid, pointid, &Float:x, &Float:y, &Float:z)`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
>   * `pointid`: The ID of the move path point.
>   * `&Float:x`: The X coordinate to position the point at.
>   * `&Float:y`: The Y coordinate to position the point at.
>   * `&Float:z`: The Z coordinate to position the point at.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid move path id or point id was given.

Gets a move path point coordinates.
***

#### <a name="fcnpc_getnumbermovepathpoint">FCNPC_GetNumberMovePathPoint`(pathid)`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
> * **Return values:**
>   * `-1`: The function failed to execute. An invalid move path id was given.
>   * The number of the move points in the move path.

Gets the number of the move points in the move path.
***

#### <a name="fcnpc_gobymovepath">FCNPC_GoByMovePath`(npcid, pathid, type = FCNPC_MOVE_TYPE_AUTO, Float:speed = FCNPC_MOVE_SPEED_AUTO, bool:UseMapAndreas = false, Float:radius = 0.0, bool:setangle = true, Float:dist_offset = 0.0)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC.
>   * `pathid`: The ID of the move path.
>   * `type`: The [type](./Constants) of the move. Default is `FCNPC_MOVE_TYPE_AUTO`.
>   * `Float:speed`: The [speed](./Constants) of the move. Default is `FCNPC_MOVE_SPEED_AUTO`.
>   * `bool:UseMapAndreas`: Use whether MapAndreas plugin for the getting Z coords while NPC is moving. Default is `false`.
>   * `Float:radius`: To change a position on the point at random offset. Default is `0.0`.
>   * `bool:setangle`: Change whether NPC angle while moving. Default is `true`.
>   * `Float:dist_offset`: The offset distance to the point. Default is `0.0`.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid move path id or point id was given.

Moves an NPC by the move path.

# Health and armour

# Appearance

# Keys

# Positioning

# Weapons

# Movement

# Attacking

# Vehicles

# Surfing

# Playback

# Nodes

# Move Paths

# MapAndreas & ColAndreas