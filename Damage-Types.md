Alembic allows you to semi-dynamically create custom damage type wrappers and damage types, along with their associated attributes, using almost entirely datapacks.

## For Modders
If you want to register custom damage types for your mod and have them always be present, all you need to do is call `AlembicAPI.addDefaultDamageType(String)`. The string you supply to this method should be the damage type id without the mod id prefix, for example `AlembicAPI.addDefaultDamageType("fire_damage")`, as Alembic will handle the parsing for you. This method should be called somewhere in your mods constructor.  

To add a potion for one of your damage types resistance attribute (absorption, resistance, shielding), you must call `AlembicAPI.addDefaultPotionEffect(String)`.

To add an Alembic animated particle type, you must call `AlembicAPI.addDefaultParticle(String)`

## For Modpack Developers
For modpack developers, adding a custom damage type to be registered is almost as simple. Inside `alembic-common.toml` in the config folder, you will find the `types` array. Simply add your damage type id here, without the mod id prefix as mentioned above. Check the default config for examples.  

To add a potion effect for one of your damage types resistance attribute, you must add your damage type id to the `potion_effects` list.  

To add an Alembic animated particle type, you must add your damage type id to the `particles` list.

## Datapack Structure

Example JSON:
`data/alembic/damage_types/true_damage.json`
```json
{
    "priority": 1,
    "min": 0.0,
    "max": 1024.0,
    "default": 0.0,
    "shielding": false,
    "absorption": true,
    "resistance": true,
    "particles": true,
    "enchant_reduction": true,
    "enchant_source": "mob",
    "color": "#F14700",
    "tags": [
        {
            "tag_id": "alembic:particle_tag",
            "particle_options": {
                "type": "alembic:fire_damage"
            },
            "player_only": true
        },
        {
            "tag_id": "alembic:particle_tag",
            "particle_options": {
                "type": "minecraft:flame"
            },
            "particle_speed": 0.05,
            "player_only": false,
            "filters": [
                {
                    "player_only": false,
                    "damage_source": "soulFire",
                    "particle_options": {
                        "type": "minecraft:soul_fire_flame"
                    },
                    "particle_speed": 0.05
                },
                {
                    "entity_type": "minecraft:player",
                    "player_only": true,
                    "item": "minecraft:powder_snow_bucket",
                    "particle_options": {
                        "type": "alembic:frostbite"
                    },
                    "particle_speed": 0.35
                }
            ]
        },
        {
            "tag_id": "alembic:extend_fire_tag",
            "multiplier": 0.25,
            "ignored_sources": [
                "inFire",
                "onFire",
                "lava",
                "soulFire"
            ]
        }
    ],
    "potion": {
        "attribute": "resistance",
        "value": 0.1,
        "operation": "MULTIPLY_BASE",
        "vanilla_override": true,
        "immunities": [
            "onFire",
            "inFire",
            "lava",
            "soulFire",
            "hotFloor"
        ],
        "max_level": 2
    }
}
```
To break this down:  
`priority` dictates loading priority of the JSON. A higher priority JSON will override all JSONs of a lower priority.  
`id` must match the id you put in your config/called in the method.  
`min`, `max`, and `default` set the values of the corresponding properties of the damage type attribute for all entities.  
`shielding`, `absorption`, and `resistance` tell Alembic whether or not to register corresponding shielding (armor-adjacent), absorption (like vanilla) or resistance (like vanilla resistance) attributes for the damage type.  
`particles` lets Alembic know to register a particle effect for this damage type. This requires a particle JSON (same as vanilla) and a texture in `alembic/textures/particle`  
`color` dictates the color used when damage types are displayed anywhere, for example in chat if they are printed by a tag.  
`enchant_reduction` tells Alembic whether or not to reduce this damage type with enchantments, only Protection currently.
`enchant_source` must be mob, more may come in the future.

Tags are quite complicated. They are basically functions you can assign to damage types which are ran at various times. Here is a breakdown of all tags in base Alembic:
### No Particle Tag
This is the most basic tag there is, it does nothing. Nothing at all.

