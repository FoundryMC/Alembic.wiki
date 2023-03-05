Damage Source Overrides allow you to take a pre-existing damage source and augment it to be handled as Alembic damage types.  
Example JSON: `data/alembic/overrides/base_override.json`
```json
{
  "id": "alembic",
  "priority": 1,
  "sourceOverrides": {
    "alchemical_damage": [{"ALCHEMICAL": 1.0}],
    "true_damage": [{"OUT_OF_WORLD": 0.75}],
    "fire_damage": [{"FIRE": 3.0}, {"FREEZE": 0.50}, {"soulFire":  0.5}],
    "arcane_damage": [{"DROWN": 1.0},{"MAGIC": 1.0},{"soulFire":  0.5}, {"FREEZE":  0.50}],
    "physical_damage": [{"ATTACK": 1.0}]
  }
}
```
`id` and `priority` work the same as all other Alembic JSONs.  
`sourceOverrides` contains damage types mapped to an array which contains objects of damage sources and their multiplier for that damage type. In this example JSON, the `soulFire` damage source, when taken by an entity, deals 50% of its damage as `fire_damage` and 50% of its damage as `arcane_damage`. Alembic has a list of wrapped damage source constants which will be appended to the bottom of this page. If the value is above `1.0`, Alembic will increase the damage by the multiplier instead, see `FIRE` in the example above.  
If you want to wrap a modded damage source, simply use the `messageId` of the damage source. This is the String used when creating a new DamageSource.

### Alembic Damage Source Wrappers
This list is a list of wrapped damage sources we think should be grouped together. The wrapper, in all caps, can be used in `sourceOverride`s to handle all of the damage sources listed beside it together.
* DROWN - "drown"
* FALL - "fall"
* PRICKED - "cactus", "sweetBerryBush"
* FIRE - "inFire", "onFire", "hotFloor"
* LAVA - "lava"
* SUFFOCATION - "suffocation"
* CRAM - "cramming"
* STARVE - "starve"
* IMPACT - "flyIntoWall"
* OUT_OF_WORLD - "outOfWorld"
* GENERIC - "generic"
* MAGIC - "magic"
* WITHER - "wither"
* CRUSHED - "anvil", "fallingBlock"
* DRAGON_BREATH - "dragonBreath"
* DRIED_OUT - "dryout"
* FREEZE - "freeze"
* PIERCED - "fallingStalactite", "stalagmite"
* ATTACK - "mob", "player"