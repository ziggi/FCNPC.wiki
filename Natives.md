[Home](Home) ▸ **Natives**

##### FCNPC_Create
> * **Description:** Connect an NPC to the server.
> * **Parameters:**
>   * `name[]`: The playername the NPC should have. See [SetPlayerName](http://wiki.sa-mp.com/wiki/SetPlayerName) for any restrictions.
> * **Return values:**
>   * `Valid playerid`: The function executed successfully.
>   * `INVALID_PLAYER_ID`: The function failed to execute. An invalid name was given, or there was already another player connected with the given name, or the server was full, or `maxnpc` in `server.cfg` was reached.

##### FCNPC_Destroy
> * **Description:** Disconnect an NPC from the server.
> * **Parameters:**
>   * `npcid`: The ID of the NPC to destroy.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid playerid was given, or the playerid given was not an NPC.