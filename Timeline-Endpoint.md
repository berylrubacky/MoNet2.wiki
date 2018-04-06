<a name="top"></a>
The timeline endpoint returns a JSON file containing the information used to populated the frontpage of the official app. Data is provided on challenges, new weapons, the map rotation, Salmon Run, Annie's shop, recent battles, rank changes, as well as the player's unique id. The data in this endpoint is mostly only the most recent items, and can be obtain from other endpoints in a more complete format. However, the weapon_availability field contains new weapons that are being released, and the coop field contains the reward_gear field, which has this months Salmon Run gear stored in it.

## Location

https://app.splatoon2.nintendo.net/api/timeline

## Headers

Cookie: this header should contain the user's authentication cookie, in the format "iksm_token={cookie}".

X-Unique-Id: this header should contain the user's unique id. It is not required, however it is recommended to best mimic the official app.

## Response

The response consists of a JSON object with eight fields. These are
* [unique_id](#id)
* [weapon_availability](#weapon)
* [challenge](#challenge)
* [coop](#coop)
* [onlineshop](#shop)
* [schedule](#schedule)
* [stats](#stats)
* [udemae](#rank)

## unique_id <a name="id"></a>
###### [Back to Top](#top)

This field contains the user's unique id, which is commonly passed as a header.

## weapon_availability <a name="weapon"></a>
###### [Back to Top](#top)

Sample 
```json
"weapon_availability": {
       "importance": 0.5,
       "availabilities": []
}
```

This field is a JSON object that contains two fields
* importance: a number between 0 and 1 to determine the position the data appears in the official app, is -1 if irrelevant.
* availabilities: A JSON array that contains Availability objects

### Availability Object
```json
{
    "release_time": 1519437600,
    "weapon": {}
}
```
An Availability Object contains two fields,
  * release_time: An epoch time(in seconds) when the weapon will be released
  * weapon: A [standard weapon object](https://github.com/msruback/MoNet2/wiki/Standard-Objects#weapon)

About a day before a new weapon is released, until about a day after, they will appear in availabilities with their release times.

## challenge <a name="challenge"></a>
###### [Back to Top](#top)
Sample 
```json
"challenge":{
       "importance": 0.1,
       "paint_points": 927577,
       "next_challenge": {},
       "last_archived_challenge": {}
}
```

This field is a JSON object that contains four fields
* importance: A number between 0 and 1 that determines the position the data appears in the official app, is -1 if irrelevant.
* paint_points: The amount of ink the player has inked.
* next_challenge: This field is a challenge object that contains the challenge that is currently being worked toward.
* last_archived_challenge: This field is a challenge object that contains the last challenge completed.

### Challenge Object
Sample 
```json
"last_archived_challenge": {
       "paint_points": 611000,
       "name": "Monaco",
       "image": "/images/challenge/5758acd12ffff602c526bacd710b918f42647afe.png",
       "key": "principality_of_monaco"
}
```

The challenge object contains four fields,
* paint_points: The amount of ink the player has to ink to achieve the challenge.
* name: The name of the challenge in the user's language.
* image: The Location where the challenge image is hosted.
* key: A constant name that is not dependable on language.


## coop <a name="coop"></a>
###### [Back to Top](#top)
```json
"coop":{
       "importance": 0.7,
       "reward_gear": {},
       "schedule": {}
}
```

This field is an object with three fields,
* importance: a number between 0 and 1 that determines the position the data appears in the official app, is -1 if irrelevant.
* reward gear: An object that describes the current month's reward gear.
* schedule: The current or upcoming Salmon Run Shift.

### Reward Gear Object
```json
"reward_gear":{
       "available_time": 1517443200,
       "gear": {}
}
```
The reward gear object is quite simple, consisting of two fields,
* available_time: Epoch time of when the gear becomes available.
* gear: A [standard gear object](https://github.com/msruback/MoNet2/wiki/Standard-Objects#gear) containing the current month's reward gear.


### Schedule Object
```json
"schedule":{
       "start_time": 1519171200,
       "end_time": 1519279200,
       "stage": {
              "name": "Marooner's Bay",
              "image": "/images/coop_stage/e07d73b7d9f0c64e552b34a2e6c29b8564c63388.png"
       },
       "weapons": []
}
```

The schedule object consists of five fields,
* start_time: the epoch time of when current/upcoming salmon run shift started/will start.
* end_time: the epoch time of when the current/upcoming salmon run shift will end.
* stage: an object with the name and image of the salmon run stage the current/upcoming shift is on. NOTE: This is not a standard stage object
* weapons: a list of [standard weapon objects](https://github.com/msruback/MoNet2/wiki/Standard-Objects#weapon) containing the weapons that will be available in the next shift

## onlineshop <a name="shop"></a>
###### [Back to Top](#top)
```json
"online_shop":{
       "importance": 0.105,
       "merchandise": {}
}
```
The Online Shop field describes the next expiring gear on the Splatnet Store, it consists of two fields,
* importance: a number between 0 and 1 that determines the position the data appears in the official app, is -1 if irrelevant.
* merchandise: a merchandise object containing the merchandise that will be expiring


## schedule <a name="schedule"></a>
###### [Back to Top](#top)
```json
"schedule":{
       "importance": 0.105,
       "schedules": {
              "regular": [],
              "gachi": [],
              "league": []
       }
}
```
The Schedules field contains the current map rotation for the modes available. It behaves much the same as the schedules endpoint, however each array only contains one time period object. It contains two fields,
* importance: a number between 0 and 1 that determines the position the data appears in the official app, is -1 if irrelevant.
* schedules: an object containing the "regular","gachi"(ranked), and "league" arrays, which in turn contain time period objects

## stats <a name="stats"></a>
###### [Back to Top](#top)
```json
"stats":{
       "importance": 0.105,
       "recents": []
}
```
The Stats field contains two fields,
* importance: a number between 0 and 1 that determines the position the data appears in the official app, is -1 if irrelevant.
* recents: an array of the four past battles. These follow the same general rules of battles stored on Splatnet, and are [simple Battle objects](https://github.com/msruback/MoNet2/wiki/Results-Endpoint#simple-battle-object)

## udemae <a name="rank"></a>
###### [Back to Top](#top)
Presumably League information is stored here. 