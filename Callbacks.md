[Home](Home) ▸ **Callbacks**

# General
#### <a name="fcnpc_oncreate">FCNPC_OnCreate`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC that connected to the server.
> * **Return values:** This callback does not handle returns.

Gets called when an NPC gets [created](./Natives#fcnpc_create).

#### <a name="fcnpc_ondestroy">FCNPC_OnDestroy`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC that disconnected from the server.
> * **Return values:** This callback does not handle returns.

Gets called when an NPC gets [destroyed](./Natives#fcnpc_destroy).

#### <a name="fcnpc_onspawn">FCNPC_OnSpawn`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC that spawned.
> * **Return values:** This callback does not handle returns.

Gets called when an NPC gets [spawned](./Natives#fcnpc_spawn) for the **first** time.

#### <a name="fcnpc_onrespawn">FCNPC_OnRespawn`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC that respawned.
> * **Return values:** This callback does not handle returns.

Gets called when an NPC gets [respawned](./Natives#fcnpc_respawn).

#### <a name="fcnpc_ondeath">FCNPC_OnDeath`(npcid, killerid, weaponid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC that died.
>   * `killerid`: The ID of the player that killed the NPC who died, or `INVALID_PLAYER_ID` if there was none.
>   * `weaponid`: The ID of the [reason](http://wiki.sa-mp.com/wiki/Weapons) for the player's death.
> * **Return values:** This callback does not handle returns.

Gets called when an NPC gets killed [programmatically](./Natives#fcnpc_kill), or gets killed by another player, or gets killed by being inside an exploding vehicle. 

#### <a name="fcnpc_onupdate">FCNPC_OnUpdate`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC that updated.
> * **Return values:**
>   * `1`: The update from this NPC will be sent to players.
>   * `0`: The update from this NPC will not be sent to players.
> * **Notes:**
>   * The NPC has to be spawned and alive for this callback to be called.
>   * This callback is called many times per second for each NPC. Only use it when you know what it's meant for (or more importantly what it's NOT meant for).
>   * The frequency with which this callback is called for each NPC is determined by [FCNPC_SetUpdateRate](./Natives#fcnpc_setupdaterate).

Gets called when an NPC gets updated by the plugin.

#### <a name="fcnpc_onstreamin">FCNPC_OnStreamIn`(npcid, forplayerid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC that streamed in.
>   * `forplayerid`: The ID of the player that streamed the NPC in.
> * **Return values:** This callback does not handle returns.
> * **Notes:**
>   * NPCs can't stream each other, only players can stream NPCs.

Gets called when an NPC is streamed in by a player.

#### <a name="fcnpc_onstreamout">FCNPC_OnStreamOut`(npcid, forplayerid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC that streamed out.
>   * `forplayerid`: The ID of the player that streamed the NPC out.
> * **Return values:** This callback does not handle returns.
> * **Notes:**
>   * NPCs can't stream each other, only players can stream NPCs.

Gets called when an NPC is streamed out by a player.

# Survivability
#### <a name="fcnpc_ontakedamage">FCNPC_OnTakeDamage`(npcid, damagerid, weaponid, bodypart, Float:health_loss)`</a>
#### <a name="fcnpc_ongivedamage">FCNPC_OnGiveDamage`(npcid, damagedid, weaponid, bodypart, Float:health_loss)`</a>

# Movement
#### <a name="fcnpc_onreachdestination">FCNPC_OnReachDestination`(npcid)`</a>

# Weapons
#### <a name="fcnpc_onweaponshot">FCNPC_OnWeaponShot`(npcid, weaponid, hittype, hitid, Float:x, Float:y, Float:z)`</a>
#### <a name="fcnpc_onweaponstatechange">FCNPC_OnWeaponStateChange`(npcid, weapon_state)`</a>

# Vehicles
#### <a name="fcnpc_onvehicleentrycomplete">FCNPC_OnVehicleEntryComplete`(npcid, vehicleid, seat)`</a>
#### <a name="fcnpc_onvehicleexitcomplete">FCNPC_OnVehicleExitComplete`(npcid)`</a>
#### <a name="fcnpc_onvehicletakedamage">FCNPC_OnVehicleTakeDamage`(npcid, damagerid, vehicleid, weaponid, Float:x, Float:y, Float:z)`</a>

# Playback
#### <a name="fcnpc_onfinishplayback">FCNPC_OnFinishPlayback`(npcid)`</a>

# Nodes
#### <a name="fcnpc_onfinishnode">FCNPC_OnFinishNode`(npcid)`</a>
#### <a name="fcnpc_onfinishnodepoint">FCNPC_OnFinishNodePoint`(npcid, point)`</a>
#### <a name="fcnpc_onchangenode">FCNPC_OnChangeNode`(npcid, nodeid)`</a>

# Paths
#### <a name="fcnpc_onfinishmovepath">FCNPC_OnFinishMovePath`(npcid, pathid)`</a>
#### <a name="fcnpc_onfinishmovepathpoint">FCNPC_OnFinishMovePathPoint`(npcid, pathid, pointid)`</a>

# MapAndreas
#### <a name="fcnpc_onchangeheightpos">FCNPC_OnChangeHeightPos`(npcid, Float:new_z, Float:old_z)`</a>
This callback is disabled by default. See [FCNPC_SetMinHeightPosCall](./Natives#fcnpc_setminheightposcall) to enable it.