```
This page was last updated for LevelledMobs 3.6.0 b645
```

***

# Conditions:

These represent the many various checks available against an entity before any **Strategies** or **Apply-Settings** are applied.
**NOTICE**: Your default `rules.yml` file may not include every potential `condition`, `strategy`, or `apply-settings`, so check the wiki regularly for any new updates!

You can refer to the 'last updated' message above to know when this page was last altered. 

```yml
conditions:
  allowed-spawn-reasons:
  allowed-worldguard-regions:
  apply-above-y: 62
  apply-below-y: 62
  apply-plugins:
  biomes:
  custom-names:
  chance: 1.0
  entities:
  maxLevel: 50
  minLevel: 1
  max-distance-from-spawn: 100
  min-distance-from-spawn: 100
  mob-customname-status: EITHER
  mob-tamed-status: EITHER
  mythicmobs-internal-names:
  permission:
  spawner-names:
  scoreboard-tags:
  stop-processing: true
  worlds:
  world-time-tick:
  cooldown-duration:
  cooldown-limit:

  level-plugins:
    DANGEROUS_CAVES: false
    ECO_BOSSES: false
    MYTHIC_MOBS: false
    ELITE_MOBS: false
    ELITE_MOBS_NPCS: false
    ELITE_MOBS_SUPER_MOBS: false
    INFERNAL_MOBS: false
    CITIZENS: false
    SHOPKEEPERS: false
    SIMPLE_PETS: false
```

