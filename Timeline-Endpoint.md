# Timeline Endpoint <a name="top"></a>
The timeline endpoint returns a JSON file containing the information used to populated the frontpage of the official app. Data is provided on challenges, new weapons, the map rotation, Salmon Run, Annie's shop, recent battles, rank changes, as well as the player's unique id. The data in this endpoint is mostly only the most recent items, and can be obtain from other endpoints in a more complete format. However, the weapon_availability field contains new weapons that are being released, and the coop field contains the reward_gear field, which has this months Salmon Run gear stored in it.

## Headers

Cookie: this header should contain the user's authentication cookie, in the format "iksm_token={cookie}".

X-Unique-Id: this header should contain the user's unique id. It is not required, however it is recommended to best mimic the official app.

## Response

The response consists of a JSON object with eight fields. These are
* [unique_id](#id)
* [weapon_availability](#weapon)
* [challenge](#challenge)
* [coop](#coop)
* onlineshop
* schedule
* stats
* udemae

## unique_id <a name="id"></a>
###### [Back to Top](#top)

This field contains the user's unique id, which is commonly passed as a header.

### weapon_availability <a name="weapon"></a>

Sample 
```json
"weapon_availability":{
       "importance": 0.5,
       "availabilities":[
       ]
}
```

This field is a JSON object that contains two fields
* importance: a number between 0 and 1 to determine the position the data appears in the official app, is -1 if irrelevant.

```json
{
    "release_time": 1519437600,
    "weapon":{}
}
```

* availabilities: a JSON array that will contain JSON objects with these two fields  
  * release_time: an epoch time(in seconds) when the weapon will be released
  * weapon: a standard weapon object

About a day before a new weapon is released, until about a day after, they will appear in availabilities with their release times.

---
## challenge <a name="challenge"></a>
###### [Back to Top](#top)
Sample 
```json
"challenge":{
       "importance": 0.1,
       "paint_points":927577,
       "next_challenge":{},
       "last_archived_challenge":{}
}
```

This field is a JSON object that contains four fields
* importance: a number between 0 and 1 that determines the position the data appears in the official app, is -1 if irrelevant.
* paint_points: the amount of ink the player has inked.
* next_challenge: this field is a challenge object that contains the challenge that is currently being worked toward.
* last_archived_challenge: this field is a challenge object that contains the last challenge completed.

### Challenge Object
Sample 
```json
       "last_archived_challenge":{
                 "paint_points":611000,
                 "name":"Monaco",
                 "image":"/images/challenge/5758acd12ffff602c526bacd710b918f42647afe.png",
                 "key":"principality_of_monaco"
       }
```

The challenge object contains four fields,
* paint_points: the amount of ink the player has to ink to achieve the challenge.
* name: the name of the challenge in the user's language.
* image: the end of the url where the image for the challenge is hosted.
* key: a constant name that is not dependable on language.

---

## coop <a name="coop"></a>
###### [Back to Top](#top)
```json
"coop":{
       "importance": 0.7,
       "reward_gear":{},
       "schedule":{}
}
```

This field is an object with three fields,
* importance: a number between 0 and 1 that determines the position the data appears in the official app, is -1 if irrelevant.
* reward gear: an object that describes the current month's reward gear.
* schedule: The current or upcoming Salmon Run Shift.

### Reward Gear
```json
       "reward_gear":{
                 "available_time": 1517443200,
                 "gear":{
                       "id":"21002",
                       "kind":"head",
                       "name":"Welding Mask",
                       "rarity":2,
                       "thumbnail":"/images/head/9b23264d0019935aaeccc832ef4ef747757e8836.png",
                       "image":"/images/head/680bf0003a876a5a2be4bc7108d7fb5dfd5c8789.png",
                       "brand":{
                              "id":"97",
                              "name":"Grizzco",
                              "image":"/images/brand/ec85f17c315e0a1ea4dee55041fd30a88d6aba93.png"
                       }
                  }
       }
```
The reward gear object is quite simple, consisting of two fields,
* available_time: epoch time of when the gear becomes available.
* gear: a gear object that contains the reward gear.


### Schedule Object
```json
       "schedule":{
                 "start_time":1519171200,
                 "end_time":1519279200,
                 "stage":{
                        "name":"Marooner's Bay",
                        "image":"/images/coop_stage/e07d73b7d9f0c64e552b34a2e6c29b8564c63388.png"
                 },
                 "weapons":[
                        {
                         "id":"200",
                         "name":"Luna Blaster",
                         "image":"/images/weapon/3f840ce3cc5ac0b8cbf7451079b57e807d8b95f1.png",
                         "thumbnail":"/images/weapon/2764365e99414ebb3f8b62548beb4dd5f65b70b2.png",
                         "sub":{
                               "id":"0",
                               "name":"Splat Bomb",
                               "image_a":"/images/sub/d2eaeec524d28ef315a13f8a9e11dd1039cb78aa.png",
                               "image_b":"/images/sub/b13bf755b279af83904892fae01cd98c866dfec7.png"
                         },
                         "special":{
                               "id":"11",
                               "name":"Baller",
                               "image_a":"/images/special/3e9cd3e60367fbe82d6237a10fdc826d695b9fa0.png",
                               "image_b":"/images/special/caf32476e5010e27a4ef9923dbe323978b1d7510.png"
                         }
                       }
                 ]
       }

```

The schedule object consists of five fields,
* start_time: the epoch time of when current/upcoming salmon run shift started/will start.
* end_time: the epoch time of when the current/upcoming salmon run shift will end.
* stage: an object with the name and image of the salmon run stage the current/upcoming shift is on. NOTE: This is not a standard Stage Object
* weapons: a list of standard weapon objects containing the weapons that will be available in the next shift

---