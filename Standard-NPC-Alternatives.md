[Home](Home) ▸ **Standard NPC Alternatives**

# Callbacks
#### <a name="npc_onnpcmodeinit">NPC:OnNPCModeInit`()`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnNPCModeInit
> * **Description:** Gets called when an NPC script gets loaded.
> * **FCNPC equivalent:** *None, not relevant, we don't use npc modes.*
***

#### <a name="npc_onnpcmodeexit">NPC:OnNPCModeExit`()`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnNPCModeExit
> * **Description:** Gets called when an NPC script gets unloaded.
> * **FCNPC equivalent:** *None, not relevant, we don't use npc modes.*
***

#### <a name="npc_onnpcconnect">NPC:OnNPCConnect`(myplayerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnNPCConnect
> * **Description:** Gets called when an NPC gets connected to the server.
> * **FCNPC equivalent:** [FCNPC_OnCreate](./Callbacks#fcnpc_oncreate)
***

#### <a name="npc_onnpcdisconnect">NPC:OnNPCDisconnect`(reason[])`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnNPCDisconnect
> * **Description:** Gets called when an NPC gets disconnected from the server.
> * **FCNPC equivalent:** [FCNPC_OnDestroy](./Callbacks#fcnpc_ondestroy)
***

#### <a name="npc_onnpcspawn">NPC:OnNPCSpawn`()`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnNPCSpawn
> * **Description:** Gets called when an gets NPC spawned.
> * **FCNPC equivalent:** [FCNPC_OnSpawn](./Callbacks#fcnpc_onspawn)
***

#### <a name="npc_onnpcentervehicle">NPC:OnNPCEnterVehicle`(vehicleid, seatid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnNPCEnterVehicle
> * **Description:** Gets called when an NPC enters a vehicle.
> * **FCNPC equivalent:** [FCNPC_OnVehicleEntryComplete](./Callbacks#fcnpc_onvehicleentrycomplete)
***

#### <a name="npc_onnpcexitvehicle">NPC:OnNPCExitVehicle`()`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnNPCExitVehicle
> * **Description:** Gets called when an NPC exits a vehicle.
> * **FCNPC equivalent:** [FCNPC_OnVehicleExitComplete](./Callbacks#fcnpc_onvehicleexitcomplete)
***

#### <a name="npc_onplayerdeath">NPC:OnPlayerDeath`(playerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnPlayerDeath (don't confuse with http://wiki.sa-mp.com/wiki/OnPlayerDeath)
> * **Description:** Gets called when an NPC dies.
> * **FCNPC equivalent:** [FCNPC_OnDeath](./Callbacks#fcnpc_ondeath)
***

#### <a name="npc_onrecordingplaybackend">NPC:OnRecordingPlaybackEnd`()`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnRecordingPlaybackEnd
> * **Description:** Gets called when a recorded file being played back has reached to its end.
> * **FCNPC equivalent:** [FCNPC_OnFinishPlayback](./Callbacks#fcnpc_onfinishplayback)
***

#### <a name="npc_onplayerstreamin">NPC:OnPlayerStreamIn`(playerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnPlayerStreamIn (don't confuse with http://wiki.sa-mp.com/wiki/OnPlayerStreamIn)
> * **Description:** Gets called when a player is streamed in by an NPC.
> * **FCNPC equivalent:** *None.* NPCs don't stream anything, only a player's client does that, so using the player version of OnPlayerStreamIn will not work as an alternative. [FCNPC_OnStreamIn](./Callbacks#fcnpc_onstreamin) gets called when an NPC is streamed in by a player, which is the equivalent of the player version of OnPlayerStreamIn and not the NPC version of OnPlayerStreamIn.
***

#### <a name="npc_onplayerstreamout">NPC:OnPlayerStreamOut`(playerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnPlayerStreamOut (don't confuse with http://wiki.sa-mp.com/wiki/OnPlayerStreamOut)
> * **Description:** Gets called when a player is streamed out by an NPC.
> * **FCNPC equivalent:** *None.* NPCs don't stream anything, only a player's client does that, so using the player version of OnPlayerStreamOut will not work as an alternative. [FCNPC_OnStreamOut](./Callbacks#fcnpc_onstreamout) gets called when an NPC is streamed out by a player, which is the equivalent of the player version of OnPlayerStreamOut and not the NPC version of OnPlayerStreamOut.
***

#### <a name="npc_onvehiclestreamin">NPC:OnVehicleStreamIn`(vehicleid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnVehicleStreamIn (don't confuse with http://wiki.sa-mp.com/wiki/OnVehicleStreamIn)
> * **Description:** Gets called when a vehicle is streamed in by an NPC.
> * **FCNPC equivalent:** *None.* NPCs don't stream anything, only a player's client does that, so using the player version of OnVehicleStreamIn will not work as an alternative.
***

#### <a name="npc_onvehiclestreamout">NPC:OnVehicleStreamOut`(vehicleid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnVehicleStreamOut (don't confuse with http://wiki.sa-mp.com/wiki/OnVehicleStreamOut)
> * **Description:** Gets called when a vehicle is streamed out by an NPC.
> * **FCNPC equivalent:** *None.* NPCs don't stream anything, only a player's client does that, so using the player version of OnVehicleStreamOut will not work as an alternative.
***

#### <a name="npc_onclientmessage">NPC:OnClientMessage`(color, text[])`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnClientMessage
> * **Description:** Gets called when an NPC sees a client message (broadcast or personally to him).
> * **FCNPC equivalent:** *None, but can be simulated by hooking SendClientMessageToAll and SendClientMessage.* This callback gets called whenever an NPC sees a client message. This will be everytime a [SendClientMessageToAll](http://wiki.sa-mp.com/wiki/SendClientMessageToAll) function is used and everytime a [SendClientMessage](http://wiki.sa-mp.com/wiki/SendClientMessage) function is used towards an NPC. This callback won't be called when someone says something in the chat.
***

#### <a name="npc_onplayertext">NPC:OnPlayerText`(playerid, text[])`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:OnPlayerText (don't confuse with http://wiki.sa-mp.com/wiki/OnPlayerText)
> * **Description:** Gets called when anyone says anything in the chat.
> * **FCNPC equivalent:** *None, but can be simulated by hooking the player version of OnPlayerText and SendPlayerMessageToAll.* Opposed to the player version of this callback, this callback gets called everytime anyone says anything in the chat. This includes any player and any other NPC or the same NPC himself with [SendChat](http://wiki.sa-mp.com/wiki/NPC:SendChat).
***

# Natives
#### <a name="connectnpc">ConnectNPC`(name[], script[])`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/ConnectNPC (no NPC: prefix)
> * **Description:** Connect an NPC to the server.
> * **FCNPC equivalent:** [FCNPC_Create](./Natives#fcnpc_create)
***

#### <a name="isplayernpc">IsPlayerNPC`(playerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/IsPlayerNPC (no NPC: prefix)
> * **Description:** Checks whether a player is an actual player or an NPC.
> * **FCNPC equivalent:** [FCNPC_IsValid](./Natives#fcnpc_isvalid). IsPlayerNPC will still work with NPCs created with FCNPC, but if you specifically want to check if the NPC is created with FCNPC and is not a standard NPC, you will need FCNPC_IsValid.
***

#### <a name="npc_getmypos">NPC:GetMyPos`(&Float:x, &Float:y, &Float:z)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:GetMyPos
> * **Description:** Get the position of an NPC.
> * **FCNPC equivalent:** [FCNPC_GetPosition](./Natives#fcnpc_getposition)
***

#### <a name="npc_setmypos">NPC:SetMyPos`(Float:x, Float:y, Float:z)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:SetMyPos
> * **Description:** Set the position of an NPC.
> * **FCNPC equivalent:** [FCNPC_SetPosition](./Natives#fcnpc_setposition)
***

#### <a name="npc_getmyfacingangle">NPC:GetMyFacingAngle`(&Float:angle)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:GetMyFacingAngle
> * **Description:** Get the facing angle of an NPC.
> * **FCNPC equivalent:** [FCNPC_GetAngle](./Natives#fcnpc_getangle)
***

#### <a name="npc_setmyfacingangle">NPC:SetMyFacingAngle`(Float:angle)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:SetMyFacingAngle
> * **Description:** Set the facing angle of an NPC.
> * **FCNPC equivalent:** [FCNPC_SetAngle](./Natives#fcnpc_setangle)
***

#### <a name="npc_startrecordingplayback">NPC:StartRecordingPlayback`(playbacktype, recordname[])`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:StartRecordingPlayback
> * **Description:** Start playing back a recording.
> * **FCNPC equivalent:** [FCNPC_StartPlayingPlayback](./Natives#fcnpc_startplayingplayback)
***

#### <a name="npc_stoprecordingplayback">NPC:StopRecordingPlayback`()`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:StopRecordingPlayback
> * **Description:** Stop playing back a recording.
> * **FCNPC equivalent:** [FCNPC_StopPlayingPlayback](./Natives#fcnpc_stopplayingplayback)
***

#### <a name="npc_pauserecordingplayback">NPC:PauseRecordingPlayback`()`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:PauseRecordingPlayback
> * **Description:** Pause playing back a recording.
> * **FCNPC equivalent:** [FCNPC_PausePlayingPlayback](./Natives#fcnpc_pauseplayingplayback)
***

#### <a name="npc_resumerecordingplayback">NPC:ResumeRecordingPlayback`()`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:ResumeRecordingPlayback
> * **Description:** Resume playing back a recording.
> * **FCNPC equivalent:** [FCNPC_ResumePlayingPlayback](./Natives#fcnpc_resumeplayingplayback)
***

#### <a name="npc_getdistancefrommetopoint">NPC:GetDistanceFromMeToPoint`(Float:x, Float:y, Float:z, &Float:Distance)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:GetDistanceFromMeToPoint
> * **Description:** Get the distance between an NPC and a point.
> * **FCNPC equivalent:** *None, not needed, use [GetPlayerDistanceFromPoint](http://wiki.sa-mp.com/wiki/GetPlayerDistanceFromPoint).*
***

#### <a name="npc_isplayerstreamedin">NPC:IsPlayerStreamedIn`(playerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:IsPlayerStreamedIn (don't confuse with http://wiki.sa-mp.com/wiki/IsPlayerStreamedIn)
> * **Description:** Checks whether a player is streamed in for an NPC.
> * **FCNPC equivalent:** *None.* NPCs don't stream anything, only a player's client does that, so using the player version of IsPlayerStreamedIn with the first parameter the player and the second an NPC will not work as an alternative. [FCNPC_IsStreamedIn](./Natives#fcnpc_isstreamedin) can be used to check if an NPC is streamed in for a player, which is the equivalent of the player version of IsPlayerStreamedIn with the first parameter an NPC and the second the player and not the NPC version of IsPlayerStreamedIn.
***

#### <a name="npc_isvehiclestreamedin">NPC:IsVehicleStreamedIn`(vehicleid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:IsVehicleStreamedIn (don't confuse with http://wiki.sa-mp.com/wiki/IsVehicleStreamedIn)
> * **Description:** Checks whether a vehicle is streamed in for an NPC.
> * **FCNPC equivalent:** *None.* NPCs don't stream anything, only a player's client does that, so using the player version of IsVehicleStreamedIn will not work as an alternative.
***

#### <a name="npc_sendchat">NPC:SendChat`(msg[])`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:SendChat
> * **Description:** Let an NPC send a player text in chat.
> * **FCNPC equivalent:** *None, not needed, use [SendPlayerMessageToAll](http://wiki.sa-mp.com/wiki/SendPlayerMessageToAll).*
***

#### <a name="npc_sendcommand">NPC:SendCommand`(commandtext[])`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/NPC:SendCommand
> * **Description:** Let an NPC execute a command.
> * **FCNPC equivalent:** *None, not needed, use [CallRemoteFunction](http://wiki.sa-mp.com/wiki/CallRemoteFunction) to simulate calling OnPlayerCommandText.*