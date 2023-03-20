Alembic allows you to semi-dynamically create custom damage type wrappers and damage types, along with their associated attributes, using almost entirely datapacks.

## For Modders
If you want to register custom damage types for your mod and have them always be present, all you need to do is call `AlembicAPI.addDefaultDamageType(String)`. The string you supply to this method should be the damage type id without the mod id prefix, for example `AlembicAPI.addDefaultDamageType("fire_damage")`, as Alembic will handle the parsing for you. This method should be called somewhere in your mods constructor.

## For Modpack Developers
For modpack developers, adding a custom damage type to be registered is almost as simple. Inside `alembic-common.toml` in the config folder, you will find the `types` array. Simply add your damage type id here, without the mod id prefix as mentioned above. Check the default config for examples.

## Datapack Structure

Example JSON:
`data/alembic/damage_types/true_damage.json`
```json
{
  "priority": 1,
  "id": "true_damage",
  "min": 0.0,
  "max": 8.0,
  "default": 0.0,
  "shielding": true,
  "absorption": true,
  "resistance": true,
  "particles": false,
  "color": "#FFFFFF",
  "tags": [
    {
      "id": "AlembicParticleTag",
      "properties": [
        {
          "alembic:true_damage": [1, 1, 1, 1]
        }
      ]
    }
  ]
}
```
To break this down:  
`priority` dictates loading priority of the JSON. A higher priority JSON will override all JSONs of a lower priority.  
`id` must match the id you put in your config/called in the method.  
`min`, `max`, and `default` set the values of the corresponding properties of the damage type attribute for all entities.  
`shielding`, `absorption`, and `resistance` tell Alembic whether or not to register corresponding shielding (armor-adjacent), absorption (like vanilla) or resistance (like vanilla resistance) attributes for the damage type.  
`particles` lets Alembic know to register a particle effect for this damage type. This requires a particle JSON (same as vanilla) and a texture in `alembic/textures/particle`  
`color` dictates the color used when damage types are displayed anywhere, for example in chat if they are printed by a tag.  

Tags are quite complicated. They are basically functions you can assign to damage types which are ran at various times. Here is a breakdown of all tags in base Alembic:
### AlembicNoParticleTag
This is the most basic tag there is, it does nothing. Nothing at all.

### AlembicParticleTag
This tag allows you to spawn a burst of particles when an entity takes damage.  
```json
    {
      "id": "AlembicParticleTag",
      "properties": [
        {
          "alembic:arcane_damage": [1,1,1,1]
        }
      ]
    }
```
The properties here accepts a single object, which takes a resource location of the particle type to summon, and then an array holding the `r,g,b,a` values to use if it is a vanilla dust particle.

### AlembicPerLeveltag
This tag allows you to give the player an associated attribute whenever they reach a certain level milestone, up to a cap.  
```json
    {
      "id": "AlembicPerLevelTag",
      "properties": [
        {
          "perLevel": 1,
          "max": 10,
          "levelDifference": 5,
          "type": "resistance"
        }
      ]
    }
```
`perLevel` is how much of the attribute to give per level of this tag  
`max` is the maximum amount of the attribute this tag can give  
`levelDifference` tells Alembic how often to give this bonus, 5 meaning every 5 levels in this example.
`type` refers to which corresponding attribute to allocate. This can be `resistance`, `shielding` or `absorption`.

### AlembicExtendFireTag
This tag simply extends the duration of fire on the affected entity.  
```json
        {
          "multiplier": 0.25,
          "ignoredSources": [
            "inFire",
            "onFire",
            "lava"
          ]
        }
```
`multiplier` tells Alembic what percentage of the damage should be added to the fire duration. 0.25 meaning 25% of the damage value should be added to the fire duration.  
`ignoredSources` dictates what damage sources to ignore this damage type from when adding fire time, in this example being inFire, in lava, or onFire will not add time to your fire duration, but taking fire damage from other sources will.  

### AlembicHungerTag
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