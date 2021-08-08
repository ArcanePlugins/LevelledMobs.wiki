```
This page was last updated for LevelledMobs 3.1.1 b481
```

***

> Note: Some config options utilize a custom `MODALLIST` to configure it.  
> Below demonstrates how to use the MODALLIST feature:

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

> ## Distance from Spawn Levelling / Blended Levelling

```yml
strategies:
  distance-from-spawn:
    increase-level-distance: 150
    start-distance: 250
    spawn-location:
      x: default
      z: default
    blended-levelling:
      enabled: false
      transition-y-height: 62
      lvl-multiplier: 0.05
      multiplier-period: 10
      scale-downward: true
```

This strategy enables 'Distance from Spawn' Levelling.
* `distance-from-spawn:` - This enables the levelling system.
* `increase-level-distance:` - This represents the number of blocks before the next level increase occurs.
* `start-distance:` - This represents the number of blocks from spawn before the `increase-level-distance:` begins counting.
* `spawn-location:` `x:` `z:` - This allows you to adjust the 'spawn' location which LM utilizes for this feature. By leaving it as `default`, it will use your world's set spawn coordinates. You can change this by adjusting the X and Z coordinates.
* `blended-levelling:` `enabled:` - This system represents the start of the **Blended Levelling** addon to **Distance from Spawn** levelling. This is not it's own levelling system, but rather an attachment to the Distance from Spawn system. When this is enabled, it will continue to use your Distance from Spawn levelling for any entities spawned at `transition-y-height:`. Based on the default settings, any entities which spawn at a higher Y-Coordinate will have their level decrease, while those spawned further underground will increase in level, in relation to the current Spawn Distance level.
* `transition-y-height:` - This represents the Y-coordinate where Spawn Distance Levelling would apply exactly, and where the transition line between a level increase or decrease trend would occur.
* `lvl-multiplier:` - This represents the multiplier applied to the expected Spawn Distance level, applied exponentially every `multiplier-period:` in both directions from the `transition-y-height:`. If the `multiplier-period:` is low, or the `lvl-multiplier:` is high, then entities will increase or decrease in levels at faster rates as you go further from spawn and the multiplier continues to multiply.
* `multiplier-period:` - This represents the number of blocks from the `transition-y-height:` before a `lvl-multiplier:` is applied. 
* `scale-downward:` - This setting will determine in what direction the levels would increase from the `transition-y-height:`. When set to `true`, any entity spawned below this transition line will have a positive level multiplier applied, while those above the transition will have a negative multiplier. If this is set to false, then the reverse is true.

> ### Here are the formula used to calculate the final applied level when using Spawn Distance Levelling combined with Blended Levelling
> ### The 'postResult' is the final result applied to the entity.
> 
> preResult = (((( transition-y-height: - entityYCoordinate ) / multiplier-period: ) x lvl-multipler: ) x distanceFromSpawnLevel )
> 
> postResult = ( round( preResult ) + distanceFromSpawnLevel )
> 



> ## Y-Coordinate Levelling

```yml
strategies:
  y-coordinate:
    start: 100
    end: 20
    period: 0
```

This strategy enables 'Y-Coordinate' Levelling.
* `y-coordinate:` - This enables the levelling system.
* `start:` - This represents the starting Y-Coordinate, where entities are the lowest level.
* `end:` - This represents the ending Y-Coordinate, where entities are the highest level.
* `period:` - Any value in this position will override the 'end:' config option, instead counting the number of blocks in increments of this value starting from the 'start:' value, increasing the level every 'period:'.



> ## Weighted-Random Levelling

```yml
strategies:
  weighted-random:
    1-2: 5
    3-4: 4
    5-6: 3
    7-8: 2
    9-10: 1
    lvl-lvl: chance
```

> The above weighted random will generate a list of numbers, using the 'weight' value listed on the right to increase or decrease the chance of the level being randomly selected.
> 
> 1, 1, 1, 1, 1, 2, 2, 2, 2, 2, 3, 3, 3, 3, 4, 4, 4, 4, 5, 5, 5, 6, 6, 6, 7, 7, 8, 8, 9, 10
> 

This strategy enables 'Weighted Random' Levelling.
* `weighted-random:` - This enables the levelling system.
* `lvl-lvl:` - These represent the level ranges which will have their own weights applied, affecting how 'random' the entities will spawn. 

> ## True Random Levelling / Lower Level Bias Factor

```yml
strategies:
  random: true
  lower-mob-level-bias-factor: 5
```

This strategy enables 'True Random' Levelling.
* `random: true` - This enables the levelling system.
* `lower-mob-level-bias-factor:` - These will apply a similar effect to the weighted random levelling strategy, but with far less control. The only applicable values here are `0-9`.

> ## Player Levelling

```yml
strategies:
  player-levelling:
    match-level: true
    use-player-max-level: true
    player-level-scale: 1.0
    level-cap: 30
    tiers:
      1-15: 1-10
      16-30: 11-20
      31-45: 21-25
      v1-v2: lvl-lvl
    variable: '%level%'
```

