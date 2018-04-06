<a name="top"></a>
Some Objects in the Splatnet API keep the same format to describe the same things, despite being found in separate endpoints. Gear, Stages, Weapons, and more can be found described using the same format from the schedule endpoint to the battles endpoints.

## Objects
* [Brand](#brand)
* [Gear](#gear)
* [Game Mode](#gamemode)
* [Player](#player)
* [Rule](#rule)
* [Skill](#skill)
* [Special](#special)
* [Splatfest](#splatfest)
* [Stage](#stage)
* [Sub](#sub)
* [User](#user)
* [Weapon](#weapon)

## Brand <a name="brand"></a>
###### [Back to Top](#top)
```json
"brand":{
       "id": "2",
       "name": "Krak-On",
       "image": "/images/brand/9ac5752790dd6dbdc7a427df95e1bfe89fe318e0.png",
       "frequent_skill":{}
}
```

The brand object is usually contained in a Standard [Gear](#gear) object. It describes the brand of a gear, containing four fields,
* id: A unique id for the brand
* name: The name of the brand in the requested language
* image: The location of the logo of the brand
* frequent_skill: A standard skill object contain the skill that the gear is most likely to roll. Note: This field does not appear for brands without frequent skills. This applies to Cuttlefish, Grizzco, and Amiibo branded gear.


## Gear <a name="gear"></a>
###### [Back to Top](#top)
```json
"gear":{
       "id": "21002",
       "kind": "head",
       "name": "Welding Mask",
       "rarity": 2,
       "thumbnail": "/images/head/9b23264d0019935aaeccc832ef4ef747757e8836.png",
       "image": "/images/head/680bf0003a876a5a2be4bc7108d7fb5dfd5c8789.png",
       "brand": {}
}
```
The gear object describes a piece of gear, be it something a player was wearing in a battle, or something for sale in Annie's shop. This object contains seven fields,
* id : A unique(amongst it's kind) id for the gear.
* kind : What type of gear it is ("head","clothes","shoes").
* name : The name of the gear in the language requested.
* rarity : The number of stars a piece of gear has. Note: Still have to determine if this changes for gear with an increased number of slots using Super Sea Snails.
* thumbnail : the location of a thumbnail of the gear.
* image : the location of the image of the gear.
* brand : A standard [brand](#brand) object that contains the gear's brand.

## Game Mode <a name="gamemode"></a>
###### [Back to Top](#top)
```json
"game_mode": {
       "key": "regular",
       "name": "Regular Battle"
}
```
The Game Mode object describes the game mode a battle or time period is. It consists of two objects,
* key: A field that contains the key for the mode. Use this field for comparisons, as it will stay the same for all languages and only change to reflect a change in mode. Values can be "regular", "gachi", "league", and "fes_solo".
* name: A field that contains the name of the mode in the requested languages. Use this for displaying the mode.

## Player <a name="player"></a>
###### [Back to Top](#top)
```json
"player_result":{
       "game_paint_point":1187,
       "assist_count":2,
       "kill_count":11,
       "death_count":1,
       "special_count":4,
       "player":{},
       "sort_score":0
}
```

## Rule <a name="rule"></a>
###### [Back to Top](#top)
```json
"rule": {
       "multiline_name": "Turf War",
       "name": "Turf War",
       "key": "turf_war"
}
```
The Rule object describes the rule that a Time Period or Battle has. It consists of three fields
* multiline_name: A field that presumably contains a formated string that allows the name to wrap
* name: A field that contains the name of the rule in the language requested
* key: A field that contains the key of the rule. This will not change based on language and should be used for comparisons. Values can be "turf_war", "splat_zones", "tower_control", "rainmaker", and "clam_blitz"


## Skill <a name="skill"></a>
###### [Back to Top](#top)
```json
"skill": {
       "id": "0",
       "name": "Ink Saver (Main)",
       "image": "/images/skill/04b1de71fba1f14197b9163503955c52fd74858b.png"
}
```
The Skill object describes an Ability that is on a piece of gear. Some abilities are not chunkable and can only be on certain kinds of gear. The Skill object consists of three fields,
* id: A unique id for the skill.
* name: The name of the skill in the requested language.
* image: The image of the skill. Note: This image does not have the black background that is present in the app and game.

## Special <a name="special"></a>
###### [Back to Top](#top)
```json
"special": {
       "id": "11",
       "name": "Baller",
       "image_a": "/images/special/3e9cd3e60367fbe82d6237a10fdc826d695b9fa0.png",
       "image_b": "/images/special/caf32476e5010e27a4ef9923dbe323978b1d7510.png"
}
```
The Special object describes a Special Weapon that is generally contained in a Weapon Object. This object contains four fields,
* id: The unique id of the special.
* name: The name of the special in the requested language.
* image_a: The location of an image of the special with a pink ink color.
* image_b: The location of an image of the special with a green ink color.

## Splatfest <a name="splatfest"></a>
###### [Back to Top](#top)

## Stage <a name="stage"></a>
###### [Back to Top](#top)
```json
"stage": {
       "id": "0",
       "name": "The Reef",
       "image": "/images/stage/98baf21c0366ce6e03299e2326fe6d27a7582dce.png"
}
```
The Stage Object describes a multiplayer stage in the standard rotation. Salmon Run and Single Player maps are not described using this object. This object consists of three fields,
* id: A unique id for the stage.
* name: The Name of the stage in the requested language.
* image: The Location of the image of the stage. Note: Stages added after the release of the game (Manta Maria onward) have a higher resolution image than those that released with the game.

## Sub <a name="sub"></a>
###### [Back to Top](#top)
```json
"sub": {
       "id": "0",
       "name": "Splat Bomb",
       "image_a": "/images/sub/d2eaeec524d28ef315a13f8a9e11dd1039cb78aa.png",
       "image_b": "/images/sub/b13bf755b279af83904892fae01cd98c866dfec7.png"
}
```
The Sub object describes a Sub Weapon, and is generally contained inside of a Weapon object. This object contains four fields,
* id: A unique id for the sub weapon.
* name: The name of the sub weapon in the requested language.
* image_a: The location of an image of the sub weapon with pink ink colors.
* image_b: The location of an image of the sub weapon with green ink colors.

## User <a name="user"></a>
###### [Back to Top](#top)
```json
"player": {
       "principal_id": "1234567890abc",
       "nickname": "MattyWatty",
       "player_rank": 40,
       "star_rank": 0,
       "udemae": {},
       "head_skills": {},
       "head": {},
       "clothes_skills": {},
       "clothes": {},
       "shoes_skills": {},
       "shoes": {}
}
```

## Weapon <a name="weapon"></a>
###### [Back to Top](#top)
```json
"weapon": {
       "id": "200",
       "name": "Luna Blaster",
       "image": "/images/weapon/3f840ce3cc5ac0b8cbf7451079b57e807d8b95f1.png",
       "thumbnail": "/images/weapon/2764365e99414ebb3f8b62548beb4dd5f65b70b2.png",
       "sub": {},
       "special": {}
}
```
The Weapon Object describes a weapon. It consists of six fields,
* id: The unique id of the weapon. Note: Weapon ids can be used to determine the "class", "sub-class", and "variation" of a weapon.
* name: The name of the weapon in the requested language.
* image: The location of an image of the weapon.
* thumbnail: The location of a thumbnail of the weapon.
* sub: a [standard sub object](#sub) describing the weapon's sub weapon.
* special: a [standard special object](#special) describing the weapon's special weapon.

### Weapon Id Ranges
Weapon ids can be used to determine what "class" and "subclass" a weapon is.

|             |  Shooters (0000) |  Brushes (1000)   | Chargers (2000) | Sloshers (3000) | Splatlings (4000) | Dualies (5000) | Brellas (6000) |
|:-----------:|:----------:|:----------:|:--------:|:--------:|:----------:|:-------:|:-------:|
|  0 \- 99    |  Shooters  |  Rollers   | Chargers | Sloshers | Splatlings | Dualies | Brellas |
| 100 \- 199  |            |  Brushes   |          |          |            |         |         |
| 200 \- 299  |  Blasters  |            |          |          |            |         |         |
| 300 \- 399  | Nozzlenoses |            |          |          |            |         |         |
| 400 \- 499  |  Squeezer  |            |          |          |            |         |         |

Weapon ids can also be used to determine whether a weapon is a variation or an original, using the last digit.

|   |     0    |     1     | 2 | 3 | 4 |   5  | 6 | 7 | 8 | 9 |
|:-:|:--------:|:---------:|:-:|:-:|:-:|:----:|:-:|:-:|:-:|:-:|
|   | Original | Variation |   |   |   | Hero |   |   |   |   |
