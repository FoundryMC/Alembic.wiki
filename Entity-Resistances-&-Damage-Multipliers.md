This feature allows you to give entities resistances to certain damage types, and augment their outgoing damage to be other damage types.
`data/alembic/mobs/zoglin.json`
```json
{
  "id": "alembic:zoglin",
  "priority": 1,
  "type": "minecraft:zoglin",
  "resistances": {
    "alchemical_damage": 1.25,
    "physical_damage": 1.0,
    "fire_damage": 1.20,
    "arcane_damage": 1.0,
    "true_damage": 0.0
  },
  "damage": {
    "fire_damage": 0.50,
    "physical_damage": 0.25,
    "alchemical_damage": 0.25
  },
  "ignoredSources": [
    "onFire",
    "inFire",
    "soulFire"
  ]
}
```
`id` is the id of this entity modifier.  
`priority` works the same as in damage type JSONs.  
`type` dictates which entity type to apply this to.  
`resistances` is an object containing each damage type they have resistances for, along with its corresponding resistance multiplier. `1.25` means they have 1.25x resistance to this damage type, so they take 25% less damage. This works the same in reverse, so `0.80` means they have 0.80x resistance, taking 20% more damage.  
`damage` splits their outgoing damage into the damage types contained here, divided up by the float values associated with them. The values in here **MUST** add up to 1.  
`ignoredSources` is a list of damage sources that the entity is completely immune to.  