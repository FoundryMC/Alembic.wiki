Damage Source Overrides allow you to take a pre-existing damage source and augment it to be handled as Alembic damage types.  
Example JSON: `data/alembic/overrides/base_override.json`
```json
{
  "priority": 1,
  "source_overrides": {
    "ALCHEMICAL": {"alchemical_damage": 1.0},
    "WITHER": {"alchemical_damage": 0.50, "true_damage": 0.50},
    "sting": {"alchemical_damage": 0.20, "physical_damage": 0.80},
    "allergy": {"alchemical_damage": 1.0},
    "OUT_OF_WORLD": {"true_damage": 1.0},
    "lightningBolt": {"true_damage": 1.0},
    "FREEZE": {"true_damage": 1.0},
    "witherSkull":{"true_damage": 0.10, "arcane_damage": 0.60, "physical_damage": 0.30},
    "FIRE": {"fire_damage": 1.0},
    "soulFire": {"fire_damage":  0.50, "arcane_damage":  0.5},
    "explosion.player": {"fire_damage": 0.50, "physical_damage": 0.50},
    "explosion": {"fire_damage": 0.50, "physical_damage": 0.50},
    "fireworks": {"fire_damage": 0.50, "physical_damage": 0.50},
    "fireball": {"fire_damage": 0.70, "physical_damage": 0.30},
    "DROWN": {"arcane_damage": 1.0},
    "MAGIC": {"arcane_damage": 1.0},
    "trident": {"arcane_damage": 0.25, "physical_damage": 0.75},
    "sonic_boom": {"arcane_damage": 0.50, "physical_damage": 0.50},
    "thorns": {"arcane_damage": 0.50, "physical_damage": 0.50},
    "evokerFangs": {"arcane_damage": 0.20, "physical_damage": 0.80},
    "guardianBeam": {"arcane_damage": 1.0},
    "ATTACK": {"physical_damage": 1.0},
    "mob": {"physical_damage": 1.0},
    "player": {"physical_damage": 1.0},
    "arrow": {"physical_damage": 1.0},
    "thrown": {"physical_damage": 1.0}
  }
}
```
`priority` works the same as all other Alembic JSONs.  
`source_overrides` contains damage sources mapped to an array which contains objects of damage types and their multiplier for that damage type. In this example JSON, the `soulFire` damage source, when taken by an entity, deals 50% of its damage as `fire_damage` and 50% of its damage as `arcane_damage`. Alembic has a list of wrapped damage source constants which will be appended to the bottom of this page. If the value is above `1.0`, Alembic will increase the damage by the multiplier instead, see `FIRE` in the example above.  
If you want to wrap a modded damage source, simply use the `messageId` of the damage source. This is the String used when creating a new DamageSource.

### Alembic Damage Source Wrappers
This list is a list of wrapped damage sources we think should be grouped together. The wrapper, in all caps, can be used in `source_overrides`s to handle all of the damage sources listed beside it together.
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