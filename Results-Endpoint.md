<a name="top"></a>
The results endpoint returns a JSON file containing the last 50 battles the user participated in. Battles 6 months old are deleted from this endpoint. Battles returned here are not particularly well defined, the specific result endpoint goes more into detail into specific battles.

## Location

https://app.splatoon2.nintendo.net/api/results

## Headers

Cookie: this header should contain the user's authentication cookie, in the format "iksm_token={cookie}".

X-Unique-Id: this header should contain the user's unique id. It is not required, however it is recommended to best mimic the official app.

## Response
Sample 
```json
{
       "unique_id": "0000000000000000000000",
       "summary":{},
       "results":[]
}
```

The Results endpoint returns a JSON file with three fields

* unique_id: This field contains the user's unique id, which is commonly passed as a header.
* summary: This field contains a summary object, which contains some statistics on the battles stored on Splatnet
* results: This field contains an array of simple battle objects, which represent the battle stored on Splatnet

### Summary Object
```json
"summary":{
       "victory_count": 27,
       "defeat_count": 23,
       "count": 50,
       "victory_rate": 0.54,
       "assist_count_average": 1.32,
       "special_count_average": 2.72,
       "kill_count_average": 7.44,
       "death_count_average": 4.22
}
```
The Summary object contains statistics calculated from the battles stored on Splatnet. It consists of 8 fields,
* victory_count: A field that contains the number of victories the user has had in the battles stored on Splatnet.
* defeat_count: A field that contains the number of defeats the user has had in the battles stored on Splatnet.
* count: A field that contains the total number of battles the user has stored on Splatnet.
* victory_rate: A field that contains the percent of battles the user has won stored as a decimal.
* assist_count_average: A field that contains the average amount of assists the user has over the battles stored on Splatnet.
* special_count_average: A field that contains the average use of specials that the user has over the battles stored on Splatnet.
* kill_count_average: A field that contains the average amount of kills the user has over the battles stored on Splatnet.
* death_count_average: A field that contains the average amount of deaths the user has over the battles stored on Splatnet.

## Simple Battle Object
The Simple Battle Object does vary depending on the type of the battle, however it is a lot simpler than the object recieved from the Specific Result object.
### Base Structure
```json
{
       "battle_number":"1231",
       "start_time": 1522525515,
       "stage": {},
       "type": "regular",
       "game_mode": {},
       "rule": {},
       "my_team_result": {},
       "other_team_result": {},
       "player_result": {}
}
```