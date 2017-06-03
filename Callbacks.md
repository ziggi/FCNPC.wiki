[Home](Home) ▸ **Callbacks**

#### <a name="FCNPC_OnCreate">FCNPC_OnCreate`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC that connected to the server.
> * **Return values:** This callback does not handle returns.

Gets called when an NPC gets [created](./Natives#fcnpc_create).

#### <a name="FCNPC_OnDestroy">FCNPC_OnDestroy`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC that disconnected from the server.
> * **Return values:** This callback does not handle returns.

Gets called when an NPC gets [destroyed](./Natives#fcnpc_destroy).

#### <a name="FCNPC_OnSpawn">FCNPC_OnSpawn`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC that spawned.
> * **Return values:** This callback does not handle returns.

Gets called when an NPC gets [spawned](./Natives#fcnpc_spawn) for the **first** time.

#### <a name="FCNPC_OnRespawn">FCNPC_OnRespawn`(npcid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC that respawned.
> * **Return values:** This callback does not handle returns.

Gets called when an NPC gets [respawned](./Natives#fcnpc_respawn).

#### <a name="FCNPC_OnDeath">FCNPC_OnDeath`(npcid, killerid, weaponid)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC that died.
>   * `killerid`: The ID of the player that killed the NPC who died, or `INVALID_PLAYER_ID` if there was none.
>   * `weaponid`: The ID of the [reason](http://wiki.sa-mp.com/wiki/Weapons) for the player's death.
> * **Return values:** This callback does not handle returns.

Gets called when an NPC gets killed [programmatically](./Natives#fcnpc_kill), or gets killed by another player, or gets killed by being inside an exploding vehicle. 