This strategy has special settings located within the `settings.yml` file.
[Check here for details](https://github.com/lokka30/LevelledMobs/wiki/Documentation---settings.yml#player-levelling-strategy-settings)!
By default, entities will update every five seconds based on the nearest player within 250 RAYTRACED distance.

This strategy enables 'Player' Levelling.
* `player-levelling:` - This enables the levelling system.
* `match-level:` - This will use the nearest player's current Minecraft level when determining entity level through the `tiers:` structure.
* `use-player-max-level:` - This will use the nearest player's current Minecraft level as the level to apply to the nearest entity.
* `level-cap:` - This represents a hard cap on the level an entity can attain through this system regardless of the player's level or the 'variable:'.
* `tiers:` - This represents the logic behind how this system applies levels to entities. The values on the left, marked as `v1` and `v2` in the config above, represent the min and max range of whatever value is listed in the `variable:` config. Using the config example above, since the variable checks the players' level; if the players level was 10, then it would fit within the first variable range of `1-15`, which means it will then apply a random level between the values on the right, marked as `lvl-lvl`. 
* `variable:` - This represents any dynamic PAPI (PlaceholderAPI) tag, plus a few built in, which will be the variable used when constructing the levels of entities. There should be no limits to this system so long as the 'variable:' is numeric.

> ## Apply Random Level Variance

```yml
strategies:
  max-random-variance: 2
```

This is not technically a levelling strategy. Once any other levelling system has crafted a final level to apply, you can further modify that value by applying a random variance after all is said and done. This would combine with other levelling systems.


***

# Apply-Settings:

These represent the many various settings and qualities which are applied utilizing the levelling **strategy** combined with a strong **conditions** check.

```yml
apply-settings:
  minLevel: 1
  maxLevel: 25
  nametag: '&8&l༺ %tiered%Lvl %mob-lvl%&8 | &f%displayname%&8 | &f%entity-health-rounded% %tiered%%heart_symbol% &r%health-indicator% &8&l༻'
  creature-death-nametag: '%tiered%Lvl %mob-lvl%&8 | &f%entity-name%'
  creature-nametag-always-visible: false
  health-indicator:
    indicator: '█'
    indicator-half: '▌'
    scale: 4
    max: 5
    colored-tiers:
      tier-1: '&#22E76B' #Green
      tier-2: '&#528CFF' #Blue
      tier-3: '&#FFCD56' #Yellow
      tier-4: '&#FE803C' #Orange
      tier-5: '&#F2003D' #Red
      tier-6: '&#B447FF' #Purple
      tier-#: 'color'
      default: '&#FFFFFF' #White
    merge: true
    multipliers:
      max-health: 5.0
      movement-speed: 0.15
      attack-damage: 2.25
      ranged-attack-damage: 2.0
      creeper-blast-damage: 1.0
      item-drop: 3
      xp-drop: 5
      custom-mob-level:
        EntityType:
          max-health: 5.0
          movement-speed: 0.15
          attack-damage: 2.25
          ranged-attack-damage: 2.0
          creeper-blast-damage: 1.0
          item-drop: 3
          xp-drop: 5
    creeper-max-damage-radius: 3
    tiered-coloring:
      1-5: '&#22E76B' #Green
      6-10: '&#528CFF' #Blue
      11-15: '&#FFCD56' #Yellow
      16-20: '&#F2003D' #Red
      21-25: '&#B447FF' #Purple
      LVL-LVL: 'color'
      default: '&#FFFFFF' #White
  sunlight-intensity: 5
  baby-mobs-inherit-adult-setting: true
  level-inheritance: true
  use-custom-item-drops-for-mobs: false
  entity-name-override:
    SKELETON: 'Jack Skellington'
  entity-name-override:
    LVL-LVL:
      SKELETON: ['Verta Brae', 'Billy Bones']
  nbt-data: ''
  use-droptable-id: ''
```

* `minLevel:` `maxLevel:` - These represent the minLevel and maxLevel to apply to the entity.
* `nametag:` - This represents LM's nametag which hovers over the entity. You must have **ProtocolLib** installed for this feature to function.
* `creature-death-nametag:` - This represents the name used whenever a player is killed by a levelled entity.
* `creature-nametag-always-visible:` - This setting allows you to switch between LM's nametag being always visible, or limit it to being really close to and looking at the entity before it displays. Sadly this is a limitation of Minecraft itself and it is out of our skill level to fix this in a resource conservative manner.
* `health-indicator:` - This represents the beginning of the Health Indicator system tree, where you define the settings necessary to utilize the `%health-indicator%` tag which can be used within the `nametag:` config option.
* `indicator:` `indicator-half:` - These two config options represent the character used as an indicator within the Health Indicator system. The `indicator:` is used for most tiers, while the `indicator-half:` is used once the creature has reached the final tier of their health and it begins to wind down to zero.
* `scale:` `max:` - These two config options adjust how the Health Indicator looks. The `max:` represents how many of the `indicator:` are present in the bar, while the `scale:` represents how many health points each `indicator:` represents. This is also used to determine what tier it is in.
* `colored-tiers:` `tier-#:` `default:` `merge: true` - This represents the different colors of the Health Indicator bar, used to express higher levels of health by using different colors which change from one to the next as the health decreases. Each tier represents a chunk of health calculated as: ` 1Tier = ( max: x scale: ) `, and so each subsequent tier represents an additional chunk of health. For example, using a `scale: 4` and `max: 5`, that means each tier is worth `20hp`. If I had an entity which, at max level, would be `110hp`, then that means I would need a minimum of `6` tiers to color every tier of health that could display. Any health that exceeds the available health within the tiers is given the `default:` color. Finally, if you separate your `health-indicator:` settings as we have done in the default configuration file, you can use `merge: true` to bring the two values together.
* `multipliers:` - This represents the beginning of the Multipliers system tree, where you can adjust the change in entity attributes based on their maximum level. This value represents the percent increase of the entity's attribute when at maximum level. Each of the multipliers are calculated using the following formula:
  > 0.5 = 50% increase ; 1.5 = 150% increase ; 5.0 = 500% increase  
  > newValue = defaultValue + (( defaultValue x configValue ) x (( entityLevel - 1 ) / ( maxLevel - 1 )))
  * `max-health:` - This represents the maximum added health applied to an entity as a percent.
  * `movement-speed:` - This represents the maximum added movement speed applied to an entity as a percent. This setting is highly sensitive to changes.
  * `attack-damage:` - This represents the maximum added melee attack damage applied to an entity as a percent.
  * `ranged-attack-damage:` - This represents the maximum added ranged attack damage applied to a projectile as a percent.
  * `creeper-blast-damage:` - This represents the percent increase in the radius of a Creeper explosion.
  * `item-drop:` - This represents the multiplier applied to any item drops as a percent.
  * `xp-drop:` - This represents the multiplier applied to any XP dropped, as a percent.
* `custom-mob-level:` `EntityType:` - This represents the ability to make adjustments to a specific entity's multipliers in a convenient way. This is meant to be a sub-section of `multipliers:` as demonstrated in the above code.
* `creeper-max-damage-radius:` - This represents the radius of a Creeper explosion. Minecraft's vanilla value is `3`, a stronger middle ground would be `5`; anything higher than `10` is basically a nuke and is not recommended unless you hate your players (jk)!
* `tiered-coloring:` `LVL-LVL:` `default:` - This represents the beginning of the Tiered Coloring system tree, where you define the settings necessary to utilize the `%tiered%` tag which can be used within the `nametag:` config option. You would establish a level range at `LVL-LVL:` and then either a Hex or Minecraft Color Code prefixed with an `&` in place of the `color`. You can establish a `default:` color which would apply to any entity which has spawned or was summoned in a level range which is not specified.
* `sunlight-intensity:` - This represents an additional damage amount given to entities which burn in the sunlight. This is a useful tool to help kill off higher level entities whose health can exceed the damage of the sun.
* `baby-mobs-inherit-adult-setting:` - When set to `true`, this setting will apply any condition set to an EntityType to both it's adult and baby versions if one is available. When set to `false`, this will separate the EntityType into it's primary and baby form, prefix with `BABY_`. For example: `ZOMBIE` and `BABY_ZOMBIE`. 
* `level-inheritance:` - When set to `true`, any entity which undergoes a transformation event will keep it's previous applied setting. When set to `false`, the newly transformed entity will attempt to relevel itself under it's new status. An example of a transformation event would be when a larger slime breaks into smaller slimes, or when a Villager transforms into a Zombie Villager and back again.
* `use-custom-item-drops-for-mobs:` - When set to `true`, this will enable the LM CustomDrops system. When set to `false`, LM will ignore the CustomDrops.
* `entity-name-override:` `LVL-LVL:` - This config option has multiple methods to implement it. You can use the single line, single name option; For example: `SKELETON: 'Jack'`. You can also list multiple names which are then chosen at random; For example: `SKELETON: ['Jack', 'Sally']`. You can also specify that certain levels or level ranges apply specific nametags or sets of nametags as demonstrated above. Finally, the `entity-name-override:` system allows you to use the `%displayname%` tag within an entity's name; For example: `SKELETON: 'Ancient %displayname%'` which would output as 'Ancient Skeleton'. A neat way to utilize this would be to combine biome conditions and custom entity names to make things like the 'Dark Forest Creeper', or the 'Birch Zombie'.
* `nbt-data:` - This config option requires the soft-dependency **NBT-API** to function. This allows you to apply NBT tags to entities which have spawned. Useful for crafting even more unique styles of entities.
* `use-droptable-id:` - This config option requires the LM CustomDrops system to be enabled. It allows you to select a singular drop table from the CD to apply to entities selected through LM's Rules system, allowing for highly dynamic drop conditions.


***