```
This page was last updated for LevelledMobs 3.1.0 b475
```

***

# Custom Drops Configuration

LevelledMobs' `customdrops.yml` file allows you to build custom drops utilizing many different config options to create unique materials and custom commands to add to or replace an entity's drops.

**Need a sample config file to help you get a bearing?**
UltimaOath is currently working on a `customdrops.yml` file which will contain thousands of lines of potential Custom Drops to use within your server. The file is actively being maintained and is always being changed and updated. Once it is finished, a final copy will be left here. In the meantime, [you can keep up with the progress here](https://github.com/UltimaOath/LevelledMobs/blob/master/src/main/resources/exampleconfigs/customdrops.yml)!

***

# Defaults:
These config options will apply to all drops constructed within CustomDrops _unless_ you have modified a drops' individual properties to override these default settings. Each of these must have a value in order for LM's CD to function properly, but once it is set here, you do not need to set it within your individual drops if the value would not change. These defaults apply to all systems within the CD file, including **Drop Tables**.

```yml
defaults:
  chance: 0.2
  amount: 1
  minLevel: -1
  maxLevel: -1
  custommodeldata: -1
  nomultiplier: false
  nospawner: false
  equipped: 1.0
  name: ''
  lore:
    - ''
    - ''
  enchantments:
    ENCHANTMENT: X
  override: false
  maxdropgroup: 1
  priority: 0
  player-caused: true
  item-flags: ''
  groupid: ''
  overall_chance: 0.0
  nbt-data: ''
```

> ### For any value listed as a _percent_: `1.0` = 100% ; `0.0` = 0%

* `chance:` - This represents the percent chance of an individual CD being dropped.
* `amount:` - This represents the number of individual CD being dropped. This may be ranged, such as `1-3`, where a value is randomly selected from between the two min/max values.
* `minLevel:` - This represents the minimum level required for an individual CD being dropped. Replace with `-1` to disable the level check.
* `maxLevel:` - This represents the maximum level required for an individual CD being dropped. Replace with `-1` to disable the level check.
* `custommodeldata:` - This is an advanced config option; This represents a custom model to apply to the material CD.
* `nomultiplier:` - This represents the check whether a CD will or will not multiply according to the `item-drop:` value of the killed entity.
* `nospawner:` - This represents the check whether a CD will or will not apply to an entity spawned by a Spawner Cube.
* `equipped:` - This represents the percent chance of an individual CD being equipped by the entity if it is able to. It will first attempt to place in the hands, then the skull, and otherwise will ignore if the entity could not normally equip an item (such as Silverfish).
* `name:` - This represents the name to apply to the material drop when it is used on a `MATERIAL` or `PLAYER_HEAD` drop. When used for a `customCommand`, it is merely a debug value. You can use Minecraft's color code or if your server software supports it, HEX colors!
* `lore:` - This structure of config options allows you to set multiple lines of lore to apply to a `MATERIAL` or `PLAYER_HEAD` drop. You can use Minecraft's color code or if your server software supports it, HEX colors!
* `enchantments:` `ENCHANTMENT:` `X` - This structure of config options allows you to apply enchantments to items. Replace `ENCHANTMENT:` with the name of the enchantment, and replace `X` with the strength of that enchantment. For example, `UNBREAKING: 2`.
* `override:` - This will determine whether LM will process CD alongside the vanilla drops, or replace them entirely.
* `maxdropgroup:` - This represents how many items within the same `groupid:` can be dropped, and once this value has been reached, any future drops which may have occurred from the same `groupid:` will not be processed. This is useful for creating a set of unique items with a shared chance, but you only want one or two to drop at any given death instead of possibly getting them all.
* `priority:` - By default, CD processes the drops in a similar fashion to how LM processes the rules tree. By setting a `priority:` on an individual CD, you are letting certain items process first before others.
* `player-caused:` - This represents the check on whether the entity's death was caused by a player, or whether it was environmental. It is recommended that you do not change this from `true`, as making this `false` will cause any levelled entity who dies to potentially drop your special customized drops.
* `item-flags:` - This allows you to specify the various `ITEM_FLAGS` that Minecraft provides to apply to materials.
  * `HIDE_ATTRIBUTES` - Will hide attributes, like damage.
  * `HIDE_DESTROYS` - Will hide what the Item can destroy.
  * `HIDE_DYES` - Will hide the dye color applied to Item.
  * `HIDE_ENCHANTS` - Will hide enchantsments on Item.
  * `HIDE_PLACED_ON` - Will hide where the Item can be placed.
  * `HIDE_POTION_EFFECTS` - Will hide potion effects placed on the Item.
  * `HIDE_UNBREAKABLE` - Will hide unbreakable status of Item.
* `groupid:` - This config option, when placed on multiple drops of the same EntityType, will combine the CD together into their own group, which is processed separately from the rest of the drops. This is only useful when combined with other config options.
* `overall_chance:` - This represents a percent chance of any of the EntityType's CD being processed at all. This only needs to be placed once for an EntityType, and if the chance fails, none of the CD will process.
* `nbt-data:` - This allows you to specify any NBT data to apply to a material drop.



# Further Drop and Command Attributes
While both material and command drops can utilize any of the Default config options listed above, there are two instances where special config options are available.

There are several placeholders available which you can use when combined with a `customCommand:` drop to fill in certain necessary dynamic inputs within a command.

* `%mob-lvl%` - This represents the killed entity's level.
* `%displayname%` - This represents the killed entity's CustomName field.
* `%entity-name%` - This represents the killed entity's EntityType.
* `%entity-max-health%` - This represents the killed entity's maximum health, exactly.
* `%entity-max-health-rounded%` - This represents the killed entity's maximum health, rounded to nearest whole number.
* `%wg_region%` - This represents the WorldGuard region where the entity died.
* `%world%` - This represents the world name where the entity died.
* `%X%` `%Y%` `%Z%` - This represents the three coordinate points for the location of the entity's death.



```yml
- PLAYER_HEAD:
    mobhead-id: ''
    mobhead-texture: ''
- MATERIAL:
- customCommand:
    command: ''
    ranged_A: ''
    ranged_B: ''
    name: ''
```

You can specify a PLAYER_HEAD block drop with it's own texture, using either the UUID under mobhead-id:, or the TEXTURE value under mobhead-texture:. You can search online for 'minecraft player head database' to find appropriate values. While specifying both is good practice for redundancy, you are only required to specify one or the other to utilize the feature.

MATERIAL drops gather their config options from the Defaults section listed above. Any config option listed there can be used within any MATERIAL, PLAYER_HEAD, or customCommand drop. 'customCommand:' tells CD that you wish to setup a command to process like a drop for an EntityType. In order for this feature to function, it requires at minimum the 'command:' config option with a valid console formatted command present.
An example of a valid command might be 'effect give %player% strength %ranged_a% %ranged_b%'.

The tags prefixed with `ranged_` are unique. These allow you to construct a random number generator to be used within commands as placeholders. The example config above demonstrates how you would utilize the ranged config option, appending an A/B/C/D, et cetera to the end of `ranged_` creates the tag, while the value represents a range of potential values which could be applied to the placeholder tag present in the individual command drop.
Using the previous example command, with the `ranged_A: 1-2` and `ranged_B: 3-5`, then the first tag would be any value between 1-2, while the second would be any value between 3-5 when utilized within the command being activated.



# Universal Groups:
LM includes several groups of entities which are bundled together in a convenient format. Each of these groups function as their own EntityType, applying to multiple entities at once.

* `all_mobs` - All entities whether they are levelled or not.
* `all_levellable_mobs` - All entities which have been levelled.
* `all_hostile_mobs` - All hostile entities, whether they are levelled or not.
* `all_passive_mobs` - All passive entities, whether they are levelled or not.
* `all_overworld_mobs` - All Overworld entities, whether they are levelled or not.
* `all_nether_mobs` - All Nether entities, whether they are levelled or not.
* `all_flying_mobs` - All flying entities, whether they are levelled or not.
* `all_ground_mobs` - All ground-limited entities, whether they are levelled or not.
* `all_aquatic_mobs` - All aquatic entities, whether they are levelled or not.



# EntityTypes:
LM has listed all vanilla entities as of Minecraft 1.17 within the CD file. You should locate the entity you wish to modify instead of adding additional entities at other spots within the config, as they will most likely not process as expected. You may delete any entities you do not use if you so choose, as you can always add them back again later.



# Drop Tables
CD includes the Drop Table system, which allows you to construct groups of materials or custom commands which can be attached to any EntityType as a single line item utilizing `usedroptable: tableName`, helping to reduce any instances of duplicate drops covering multiple entities. This can also be used to craft 'tiered' drops.

```yml
EntityType:
  - MATERIAL:
      usedroptable: tableName
```

When constructing drops with the Drop Table, you can replicate the same formatting used for any other drop, replacing the EntityType with the tableName.

> **Remember:** Any configuration option not specified in the Drop Tables will collect those values from your Defaults.