|Config Line Option|Description
|:-:|:---
|`minLevel:`<br />`maxLevel:`|These particular config options are specifically checking for a level AFTER LM has calculated the level of the entity.<br />**Example:** a transforming entity, such as a zombie villager to a regular zombie; or for applying `use-droptable-id:` to entities based on their level or other conditions within the Rules system rather than the CustomDrops system.
|`chance:`|This represents the percent chance of a Custom Rule occurring. It will otherwise be skipped.<br />**Example:** setting `chance: 0.5` would result in a 50% chance.
|`stop-processing:`|This represents a forced stop on the processing of the queued stack of Custom Rules. Once a rule has trigged which contains this config line option, it will prevent any future Custom Rules from being processed.
|`mob-customname-status:`<br />`mob-tamed-status:`|These config options represent a check against whether an entity has a set CustomName or has been tamed:<br />`NOT_SPECIFIED` - The Default status, essentially not checked or utilized<br />`EITHER` - The entity's CustomName or tamed status does not matter<br />`NAMETAGGED` / `TAMED` - The entity needs to have a CustomName or be tamed<br />`NOT_NAMETAGGED` / `NOT_TAMED` - The entity needs to NOT have a CustomName or NOT be tamed
|`worlds:`|A `MODALLIST` config option; this represents a check against the world where the entity spawned.
|`apply-above-y:`<br />`apply-below-y:`|This checks whether the entity is above or below a specific Y coordinate.
|`world-time-tick:`|A `MODALLIST` config option; this represents a check against the current time of day in the world, represented by ticks. A 24 hour day in Minecraft is represented by a world-tick value between `0-24000`. You can get a [better sense of the time of by by referencing this link](https://minecraft.fandom.com/wiki/Daylight_cycle#24-hour_Minecraft_day).
|`min-distance-from-spawn:`<br />`max-distance-from-spawn:`|This checks whether the entity is within a specific minimum or maximum distance from the spawn coordinates.
|`allowed-worldguard-regions:`|A `MODALLIST` config option; this represents a check against the WorldGuard region where the entity spawned.
|`allowed-spawn-reasons:`|A `MODALLIST` config option; this represents a check against possible spawn reason flags.<br />You can reference [the SpigotMC javadocs](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html) regarding `CreatureSpawnEvent.SpawnReason` for the different options.
|`custom-names:`|A `MODALLIST` config option; this represents a check against an entity's CustomName when a level is freshly applied, presuming it has one.
|`entities:`|A `MODALLIST` config option; this represents the entities which the Custom Rule would apply to.
|`biomes:`|A `MODALLIST` config option; this represents a check against the biome where the entity spawned.
|`mythicmobs-internal-names:`|A `MODALLIST` config option; this represents a check against the internal names for MythicMob's custom mobs.<br />**NOTE:** We have experienced several reported issues with establishing compatibility with **MM5** specifically. We are awaiting a solution from the **MM** team. In the meantime, we would recommend sticking with versions of **MM** prior to **5.0.0** until this is resolved.
|`apply-plugins:`|A `MODALLIST` config option; this represents a check against whether the spawned entity came from an internally supported plugin.
|`level-plugins:`|Functions in a similar fashion to `apply-plugins:` above, utilizing a different format used in Default Rules for convenience (though they are interchangeable).
|`scoreboard-tags:`| A `MODALLIST` config option; if a mob contains scoreboard tags, you can use this to include or exclude them.
|`spawner-names:`| A `MODALLIST` config option; this represents a check against the name of the `LM Spawner` which created the entity.
|`permission:`|A `MODALLIST` config option; this represents a check against the nearest player to the entity, OR the player who killed an entity, depending on it's implementation. All permissions as registered as `levelledmobs.permission.<node>`, where `<node>` represents the value of this config. For example, if your permission was `levelledmobs.permission.vip`, you would configure it as such: `permission: ['vip']`.
|`cooldown-duration:`| When configured and the rule is utilized, it rule will effectively be disabled until the cooldown time expires
|`cooldown-limit:`| When a `cooldown-duration` is configured, this is the number of times the rule must be executed before it becomes disabled

*** 

> Note: Some config options utilize a custom `MODALLIST` to configure it.  
> Below demonstrates how to use the MODALLIST feature:

```yml
  allowed-list: ['']
  allowed-groups: ['']
  excluded-list: ['']
  excluded-groups: ['']
  merge: true
```

The `MODALLIST` config option is fairly simple to read, as they're used exclusively within the Conditions section.
If a config option requires a `MODALLIST` to be used, such as `entities:` and `worlds:`, then what config option you use will depend on your needs.

**Example:** If you want the Condition to check whether an entity is a zombie, you would use the `allowed-list:`, meaning the list will only allow those which you have approved to meet the Condition.

**Example:** If you want the Condition to apply to all entities, except for the zombie, then you would use `excluded-list:`, meaning the list will use all entities except for those you excluded from meeting the Condition.

**Example:** If you want the Condition to apply to the `all_passive_mobs` group, but want to skip the chicken, you would use a combination of `allowed-groups:` and `excluded-list:`, where you would allow all passive entities in the group to meet the Condition, while your `excluded-list:` would be removed before final processing.

Some `MODALLIST` config options cannot utilize the '-groups' line, as those are limited to Entity and Biome custom or universal groups. If you wish to combine the lists of two different `MODALLIST` from the Default-Rule and a Custom Rule, then simply add a `merge: true` line to the end of the config list to combine the two together.

***

# Strategies:

> ## Distance from Spawn Levelling & Blended Levelling
> This strategy describes 'Distance from Spawn' and 'Blended' Levelling.
> 
> ```yml
> strategies:
>   distance-from-spawn:
>     increase-level-distance: 150
>     start-distance: 250
>     spawn-location:
>       x: default
>       z: default
>     blended-levelling:
>       enabled: false
>       transition-y-height: 62
>       lvl-multiplier: 0.05
>       multiplier-period: 10
>       scale-downward: true
> ```
> ### Here are the formulae used when calculating the Blended Levelling value.<br />The 'postResult' is the final result applied to the entity.<br />
> preResult = (((( transition-y-height: - entityYCoordinate ) / multiplier-period: ) x lvl-multipler: ) x distanceFromSpawnLevel )<br />
> postResult = ( round( preResult ) + distanceFromSpawnLevel )

|Config Line Option|Description
|:-:|:---
|`distance-from-spawn:`|This enables the levelling system.
|`increase-level-distance:`|This represents the number of blocks before the next level increase occurs.
|`start-distance:`|This represents the number of blocks from spawn before the `increase-level-distance:` begins counting.
|`spawn-location:`  `x:`  `z:`|This allows you to adjust the 'spawn' location which LM utilizes for this feature.<br />By leaving it as `default`, it will use your world's set spawn coordinates. You can change this by adjusting the X and Z coordinates.
|`blended-levelling:`  `enabled:`|This system represents the start of the **Blended Levelling** addon to **Distance from Spawn** levelling. This is not it's own levelling system, but rather an attachment to the Distance from Spawn system. When this is enabled, it will continue to use your Distance from Spawn levelling for any entities spawned at `transition-y-height:`.<br />Based on the default settings, any entities which spawn at a higher Y-Coordinate will have their level decrease, while those spawned further underground will increase in level, in relation to the current Spawn Distance level.
|`transition-y-height:`|This represents the Y-coordinate where Spawn Distance Levelling would apply exactly, and where the transition line between a level increase or decrease trend would occur.
|`lvl-multiplier:`|This represents the multiplier applied to the expected Spawn Distance level, applied exponentially every `multiplier-period:` in both directions from the `transition-y-height:`. If the `multiplier-period:` is low, or the `lvl-multiplier:` is high, then entities will increase or decrease in levels at faster rates as you go further from spawn and the multiplier continues to multiply.
|`multiplier-period:`|This represents the number of blocks from the `transition-y-height:` before a `lvl-multiplier:` is applied.
|`scale-downward:`|This setting will determine in what direction the levels would increase from the `transition-y-height:`. When set to `true`, any entity spawned below this transition line will have a positive level multiplier applied, while those above the transition will have a negative multiplier. If this is set to false, then the reverse is true.

***

> ## Y-Coordinate Levelling
> This strategy enables 'Y-Coordinate' Levelling.
> 
> ```yml
> strategies:
>   y-coordinate:
>     start: 100
>     end: 20
>     period: 0
> ```

|Config Line Option|Description
|:-:|:---
|`y-coordinate:`|This enables the levelling system.
|`start:`|This represents the starting Y-Coordinate; where entities are the lowest level.
|`end:`|This represents the ending Y-Coordinate; where entities are the highest level.
|`period:`|Any value in this position other than `0` will override the 'end:' config option. It will instead count the number of blocks in increments of this value beginning from the 'start:' Y-Coordinate, increasing the mobs' level every 'period:' of blocks in the direction of the void.

***

> ## Weighted-Random Levelling
> This strategy enables 'Weighted Random' Levelling.
> 
> ```yml
> strategies:
>   weighted-random:
>     1-2: 5
>     3-4: 4
>     5-6: 3
>     7-8: 2
>     9-10: 1
>     lvl-lvl: chance
> ```
> **Example:** The above weighted random will generate a list of numbers, using the 'weight' value listed on the right to increase or decrease the chance of the level being randomly selected.<br />1, 1, 1, 1, 1, 2, 2, 2, 2, 2, 3, 3, 3, 3, 4, 4, 4, 4, 5, 5, 5, 6, 6, 6, 7, 7, 8, 8, 9, 10

|Config Line Option|Description
|:-:|:---
|`weighted-random:`|This enables the levelling system.
|`lvl-lvl:`|These represent the level ranges which will have their own weights applied, affecting how 'random' the entities will level.

***

> ## True Random Levelling / Lower Level Bias Factor
> This strategy enables 'True Random' Levelling.
> 
> ```yml
> strategies:
>   random: true
>   lower-mob-level-bias-factor: 5
> ```

|Config Line Option|Description
|:-:|:---
|`random:`|This enables the levelling system.
|`lower-mob-level-bias-factor:`|These will apply a similar effect to the weighted random levelling strategy, but with far less control. The only applicable values here are `0-9`.

***

> ## Player Levelling
> This strategy has special settings located within the `settings.yml` file.
[Check here for details](https://github.com/lokka30/LevelledMobs/wiki/Documentation---settings.yml#player-levelling-strategy-settings)!<br />By default, entities will update every five seconds based on the nearest player within 250 RAYTRACED distance.
> 
> This strategy enables 'Player' Based Levelling.
> 
> ```yml
> strategies:
>   player-levelling:
>     match-level: false
>     use-player-max-level: false
>     player-level-scale: 1.0
>     level-cap: 30
>     decrease-level: true
>     tiers:
>       1-15: 1-10
>       16-30: 11-20
>       31-45: 21-25
>       v1-v2: lvl-lvl
>     variable: '%level%'
> ```

|Config Line Option|Description
|:-:|:---
|`player-levelling:`|This enables the player levelling system. When enabled, this will change the entity levels based on the nearest player, and the entity will share whatever Minecraft level the player has.<br />**Example:** If I am LVL 30, all entities that adjust their level based on my own will also be LVL 30.
|`match-level:`|This will cause the entity to use a randomly selected value between 1 and the current Minecraft level of that player.<br />**Example:** If I am LVL 30, all entities that adjust their level based on my own will be a randomly selected value between `1-30`. 
|`use-player-max-level:`|This will cause the entity to use match the level of the player.
|`player-level-scale:`|This will adjust the value produced by the `variable:`, multiplying the variable by this value. This is useful for exceptionally large numbers which can be scaled down with a smaller value, or very small numbers which can be scaled upwards.
|`level-cap:`|This sets a hard limit on how high an entity can achieve using this levelling strategy. This is useful to prevent entities outside of an approved range.
|`decrease-level:`|This setting, when set to `false`, will prevent entities from receiving a level lower than any previously applied by Player Levelling. The entity will continue to potentially be relevelled, however if the newly generated level is lower than the current level, then it is dropped.
|`tiers:`|This represents the logic behind how this system applies levels to entities. The values on the left, marked as `v1` and `v2` in the config above, represent the min and max range of whatever value is listed in the `variable:` config.<br />**Example:** Using the config example above, since the variable checks the players' level; if the players level was 10, then it would fit within the first variable range of `1-15`, which means it will then apply a random level between the values on the right, marked as `lvl-lvl`.
|`variable:`|This can be one of LevelledMob's built-in variables or represents any dynamic [**PAPI (PlaceholderAPI)**](https://www.spigotmc.org/resources/placeholderapi.6245/) tag, plus a few built in, which will be the variable used when constructing the levels of entities. There should be no limits to this system, so long as the final result of the `variable:` is numeric.<br />Through **PAPI**, you can use a specialized **MATH** feature to even further expand on this system. Simply perform `/papi ecloud download Math` from the console or in-game and it will download the necessary add-on for **PAPI**. To learn how to use this unique system, [click here for the developer's github regarding the add-on and how to use it](https://github.com/Andre601/Math-Expansion).<br>Built-in variables provided by LevelledMobs: %level%, %exp%, %exp-to-level%, %total-exp%, %world_time_ticks%, %bed_distance%, %home_distance%, %home_distance_with_bed%

***

> ## Apply Random Level Variance
> 
> ```yml
> strategies:
>   max-random-variance: 2
> ```

This is not technically a levelling strategy.

Once any other levelling system has crafted a final level to apply, you can further modify that value by applying a random variance, which will add or remove levels to an entity at random upon the final application of the level. This would combine with other levelling strategies.

***

# Apply-Settings:

These represent the many various settings and qualities which are applied utilizing the levelling **strategy** combined with a strong **conditions** check.

```yml
apply-settings:
  baby-mobs-inherit-adult-setting: true
  creature-death-nametag: '%tiered%Lvl %mob-lvl%&8 | &f%entity-name%'
  creeper-max-damage-radius: 3
  level-inheritance: true
  maxLevel: 25
  minLevel: 1
  nametag: '&8&l༺ %tiered%Lvl %mob-lvl%&8 | &f%displayname%&8 | &f%entity-health-rounded% %tiered%%heart_symbol% &r%health-indicator% &8&l༻'
  nametag-always-visible-time: 4000
  nametag-placeholder-unlevelled: ''
  nametag-placeholder-levelled: ''
  nametag-visibility-method: ['TARGETED', 'TRACKING', 'ATTACKED']
  nbt-data: ''
  sunlight-intensity: 5
  passenger-match-level: true
  use-custom-item-drops-for-mobs: false
  use-droptable-id: ''
  lock-entity: false

  entity-name-override:
    SKELETON: 'Jack Skellington'
    all_entities: 'Spawner %displayname%'

  entity-name-override:
    LVL-LVL:
      SKELETON: ['Verta Brae', 'Billy Bones']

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
#     All Entities/Default Attributes
      max-health: 5.0
      movement-speed: 0.15
      attack-damage: 2.25
      ranged-attack-damage: 2.0
      creeper-blast-damage: 1.0
      follow-range: 0
      item-drop: 3
      xp-drop: 5
#     Special Multipliers (0.0 Min - 1.0 Max)
      armor-bonus: 0.25
      armor-toughness: 0.15
      attack-knockback: 0.25
      knockback-resistance: 0.2
      zombie-spawn-reinforcements: 0.25

      custom-mob-level:
        EntityType:
          max-health: 5.0
          movement-speed: 0.15
          attack-damage: 2.25
          ranged-attack-damage: 2.0
          creeper-blast-damage: 1.0
          item-drop: 3
          xp-drop: 5
    tiered-coloring:
      1-5: '&#22E76B' #Green
      6-10: '&#528CFF' #Blue
      11-15: '&#FFCD56' #Yellow
      16-20: '&#F2003D' #Red
      21-25: '&#B447FF' #Purple
      LVL-LVL: 'color'
      default: '&#FFFFFF' #White

    maximum-death-in-chunk-threshold: 0
    max-adjacent-chunks: 3
    chunk-max-cooldown-seconds: 300
    disable-vanilla-drops-on-chunk-max: false

    spawner-particles: 'SOUL'
    spawner-particles-count: 10
```

> ### Here is the formula used when calculating the Default Multipliers.<br />
> newValue = defaultValue + (( defaultValue x configValue ) x ( entityLevel / maxLevel ))

> ### Here is the formula used when calculating the Special Multipliers.<br />
> newValue = (entityLevel / maxLevel) x (attributeMax x configValue)
> 
> The `attributeMax` is hardcoded to reflect the following, based on the Maximum value possible in-game.
> 
> `armor-bonus:` - 30.0 <br />
> `armor-toughness:` - 20.0 <br />
> `attack_knockback:` - 5.0 <br />
> `knockback_resistance:` - 1.0 <br />
> `zombie-spawn-reinforcements:` - 1.0 

# Hard-Coded Placeholders

Below consists of a list of premade, built-in placeholders which can be used when constructing a `nametag:`.

|Placeholder|Description
|:-:|:---
|`%displayname%`|This represents the killed entity's CustomName field.
|`%health-indicator%`|This represents the health-indicator bar system.
|`%mob-lvl%`|This represents the killed entity's level.
|`%entity-name%`|This represents the killed entity's EntityType.
|`%entity-health%`|This represents the killed entity's health, exactly.
|`%entity-health-rounded%`|This represents the killed entity's health, rounded to nearest whole exactly.
|`%entity-max-health%`|This represents the killed entity's maximum health, exactly.
|`%entity-max-health-rounded%`|This represents the killed entity's maximum health, rounded to nearest whole number.
|`%heart_symbol%`|This represents the symbol `♥`.
|`%tiered%`|This represents the effective color as selected by `tiered-coloring:`.
|`%wg_region%`|This represents the WorldGuard region where the entity died.
|`%world%`|This represents the world name where the entity died.
|`%location%`|This represents the three coordinate points for the location of the entity's death. The output is as `X Y Z`.

*** 

|Config Line Option|Description
|:-:|:---
|`minLevel:`  `maxLevel:`|These represent the `minLevel` and `maxLevel` to apply to the entity.
|`nametag:`|This represents LM's nametag which hovers over the entity. You must have [**ProtocolLib**](https://www.spigotmc.org/resources/protocollib.1997/) installed for this feature to function.<br />You can disable nametags by changing this value to `disabled`.
|`creature-death-nametag:`|This represents the name used whenever a player is killed by a levelled entity.
|`nametag-visible-time:` `nametag-visiblity-method:`|These settings control when and for how long LevelledMobs will display the Nametag for an entity. By default, the three options `TARGETED`, `TRACKING`, and `ATTACKED` are used.<br />`TARGETED` - When an entity has targeted a player with Line of Sight.<br />`ATTACKED` - When a Player attacks an entity.<br />`TRACKING` - When an entity is actively tracking a targeted player (Follow Range).<br />`ALWAYS_ON` - The Nametag remains visible, even through blocks.<br />`MELEE` - The Nametag is only visible in melee range.<br />`DISABLED` - The Nametag is disabled.<br />If the entity's Nametag has been enabled, the timer, measured in milliseconds, will count down until the next activation event, otherwise it will reset the Nametag back to the default configuration.<br />We are working to improve the Nametag system without sacrificing efficiency and resource management. This is the latest step, but we are always looking for the Holy Grail; if you've got a way to improve it, let us know!
|`nametag-placeholder-unlevelled:` `nametag-placeholder-levelled:`|This represents the different potential values for the `%levelledmobs_mob-target%` placeholder. If not populated, the default `nametag:` value will be used.
|`health-indicator:`|This represents the beginning of the Health Indicator system tree, where you define the settings necessary to utilize the `%health-indicator%` tag which can be used within the `nametag:` config option.
|`indicator:`  `indicator-half:`|These two config options represent the character used as an indicator within the Health Indicator system. The `indicator:` is used for most tiers, while the `indicator-half:` is used once the creature has reached the final tier of their health and it begins to wind down to zero.
|`scale:`  `max:`|These two config options adjust how the Health Indicator looks. The `max:` represents how many of the `indicator:` are present in the bar, while the `scale:` represents how many health points each `indicator:` represents. This is also used to determine what tier it is in.
|`colored-tiers:`  `tier-#:`  `default:`  `merge: true`|This represents the different colors of the Health Indicator bar, used to express higher levels of health by using different tiers of colors which change from one to the next as the health changes.<br />Each tier represents a chunk of health calculated as ` 1Tier = ( max: x scale: ) ` and so each subsequent tier represents an additional same chunk of health.<br />**Example:** using a `scale: 4` and `max: 5`, that means each tier is worth `20hp`. If I had an entity which, at max level, would be `110hp`, then that means I would need a minimum of `6` tiers to color every tier of health that could display. Any health that exceeds the available health within the tiers is given the `default:` color. Finally, if you separate your `health-indicator:` settings as we have done in the default configuration file, you can use `merge: true` to bring the two values together.
|`multipliers:`|This represents the beginning of the Multipliers system tree, where you can adjust the change in entity attributes based on their maximum level. This value represents the percent increase of the entity's attribute when at maximum level. By default, we use the multipliers `max-health`, `movement-speed`, `attack-damage`, `ranged-attack-damage`, `creeper-blast-damage`, `follow-range`, `item-drop`, and `xp-drop`. The remaining attributes are special due to the fact that most entities do not spawn with a value in this slot. As we are artificially adding them, we need to use a different formula to apply their attributes, from a `0.0` or 0% of that attribute to a `1.0` or 100% of that attribute. If you are unsure, [refer to this page to see whether your chosen attribute will work](https://minecraft.fandom.com/wiki/Attribute)!
|`multipliers:`  `custom-mob-level:`|This represents the ability to make adjustments to a specific entity's multipliers in a convenient way. This is meant to be a sub-section of `multipliers:` as demonstrated in the above code. Once you select a specific EntityType, ensure you match the necessary formatting, and then use the above listed `multipliers:` to make adjustments to the default applied values.
|`creeper-max-damage-radius:`|This represents the radius of a Creeper explosion.<br />Minecraft's vanilla value is `3`, a stronger middle ground would be `5`; anything higher than `10` is basically a nuke and is not recommended unless you're into that :3 .
|`tiered-coloring:`  `LVL-LVL:`  `default:`|This represents the beginning of the Tiered Coloring system tree, where you define the settings necessary to utilize the `%tiered%` tag which can be used within the `nametag:` config option. To apply a color based on the current level of an entity.<br />You would establish a level range at `LVL-LVL:` and then either a Hex or Minecraft Color Code prefixed with an `&` in place of the `color`.<br />You can establish a `default:` color which would apply to any entity which has spawned or was summoned in a level range which is not already specified.
|`sunlight-intensity:`|This represents an additional damage amount applied to entities which burn in the sunlight.<br />This is a useful tool to help kill off higher level entities whose health can exceed the damage of the sun.
|`baby-mobs-inherit-adult-setting:`|When set to `true`, this setting will apply any condition set to an EntityType to both it's adult and baby versions if one is available.<br />When set to `false`, this will separate the EntityType into it's adult (default) and baby form, prefixed with `BABY_`.<br />**Example:** `ZOMBIE` and `BABY_ZOMBIE`. 
|`level-inheritance:`|When set to `true`, any entity which undergoes a transformation event will keep it's previous applied setting.<br />When set to `false`, the newly transformed entity will attempt to relevel itself under it's new status.<br />An example of a transformation event would be when a larger slime breaks into smaller slimes, or when a Villager transforms into a Zombie Villager and back again.
|`passenger-match-level:`|When set to `true`, any entity which spawns as a `Passenger` combination will share the same level as generated by the lowest entity in the stack (the one moving the Passenger(s) around). Whatever level that lowest entity would have generated, the passengers will match that level. When set to `false`, each entity will generate it's own level based upon it's own levelling strategy!
|`use-custom-item-drops-for-mobs:`|When set to `true`, this will enable the LM CustomDrops system.<br />When set to `false`, LM will ignore the CustomDrops entirely.
|`entity-name-override:`  `LVL-LVL:`|This config option has multiple methods to implement it. You can use the single line item method, such as `SKELETON: 'Jack'`; multiple randomly selected options, such as `SKELETON: ['Jack', 'Sally', 'Sandy Claws']`; or checking levels of the entity prior to application, as demonstrated in the code above (if specified level, then use specific custom name).<br />You can also make use of the tag `%displayname%`, which will insert the entity's name into the newly applied name. This would be useful when applying one rule to multiple EntityTypes.
|`nbt-data:`|This config option requires the soft-dependency [**NBT-API**](https://www.spigotmc.org/resources/nbt-api.7939/) to function. This allows you to apply NBT tags to entities which have spawned. This *adds* the NBT tag to whatever list of NBT tags the mob already has (nothing is reset/overriden).<br />A useful toolset for crafting even more unique styles of entities.
|`use-droptable-id:`|This config option requires the LM CustomDrops system to be enabled.<br />It allows you to select a singular drop table from the CD to apply to entities selected through LM's Rules system, allowing for highly dynamic drop conditions. Can reference multiple drop table ids.
|`lock-entity:`|When set to true, nametags and custom drop rules will be locked to the entity so it won't change even if a different rule gets applied to the entity later.
|`maximum-death-in-chunk-threshold:`|This controls the chunk kill count system. When a number greater than 0 is used then the system is enabled and any custom drops that are configured with `use-chunk-kill-max` will not drop once this threshold is met.
|`max-adjacent-chunks:`|The number of chunks adjacent to the chunk that an entity died in will be considered for meeting the `maximum-death-in-chunk-threshold` criteria.
|`chunk-max-cooldown-seconds:`|When a chunk kill max is reached, a timer is activated based on this setting until drops are enabled again
|`disable-vanilla-drops-on-chunk-max:`|When the chunk kill threshold is reached, this setting will determine if vanilla drops are disabled or not.
|`spawner-particles`|This applies only to LM spawners, it is the particle effect used when a mob is spawned. Can be any value from: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html
|`spawner-particles-count`|How many particles will be spawned when a mob spawns from a LM spawner.

***