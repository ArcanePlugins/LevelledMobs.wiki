```
Last updated: 07/25/21
Version: 3.1.0 b472
```

---

# Debug-Misc

```yml
debug-misc: [ '' ]
```

These are all of the potential debug options to input into the `debug-misc:` config line located within `settings.yml`.<br />
You can use multiple debug options, separated by commas. 
<br /><br /><br />
* `APPLY_LEVEL_SUCCESS` - Reports when LM applied a level, successfully.<br />
* `APPLY_LEVEL_FAIL` - Reports when LM does not apply a level, successfully.<br />
* `ENTITY_SPAWN` - Reports when an entity has spawned and LM has taken over.<br />
* `RANGED_RAMAGE_MODIFICATION` - Reports the adjusted ranged damage output from projectiles.<br />
* `ENTITY_TAME` - Reports when a levelled entity has been tamed.<br />
* `SET_LEVELLED_ITEM_DROPS` - Reports when LM adjusts an entity's experience or item drops.<br />
* `UPDATE_NAMETAG` - Reports when LM updates a nametag.<br />
* `CUSTOM_DROPS` - Reports when a `CustomDrop` from LM has been processed.<br />
* `ENTITY_TRANSFORM_FAIL` - Reports when an entity that has 'transformed' has not received a level.<br />
* `ENTITY_MISC` - Reports when a baby entity ages into an adult, levelled entity.<br />
* `CUSTOM_COMMANDS` - Reports when a `CustomCommand` from the `CustomDrop` system has been processed.<br />
* `MOB_SPAWNER` - Reports entities which have been levelled from a Spawner Cube.<br />
* `DENIED_RULE_ENTITIES_LIST` - Reports a level being denied due to exclusion from entity list.<br />
* `DENIED_RULE_MINLEVEL` - Reports a level being denied due to the minimum not being reached.<br />
* `DENIED_RULE_MAXLEVEL` - Reports a level being denied due to the value being over maximum.<br />
* `DENIED_RULE_WORLD_LIST` - Reports a level being denied due to an entity spawning in an excluded world list.<br />
* `DENIED_RULE_BIOME_LIST` - Reports a level being denied due to an entity spawning in an excluded biome list.<br />
* `DENIED_RULE_PLUGIN_COMPAT` - Reports a level being denied due to a specific plugin being excluded.<br />
* `DENIED_RULE_SPAWN_REASON` - Reports a level being denied due to a specific excluded `allowed-spawn-reason:`.<br />
* `DENIED_RULE_CUSTOM_NAME` - Reports a level being denied due to the `CustomName` matching a configured value.<br />
* `DENIED_RULE_RULE_CHANCE` - Reports a level being denied due to random chance configuration.<br />
* `DENIED_RULE_WG_REGION` - Reports a level being denied due to the rules of a `WorldGuard` region.<br />
* `DENIED_RULE_RULE_Y_LEVEL` - Reports a level being denied due to the entity's position being above or below a specific Y-Coordinate configured.<br />
* `DENIED_RULE_RULE_STOP_PROCESSING` - Reports a level being denied due to the `stop-processing:` config option.<br />
* `PLAYER_LEVELLING` - Reports a level being denied due to any conflicts with the `Player Levelling` strategy, if utilized.
<br /><br /><br />