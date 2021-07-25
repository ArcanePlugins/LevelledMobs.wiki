```
Last updated: 07/25/21
Version: 3.1.0 b472
```

---

# Debug-Misc

```yaml
APPLY_LEVEL_SUCCESS
APPLY_LEVEL_FAIL
ENTITY_SPAWN
RANGED_RAMAGE_MODIFICATION
ENTITY_TAME
SET_LEVELLED_ITEM_DROPS
UPDATE_NAMETAG
CUSTOM_DROPS
ENTITY_TRANSFORM_FAIL
ENTITY_MISC
CUSTOM_COMMANDS
MOB_SPAWNER

DENIED_RULE_ENTITIES_LIST
DENIED_RULE_MINLEVEL
DENIED_RULE_MAXLEVEL
DENIED_RULE_WORLD_LIST
DENIED_RULE_BIOME_LIST
DENIED_RULE_PLUGIN_COMPAT
DENIED_RULE_SPAWN_REASON
DENIED_RULE_CUSTOM_NAME
DENIED_RULE_RULE_CHANCE
DENIED_RULE_WG_REGION
DENIED_RULE_RULE_Y_LEVEL
DENIED_RULE_RULE_STOP_PROCESSING
PLAYER_LEVELLING
```

`true` - Once an entity has reached zero health, packets for that entity will no longer be sent.<br />
`false` - Once an entity has reached zero health, LM will continue to send packets until `RELOAD` / `RESTART`.

This setting attempts to fix any conflicts with plugins similar to ViaBackwards.  
It is not recommended that you change this setting unless you fully understand what you are doing.
<br /><br /><br />
# Automatic Asynchronous Nametag and Levelling Updater

```yaml
nametag-auto-update-task-period: 6
```

This setting will check the the area nearby a player for any entities which should have been levelled, or are missing attributes for whatever reason.  
The time is counted in seconds, and it is not recommended that you change this setting unless you fully understand what you are doing, as making this too short may cause lag.