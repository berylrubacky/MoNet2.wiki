# Timeline Endpoint
The timeline endpoint returns a JSON file containing the information used to populated the frontpage of the official app. Data is provided on challenges, new weapons, the map rotation, Salmon Run, Annie's shop, recent battles, rank changes, as well as the player's unique id. The data in this endpoint is mostly only the most recent items, and can be obtain from other endpoints in a more complete format. However, the weapon_availability field contains new weapons that are being released, and the coop field contains the reward_gear field, which has this months Salmon Run gear stored in it.

## Headers

Cookie: this header should contain the user's authentication cookie, in the format "iksm_token={cookie}".

X-Unique-Id: this header should contain the user's unique id. It is not required, however it is recommended to best mimic the official app.

## Response

The response consists of a JSON object with eight fields. These are
* [unique_id](#id)
* [weapon_availability](#weapon)
* [challenge](#challenge)
* coop
* onlineshop
* schedule
* stats
* udemae

### unique_id <a name="id"></a>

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

* availabilities: a JSON array that will contain JSON objects with these two fields  
  * release_time: an epoch time(in seconds) when the weapon will be released
  * weapon: a standard weapon object

About a day before a new weapon is released, until about a day after, they will appear in availabilities with their release times.


### challenge <a name="challenge"></a>

Sample 
```json
"challenge":{
       "importance": 0.1,
       "paint_points":927577,
       "next_challenge":{
                 "paint_points": 1031000,
                 "name":"Central Park",
                 "image":"/images/challenge/5758acd12ffff602c526bacd710b918f42647afe.png",
                 "key":"central_park"
       },
       "last_archived_challenge":{
                 "paint_points":611000,
                 "name":"Monaco",
                 "image":"/images/challenge/5758acd12ffff602c526bacd710b918f42647afe.png",
                 "key":"principality_of_monaco"
       }
}
```

This field is a JSON object that contains four fields
* importance: a number between 0 and 1 that determines the position the data appears in the official app, is -1 if irrelevant.
* paint_points: the amount of ink the player has inked.
* next_challenge: this field is a challenge object that contains the challenge that is currently being worked toward.
* last_archived_challenge: this field is a challenge object that contains the last challenge completed.

The challenge object contains four fields,
* paint_points: the amount of ink the player has to ink to achieve the challenge.
* name: the name of the challenge in the user's language.
* image: the end of the url where the image for the challenge is hosted.
* key: a constant name that is not dependable on language.

## coop <a name="coop"></a>
