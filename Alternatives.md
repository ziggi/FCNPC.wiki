[Home](Home) ▸ **Alternatives**

# Callbacks
#### <a name="npc_onnpcmodeinit">NPC:OnNPCModeInit`()`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnNPCModeInit
> * **Description:** Gets called when an NPC script gets loaded.
> * **FCNPC equivalent:** None. Not relevant, we don't use npc modes.

#### <a name="npc_onnpcmodeexit">NPC:OnNPCModeExit`()`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnNPCModeExit
> * **Description:** Gets called when an NPC script gets unloaded.
> * **FCNPC equivalent:** None. Not relevant, we don't use npc modes.

#### <a name="npc_onnpcconnect">NPC:OnNPCConnect`(myplayerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnNPCConnect
> * **Description:** Gets called when an NPC gets connected to the server.
> * **FCNPC equivalent:** [FCNPC_OnCreate](./Callbacks#fcnpc_oncreate)

#### <a name="npc_onnpcdisconnect">NPC:OnNPCDisconnect`(reason[])`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnNPCDisconnect
> * **Description:** Gets called when an NPC gets disconnected from the server.
> * **FCNPC equivalent:** [FCNPC_OnDestroy](./Callbacks#fcnpc_ondestroy)

#### <a name="npc_onnpcspawn">NPC:OnNPCSpawn`()`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnNPCSpawn
> * **Description:** Gets called when an gets NPC spawned.
> * **FCNPC equivalent:** [FCNPC_OnSpawn](./Callbacks#fcnpc_onspawn)

#### <a name="npc_onnpcentervehicle">NPC:OnNPCEnterVehicle`(vehicleid, seatid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnNPCEnterVehicle
> * **Description:** Gets called when an NPC enters a vehicle.
> * **FCNPC equivalent:** [FCNPC_OnVehicleEntryComplete](./Callbacks#fcnpc_onvehicleentrycomplete)

#### <a name="npc_onnpcexitvehicle">NPC:OnNPCExitVehicle`()`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnNPCExitVehicle
> * **Description:** Gets called when an NPC exits a vehicle.
> * **FCNPC equivalent:** [FCNPC_OnVehicleExitComplete](./Callbacks#fcnpc_onvehicleexitcomplete)

#### <a name="npc_onplayerdeath">NPC:OnPlayerDeath`(playerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnPlayerDeath (don't confuse with http://wiki.sa-mp.com/wiki/OnPlayerDeath)
> * **Description:** Gets called when an NPC dies.
> * **FCNPC equivalent:** [FCNPC_OnDeath](./Callbacks#fcnpc_ondeath)

#### <a name="npc_onrecordingplaybackend">NPC:OnRecordingPlaybackEnd`()`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnRecordingPlaybackEnd
> * **Description:** Gets called when a recorded file being played back has reached to its end.
> * **FCNPC equivalent:** [FCNPC_OnFinishPlayback](./Callbacks#fcnpc_onfinishplayback)

#### <a name="npc_onplayerstreamin">NPC:OnPlayerStreamIn`(playerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnPlayerStreamIn (don't confuse with http://wiki.sa-mp.com/wiki/OnPlayerStreamIn)
> * **Description:** Gets called when a player is streamed in by an NPC.
> * **FCNPC equivalent:** *None.* NPCs don't stream anything, only a player's client does that, so using the player version of OnPlayerStreamIn will not work as an alternative. [FCNPC_OnStreamIn](./Callbacks#fcnpc_onstreamin) gets called when an NPC is streamed in by a player, which is the equivalent of the player version of OnPlayerStreamIn and not the NPC version of OnPlayerStreamIn.

#### <a name="npc_onplayerstreamout">NPC:OnPlayerStreamOut`(playerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnPlayerStreamOut (don't confuse with http://wiki.sa-mp.com/wiki/OnPlayerStreamOut)
> * **Description:** Gets called when a player is streamed out by an NPC.
> * **FCNPC equivalent:** *None.* NPCs don't stream anything, only a player's client does that, so using the player version of OnPlayerStreamOut will not work as an alternative. [FCNPC_OnStreamOut](./Callbacks#fcnpc_onstreamout) gets called when an NPC is streamed out by a player, which is the equivalent of the player version of OnPlayerStreamOut and not the NPC version of OnPlayerStreamOut.

#### <a name="npc_onvehiclestreamin">NPC:OnVehicleStreamIn`(vehicleid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnVehicleStreamIn (don't confuse with http://wiki.sa-mp.com/wiki/OnVehicleStreamIn)
> * **Description:** Gets called when a vehicle is streamed in by an NPC.
> * **FCNPC equivalent:** *None.* NPCs don't stream anything, only a player's client does that, so using the player version of OnVehicleStreamIn will not work as an alternative.

#### <a name="npc_onvehiclestreamout">NPC:OnVehicleStreamOut`(vehicleid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnVehicleStreamOut (don't confuse with http://wiki.sa-mp.com/wiki/OnVehicleStreamOut)
> * **Description:** Gets called when a vehicle is streamed out by an NPC.
> * **FCNPC equivalent:** *None.* NPCs don't stream anything, only a player's client does that, so using the player version of OnVehicleStreamOut will not work as an alternative.

#### <a name="npc_onclientmessage">NPC:OnClientMessage`(color, text[])`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnClientMessage
> * **Description:** Gets called when the NPC sees a client message (broadcast or personally to him).
> * **FCNPC equivalent:** *None, but can be simulated by hooking SendClientMessageToAll and SendClientMessage.* This callback gets called whenever the NPC sees a client message. This will be everytime a [SendClientMessageToAll](http://wiki.sa-mp.com/wiki/SendClientMessageToAll) function is used and everytime a [SendClientMessage](http://wiki.sa-mp.com/wiki/SendClientMessage) function is used towards the NPC. This callback won't be called when someone says something in the chat.

#### <a name="npc_onplayertext">NPC:OnPlayerText`(playerid, text[])`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnPlayerText (don't confuse with http://wiki.sa-mp.com/wiki/OnPlayerText)
> * **Description:** Gets called when anyone says anything in the chat.
> * **FCNPC equivalent:** *None, but can be simulated by hooking the player version of OnPlayerText and SendPlayerMessageToAll.* Opposed to the player version of this callback, this callback gets called everytime anyone says anything in the chat. This includes any player and any other NPC or the same NPC himself with [SendChat](http://wiki.sa-mp.com/wiki/NPC:SendChat).

# Natives