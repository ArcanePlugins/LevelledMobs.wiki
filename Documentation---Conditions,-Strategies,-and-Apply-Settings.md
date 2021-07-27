```
This page was last updated for LevelledMobs 3.1.0 b472
```

***

> ### Note: Some config options utilize a custom `MODALLIST` to configure it.
> ### Below demonstrates how to use the MODALLIST feature:

```yml
entities:
  allowed-list: ['']
  allowed-groups: ['']
  excluded-list: ['']
  excluded-groups: ['']
  merge: true
```

Some `MODALLIST` config options cannot utilize the '-groups' line, as those are limited to Entity and Biome custom or universal groups. If you wish to combine the lists of two different `MODALLIST` from the Default-Rule and a Custom Rule, then simply add a `merge: true` take to the end of the config lines to combine the two lists together.
Remember that these represent a condition being met before any settings are actually applied. What you are selecting using a `MODALLIST` are groups or individual entities which would either be excluded from or added to the list of entities to have the Custom Rule applied to. A good example of this situation would be the first default Custom Rule which disables levelling to passive entities. This list creates an 'allowed' list of entities, excluding all others, to apply the custom rule of 'disabling levelling' to these entities. 

***

# Conditions:

These represent the many various checks available against an entity before any **Strategies** or **Apply-Settings** are applied.

```yml
  conditions:
    minLevel: 1
    maxLevel: 50
    chance: 1.0
    stop-processing: true
    mob-customname-status: EITHER
    mob-tamed-status: EITHER
    worlds:
    apply-above-y: 62
    apply-below-y: 62
    allowed-worldguard-regions:
    allowed-spawn-reasons:
    custom-names:
    entities:
    biomes:
    mythicmobs-internal-names:
    apply-plugins:
    level-plugins:
```

* `minLevel:` / `maxLevel:` - These are special config options that are specifically checking for a level AFTER LM has calculated the level of an entity. There are very rare instances where this could even be used.
* `chance:` - This represents the percent chance of a Custom Rule occurring. It will otherwise be skipped.
* `stop-processing:` - This represents a forced stop on the processing of the queued stack of rules. Once a rule has trigged which contains this config line, it will prevent any future Custom Rules from being processed for that particular entity.
* `mob-customname-status:` / `mob-tamed-status:` - These config options represent a check against whether an entity has a set CustomName or has been tamed. These tags have the following options:
  * `NOT_SPECIFIED` - The Default status, essentially not checked or utilized
  * `EITHER` - The entity's CustomName or tamed status does not matter
  * `NAMETAGGED` / `TAMED` - The entity needs to have a CustomName or be tamed
  * `NOT_NAMETAGGED` / `NOT_TAMED` - The entity needs to NOT have a CustomName or NOT be tamed
* `worlds:` - A `MODALLIST` config option, this represents a check against the world of the entity.
* `apply-above-y:` / `apply-below-y:` - This checks whether the entity is above or below a specific Y coordinate.
* `min-distance-from-spawn:` / `max-distance-from-spawn:` - This checks whether the entity is within a specific minimum or maximum distance from the spawn coordinates.
* `allowed-worldguard-regions:` - A `MODALLIST` config option, this represents a check against the WorldGuard region where the entity spawned.
* `allowed-spawn-reasons:` - A `MODALLIST` config option, this represents a check against the possible spawn reasons. For example, `SPAWNER`.
* `custom-names:` - A `MODALLIST` config option, this represents a check against an entity's CustomName when a level is freshly applied.
* `entities:` - A `MODALLIST` config option, this represents the entities which the Custom Rule would apply to.
* `biomes:` - A `MODALLIST` config option, this represents a check against the biome where the entity spawned.
* `mythicmobs-internal-names:` - A `MODALLIST` config option, this represents a check against the internal names for MythicMob's custom mobs.
* `apply-plugins:` - A `MODALLIST` config option, this represents a check against whether the spawned entity came from an approved plugin.
* `level-plugins:` - Functions in a similar fashion to `apply-plugins:` above, utilizing a different format used in Default Rules for convenience (though they are interchangeable).



***

# Strategies:

WIP

***

# Apply-Settings:

WIP

***