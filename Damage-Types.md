Alembic allows you to semi-dynamically create custom damage type wrappers and damage types, along with their associated attributes, using almost entirely datapacks.

## For Mod Developers
Inside your mod's `resources` folder, create a folder called `defaultresources`. Inside that, a folder called `alembic_pack`, with a folder called `alembic` inside. Inside that, create a folder called `attribute_sets`. In here you will place your damage type attribute set JSONs. The remaining JSONs go into the data folder as per normal datapack JSONs. See the examples below for full path examples.

## For Modpack Developers
Inside the root directory of your modpack, you will find a folder called `globalresources` after you've ran the game at least once. In this folder, you'll create a folder - which can be named anything. In here, you will need `alembic_pack`, then inside that, `alembic`, then inside that again, `attribute_sets`. Here is where you will create your damage type attribute set JSONs. The remaining JSONs go into a datapack. See the examples below for full path examples.

### Particle Registry
For every particle you want to register via Alembic for a Particle tag, you must put the name (without the identifier) inside `particles.json` inside the `alembic` folder, the same place that the `attribute_sets` folder is.

## Datapack Structure

Example JSONs:  
`/defaultresources/alembic_pack/alembic/attribute_sets/arcane_damage.json` OR `root/globalresources/My Alembic Pack/alembic_pack/alembic/attribute_sets/arcane_damage.json`
```json
{
  "base_attribute_min": 0,
  "base_attribute_max": 1024.0,
  "base_attribute_default": 0,
  "resistance_potion": {
    "value": 0.1,
    "operation": "MULTIPLY_BASE",
    "base_duration": 600,
    "amplification_per_level": 1,
    "max_amplifier": 2,
    "color": "#9760FB",
    "recipe": {
      "reagent": "minecraft:lapis_lazuli",
      "base": {
        "id": "minecraft:potion",
        "Count": 1,
        "tag": {
          "Potion": "awkward"
        }
      }
    }
  }
}
```
`min`, `max`, and `default` are self explanatory.  
`resistance_potion` is an optional field, if it exists, Alembic will register a potion effect & potion item for this damage type, based on the stats inside the object.  
`max_amplifier` dictates the maximum level a resistance potion can be crafted to, e.g; `Arcane Shielding II` is a `max_amplifier` of 2.  
`recipe` takes in 2 item objects. These can be just a string, or a full object like in the example above.   

`data/alembic/damage_types/true_damage.json`
```json
{
  "priority": 1,
  "attributes": "alembic:true_damage",
  "particles": false,
  "enchant_reduction": false,
  "enchant_source": "mob",
  "color": "#FFFFFF",
  "tags": [
    {
      "tag_id": "alembic:particle_tag",
      "particle_options": {
        "type": "alembic:true_damage"
      },
      "player_only": true
    },
    {
      "tag_id": "alembic:particle_tag",
      "player_only": false,
      "particle_options": {
        "type": "alembic:frostbite"
      },
      "conditions": [
        {
          "condition_type": "alembic:damage_source",
          "damage_source": "FREEZE"
        }
      ]
    },
    {
      "tag_id": "alembic:particle_tag",
      "player_only": false,
      "particle_speed": 0.2,
      "particle_options": {
        "type": "alembic:wither_decay"
      },
      "conditions": [
        {
          "condition_type": "alembic:or",
          "conditions": [
            {
              "condition_type": "alembic:damage_source",
              "direct_entity": "minecraft:wither_skeleton"
            },
            {
              "condition_type": "alembic:damage_source",
              "damage_source": "witherSkull"
            },
            {
              "condition_type": "alembic:damage_source",
              "damage_source": "WITHER"
            }
          ]
        }
      ]
    }
  ]
}
```
To break this down:  
`priority` dictates loading priority of the JSON. A higher priority JSON will override all JSONs of a lower priority.  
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
      "max": 10,
      "level_difference": 5,
      "modifier_type": "resistance"
    }
```
`bonus_per_level` is how much of the attribute to give per level of this tag  
`max` is the maximum amount of the attribute this tag can give  
`level_difference` tells Alembic how often to give this bonus, 5 meaning every 5 levels in this example.
`modifier_type` refers to which corresponding attribute to allocate. This can be `resistance`, `shielding` or `absorption`.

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

## Conditions  
Conditions are a way to apply filters to tags. By default, the following conditions are present:  
- `alembic:and` - All predicates in the array must be met for the tag to run.  
- `alembic:damage_source` - You may filter by the `direct` or `indirect` entity, and/or by the `damage_source` id, when this condition is ran. The direct entity is the target, and the indirect entity is the attacker.  
- `alembic:not` - If the context for the condition is NOT what is specified in the condition predicate, the tag will run.  
- `alembic:or` - if any of the predicates in the list are met, the tag will run  


## Default Features
Alembic offers some bonus features and wrapping for 2 damage type ids: `physical_damage` and `fire_damage`. It will handle certain fire related things and attack damage related things differently if these are present.