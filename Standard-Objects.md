Some Objects in the Splatnet API keep the same format to describe the same things, despite being found in separate endpoints. Gear, Stages, Weapons, and more can be found described using the same format from the schedule endpoint to the battles endpoints.

## Objects
* [Brand](#brand)
* [Gear](#gear)
* Skill
* Special
* Splatfest
* Stage
* Sub
* Weapon

## Brand <a name="brand"></a>

```json
"brand":{
       "id":"97",
       "name":"Grizzco",
       "image":"/images/brand/ec85f17c315e0a1ea4dee55041fd30a88d6aba93.png"
       "frequent_skill":{}
}
```

The brand object is usually contained in a Standard [Gear](#gear) object. It describes the brand of a gear, containing four fields,
* id: A unique id for the brand
* name: The name of the brand in the requested language
* image: The location of the logo of the brand
* frequent_skill: A standard skill object contain the skill that the gear is most likely to roll. Note: Despite the example including this field for Grizzco, this field does not appear for brands without frequent skills. This also applies to Cuttlefish and Amiibo branded gear.


## Gear <a name="gear"></a>

```json
"gear":{
       "id":"21002",
       "kind":"head",
       "name":"Welding Mask",
       "rarity":2,
       "thumbnail":"/images/head/9b23264d0019935aaeccc832ef4ef747757e8836.png",
       "image":"/images/head/680bf0003a876a5a2be4bc7108d7fb5dfd5c8789.png",
       "brand":{}
}
```
