[Home](Home) ▸ **Natives**

#### <a name="FCNPC_Create">FCNPC_Create`(name[])`</a>
> * **Parameters:**
>   * `name[]`: The playername the NPC should have. See [SetPlayerName](http://wiki.sa-mp.com/wiki/SetPlayerName) for any restrictions.
> * **Return values:**
>   * `Valid playerid`: The function executed successfully.
>   * `INVALID_PLAYER_ID`: The function failed to execute. An invalid name was given, or there was already another player connected with the given name, or the server was full, or `maxnpc` in `server.cfg` was reached.

Connect an NPC to the server.

#### <a name="FCNPC_Destroy">FCNPC_Destroy`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to destroy.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not an NPC.

Disconnect an NPC from the server.





#### <a name="FCNPC_Spawn">FCNPC_Spawn`(npcid, skinid, Float:x, Float:y, Float:z)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to spawn.
>   * `skinid`: The ID of the [skin](http://wiki.sa-mp.com/wiki/Skins) the NPC should use.
>   * `Float:x`: The X coordinate to position the NPC at.
>   * `Float:y`: The Y coordinate to position the NPC at.
>   * `Float:z`: The Z coordinate to position the NPC at.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not an NPC, or the NPC is already spawned.
> * **Notes:**
>   * The NPC will have `100.0` health, `0.0` armour, [weapon](http://wiki.sa-mp.com/wiki/Weapons) `Fist` with ammo `0` and ammoInClip `0`, [special action](http://wiki.sa-mp.com/wiki/SpecialActions) `SPECIAL_ACTION_NONE` and [player state](http://wiki.sa-mp.com/wiki/Playerstates) `PLAYER_STATE_ONFOOT`.
>   * If the NPC has already been spawned a first time or is dead, use [FCNPC_Respawn](#fcnpc_respawn) instead.

Spawn an NPC for the **first** time.












# Animations
#### <a name="FCNPC_SetAnimation">FCNPC_SetAnimation`(npcid, animationid, Float:fDelta = 4.1, loop = 0, lockx = 1, locky = 1, freeze = 0, time = 1)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to destroy.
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

#### <a name="FCNPC_SetAnimationByName">FCNPC_SetAnimationByName`(npcid, name[], Float:fDelta = 4.1, loop = 0, lockx = 1, locky = 1, freeze = 0, time = 1)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to destroy.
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

#### <a name="FCNPC_ResetAnimation">FCNPC_ResetAnimation`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to destroy.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not an NPC.

Resets the animation to the NPC by changing the sync data.

#### <a name="FCNPC_GetAnimation">FCNPC_GetAnimation`(npcid, &animationid = 0, &Float:fDelta = 4.1, &loop = 0, &lockx = 1, &locky = 1, &freeze = 0, &time = 1)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to destroy.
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

#### <a name="FCNPC_ApplyAnimation">FCNPC_ApplyAnimation`(npcid, animlib[], animname[], Float:fDelta = 4.1, loop = 0, lockx = 1, locky = 1, freeze = 0, time = 1)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to destroy.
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

#### <a name="FCNPC_ClearAnimations">FCNPC_ClearAnimations`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC to destroy.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not an NPC.

Clears all animations for the given player by sending RPC packet to the streamed players, works like ClearAnimations.