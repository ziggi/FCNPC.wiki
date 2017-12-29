[Home](Home) ▸ **Actor Alternatives**

# Callbacks
#### <a name="onplayergivedamageactor">OnPlayerGiveDamageActor`(playerid, damaged_actorid, Float:amount, weaponid, bodypart)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/OnPlayerGiveDamageActor
> * **Description:** Gets called when a player gives damage to an actor.
> * **FCNPC equivalent:** *None, not needed, use [OnPlayerGiveDamage](http://wiki.sa-mp.com/wiki/OnPlayerGiveDamage).*

#### <a name="onactorstreamin">OnActorStreamIn`(actorid, forplayerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/OnActorStreamIn
> * **Description:** Gets called when an actor is streamed in by a player.
> * **FCNPC equivalent:** [FCNPC_OnStreamIn](./Callbacks#fcnpc_onstreamin)

#### <a name="onactorstreamout">OnActorStreamOut`(actorid, forplayerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/OnActorStreamOut
> * **Description:** Gets called when an actor is streamed out by a player.
> * **FCNPC equivalent:** [FCNPC_OnStreamOut](./Callbacks#fcnpc_onstreamout)

# Natives
#### <a name="createactor">CreateActor`(modelid, Float:X, Float:Y, Float:Z, Float:Rotation)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/CreateActor
> * **Description:** Create an actor.
> * **FCNPC equivalent:** [FCNPC_Create](./Natives#fcnpc_create)

#### <a name="destroyactor">DestroyActor`(actorid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/DestroyActor
> * **Description:** Destroy an actor.
> * **FCNPC equivalent:** [FCNPC_Destroy](./Natives#fcnpc_destroy)

#### <a name="isvalidactor">IsValidActor`(actorid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/IsValidActor
> * **Description:** Checks wether a given ID is a valid actor.
> * **FCNPC equivalent:** [FCNPC_IsValid](./Natives#fcnpc_isvalid)

#### <a name="getactorpos">GetActorPos`(actorid, &Float:X, &Float:Y, &Float:Z)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/GetActorPos
> * **Description:** Get the position of an actor.
> * **FCNPC equivalent:** [FCNPC_GetPosition](./Natives#fcnpc_getposition)

#### <a name="setactorpos">SetActorPos`(actorid, Float:X, Float:Y, Float:Z)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/SetActorPos
> * **Description:** Set the position of an actor.
> * **FCNPC equivalent:** [FCNPC_SetPosition](./Natives#fcnpc_setposition)

#### <a name="getactorfacingangle">GetActorFacingAngle`(actorid, &Float:ang)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/GetActorFacingAngle
> * **Description:** Get the facing angle of an actor.
> * **FCNPC equivalent:** [FCNPC_GetAngle](./Natives#fcnpc_getangle)

#### <a name="setactorfacingangle">SetActorFacingAngle`(actorid, Float:ang)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/SetActorFacingAngle
> * **Description:** Set the facing angle of an actor.
> * **FCNPC equivalent:** [FCNPC_SetAngle](./Natives#fcnpc_setangle)

#### <a name="isactorstreamedin">IsActorStreamedIn`(actorid, forplayerid)`</a>
> * **SA-MP wiki:** http://wiki.sa-mp.com/wiki/IsActorStreamedIn
> * **Description:** Checks whether an actor is streamed in for a player.
> * **FCNPC equivalent:** [FCNPC_IsStreamedIn](./Natives#fcnpc_isstreamedin)