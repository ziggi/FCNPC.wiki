[Home](Home) ▸ **Actor Alternatives**

# Callbacks
#### <a name="onplayergivedamageactor">OnPlayerGiveDamageActor`(playerid, damaged_actorid, Float:amount, weaponid, bodypart)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/OnPlayerGiveDamageActor
> * **Description:** Gets called when a player gives damage to an actor.
> * **FCNPC equivalent:** *None, not needed, use [OnPlayerGiveDamage](http://wiki.sa-mp.com/wiki/OnPlayerGiveDamage).*
***

#### <a name="onactorstreamin">OnActorStreamIn`(actorid, forplayerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/OnActorStreamIn
> * **Description:** Gets called when an actor is streamed in by a player.
> * **FCNPC equivalent:** [FCNPC_OnStreamIn](./Callbacks#fcnpc_onstreamin)
***

#### <a name="onactorstreamout">OnActorStreamOut`(actorid, forplayerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/OnActorStreamOut
> * **Description:** Gets called when an actor is streamed out by a player.
> * **FCNPC equivalent:** [FCNPC_OnStreamOut](./Callbacks#fcnpc_onstreamout)

# Natives
#### <a name="createactor">CreateActor`(modelid, Float:X, Float:Y, Float:Z, Float:Rotation)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/CreateActor
> * **Description:** Create an actor.
> * **FCNPC equivalent:** [FCNPC_Create](./Natives#fcnpc_create) with [FCNPC_SetPosition](./Natives#fcnpc_setposition) and [FCNPC_SetAngle](./Natives#fcnpc_setangle)
***

#### <a name="destroyactor">DestroyActor`(actorid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/DestroyActor
> * **Description:** Destroy an actor.
> * **FCNPC equivalent:** [FCNPC_Destroy](./Natives#fcnpc_destroy)
***

#### <a name="isvalidactor">IsValidActor`(actorid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/IsValidActor
> * **Description:** Checks wether a given ID is a valid actor.
> * **FCNPC equivalent:** [FCNPC_IsValid](./Natives#fcnpc_isvalid)
***

#### <a name="getactorpos">GetActorPos`(actorid, &Float:X, &Float:Y, &Float:Z)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/GetActorPos
> * **Description:** Get the position of an actor.
> * **FCNPC equivalent:** [FCNPC_GetPosition](./Natives#fcnpc_getposition)
***

#### <a name="setactorpos">SetActorPos`(actorid, Float:X, Float:Y, Float:Z)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/SetActorPos
> * **Description:** Set the position of an actor.
> * **FCNPC equivalent:** [FCNPC_SetPosition](./Natives#fcnpc_setposition)
***

#### <a name="getactorfacingangle">GetActorFacingAngle`(actorid, &Float:ang)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/GetActorFacingAngle
> * **Description:** Get the facing angle of an actor.
> * **FCNPC equivalent:** [FCNPC_GetAngle](./Natives#fcnpc_getangle)
***

#### <a name="setactorfacingangle">SetActorFacingAngle`(actorid, Float:ang)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/SetActorFacingAngle
> * **Description:** Set the facing angle of an actor.
> * **FCNPC equivalent:** [FCNPC_SetAngle](./Natives#fcnpc_setangle)
***

#### <a name="getactorhealth">GetActorHealth`(actorid, &Float:health)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/GetActorHealth
> * **Description:** Get the health of an actor.
> * **FCNPC equivalent:** [FCNPC_GetHealth](./Natives#fcnpc_gethealth)
***

#### <a name="setactorhealth">SetActorHealth`(actorid, Float:health)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/SetActorHealth
> * **Description:** Set the health of an actor.
> * **FCNPC equivalent:** [FCNPC_SetHealth](./Natives#fcnpc_sethealth)
***

#### <a name="getactorvirtualworld">GetActorVirtualWorld`(actorid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/GetActorVirtualWorld
> * **Description:** Get the virtual world of an actor.
> * **FCNPC equivalent:** [FCNPC_GetVirtualWorld](./Natives#fcnpc_getvirtualworld)
***

#### <a name="setactorvirtualworld">SetActorVirtualWorld`(actorid, vworld)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/SetActorVirtualWorld
> * **Description:** Set the virtual world of an actor.
> * **FCNPC equivalent:** [FCNPC_SetVirtualWorld](./Natives#fcnpc_setvirtualworld)
***

#### <a name="isactorinvulnerable">IsActorInvulnerable`(actorid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/IsActorInvulnerable
> * **Description:** Checks whether an actor is invulnerable.
> * **FCNPC equivalent:** [FCNPC_IsInvulnerable](./Natives#fcnpc_isinvulnerable)
***

#### <a name="setactorinvulnerable">SetActorInvulnerable`(actorid, invulnerable = true)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/SetActorInvulnerable
> * **Description:** Set the invulnerability of an actor.
> * **FCNPC equivalent:** [FCNPC_SetInvulnerable](./Natives#fcnpc_setinvulnerable)
***

#### <a name="isactorstreamedin">IsActorStreamedIn`(actorid, forplayerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/IsActorStreamedIn
> * **Description:** Checks whether an actor is streamed in for a player.
> * **FCNPC equivalent:** [FCNPC_IsStreamedIn](./Natives#fcnpc_isstreamedin)
***

#### <a name="applyactoranimation">ApplyActorAnimation`(actorid, animlib[], animname[], Float:fDelta, loop, lockx, locky, freeze, time)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/ApplyActorAnimation
> * **Description:** Apply an animation to an actor.
> * **FCNPC equivalent:** [FCNPC_ApplyAnimation](./Natives#fcnpc_applyanimation)
***

#### <a name="clearactoranimations">ClearActorAnimations`(actorid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/ClearActorAnimations
> * **Description:** Clear any animations applied to an actor.
> * **FCNPC equivalent:** [FCNPC_ClearAnimations](./Natives#fcnpc_clearanimations)
***

#### <a name="getplayertargetactor">GetPlayerTargetActor`(playerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/GetPlayerTargetActor
> * **Description:** Get the ID of the actor which is aimed at by a player.
> * **FCNPC equivalent:** *None, not needed, use [GetPlayerTargetPlayer](http://wiki.sa-mp.com/wiki/GetPlayerTargetPlayer).*
***

#### <a name="getplayercameratargetactor">GetPlayerCameraTargetActor`(playerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/GetPlayerCameraTargetActor
> * **Description:** Get the ID of the actor which is being looked at by a player.
> * **FCNPC equivalent:** *None, not needed, use [GetPlayerCameraTargetPlayer](http://wiki.sa-mp.com/wiki/GetPlayerCameraTargetPlayer).*
***

#### <a name="getactorpoolsize">GetActorPoolSize`()`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/GetActorPoolSize
> * **Description:** Get the highest actorid created on the server.
> * **FCNPC equivalent:** *None, not needed since the NPC IDs start from the top.* If you really need it, use [GetPlayerPoolSize](http://wiki.sa-mp.com/wiki/GetPlayerPoolSize) or [FCNPC_GetValidArray](./Natives#fcnpc_getvalidarray).