### Particle Tag
This tag allows you to spawn a burst of particles when an entity takes damage.  
```json
    {
      "tag_id": "alembic:particle_tag",
      "particle_options": {
        "type": "alembic:true_damage"
      },
      "player_only": true,
      "filters": [
        {
          "player_only": false,
          "damage_source": "freeze",
          "particle_options": {
            "type": "alembic:frostbite"
          }
        }
      ]
    }
```  
`particle_options` tells Alembic which particle to create and its attributes when created. Most particles just require a type, which is the same as you would use for the `/particle` command. Some particle types, like dust, also require `"color": [r,g,b]` for example. Other modded particle types will have their own particle options. View their source or ask their dev for more info on them.  
`player_only` dictates whether or not this particle should only appear if the damage type is dealt by a player.  
`filters` allows you to filter the particle tag and specify different particles for specific cases. For example, in the JSON above, if the damage source that dealt this damage type is "freeze", instead of spawning the `alembic:true_damage` particle, spawn the `alembic:frostbite`particle instead. Valid properties for a filter object are:  
- `damage_source` (takes a damage source ID string or an Alembic wrapped source id string)
- `entity_type` (takes an entity resource location, e.g `minecraft:cow`)
- `item` (takes an item id, requires `entity_type` to be `minecraft:player` for now)
- `particle_speed` (alters speed at which particles created by the filter move)
- `player_only` (same as base tag, overrides for this filter instance)

`particle_speed` alters the speed at which particles created by the filter move.

### Per Level Tag
This tag allows you to give the player an associated attribute whenever they reach a certain level milestone, up to a cap.  
```json
    {
      "tag_id": "alembic:per_level_tag",
      "bonus_per_level": 1,
      "max": 15,
      "level_difference": 2,
      "attribute_type": "absorption"
    }
```
`bonus_per_level` is how much of the attribute to give per level of this tag  
`max` is the maximum amount of the attribute this tag can give  
`level_difference` tells Alembic how often to give this bonus, 5 meaning every 5 levels in this example.
`attribute_type` refers to which corresponding attribute to allocate. This can be `resistance`, `shielding` or `absorption`.

### Extend Fire Tag
This tag simply extends the duration of fire on the affected entity.  
```json
        {
            "tag_id": "alembic:extend_fire_tag",
            "multiplier": 0.25,
            "ignored_sources": [
                "inFire",
                "onFire",
                "lava",
                "soulFire"
            ]
        }
```
`multiplier` tells Alembic what percentage of the damage should be added to the fire duration. 0.25 meaning 25% of the damage value should be added to the fire duration.  
`ignored_sources` dictates what damage sources to ignore this damage type from when adding fire time, in this example being inFire, in lava, or onFire will not add time to your fire duration, but taking fire damage from other sources will.  

### Hunger Tag
This tag gives an amount of an attribute based on the players hunger value.
```json
    {
      "tag_id": "alembic:hunger_tag",
      "attribute": "resistance",
      "hunger_amount": 8,
      "amount": -1,
      "uuid": "f8c3de3d-1fea-4d7c-a8b0-29f63c4c3454",
      "operation": "ADDITION"
    }
```
`attribute` is the attribute of this damage type to give based on the hunger value.
`hunger_amount` is how often to give this attribute. 8 = every 8 hunger points, or every 4 shanks.
`amount` is how much to give each time this attribute is given.
`uuid` is a Java UUID to uniquely identify this hunger modifier.
`operation` is the Attribute Modifier Operation for this. Valid values are `ADDITION`, `MULTIPLY_TOTAL`, `MULTIPLY_BASE`.

## Potion
Adding the `potion` object to your damage type lets Alembic know to update and display potions for your damage type's resistance effect.
```json
"potion": {
        "attribute": "resistance",
        "value": 0.1,
        "operation": "MULTIPLY_BASE",
        "vanilla_override": true,
        "immunities": [
            "onFire",
            "inFire",
            "lava",
            "soulFire",
            "hotFloor"
        ],
        "max_level": 2
    }
```
This feature is heavily WIP, so expect features inside the JSON to not function as they should. 
Alembic currently registers a 10% and a 20% resistance potion for each damage type added to the potions list.  


## Default Features
Alembic offers some bonus features and wrapping for 2 damage type ids: `physical_damage` and `fire_damage`. It will handle certain fire related things and attack damage related things differently if these are present.