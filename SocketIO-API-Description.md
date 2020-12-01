## Prerequisites
The API is compatible with [Socket.IO V2](https://socket.io/docs/v2/) client.  
If authorization is required a client should use [signin API](https://github.com/geka32team/moonshot-jam-2020-back/wiki/API-description/_edit#signin) to pass it.  
Params are sent as a JSON-encoded string.  

## echo
Echo sent message. This API is used for testing purposes.  

**Authorization**:  
Required.

**Namespace**:  
`/api`

**Event**:  
`echo`

**Params**:
* `msg`- message to echo 
    * type _**string**_,
    * validators:
         * minLength: 4
         * maxLength: 15 
    * required

**Return**:
* `msg` - all params from the event

## getCharacterInfo
Get current character's info.

**Authorization**:  
Required.

**Namespace**:  
`/api`

**Event**:  
`getCharacterInfo`

**Params**:
No params.

**Return**:
Object with following attributes:
* `lvl`- level
    * type _**integer**_
* `hp`- health point
    * type _**integer**_
* `exp`- expirience 
    * type _**integer**_
* `strn`- strenght 
    * type _**integer**_
* `vit`- vitality 
    * type _**integer**_
* `dex`- dextirity 
    * type _**integer**_
* `acc`- accuracy 
    * type _**integer**_
* `dmg`- damage level 
    * type _**integer**_
* `stats`- free stat's points 
    * type _**integer**_
* `bosses_defeated`- # of defeated bosses 
    * type _**integer**_