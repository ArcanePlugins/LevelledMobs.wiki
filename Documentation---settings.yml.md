```
Last updated: 07/24/21
Version: 3.1.0 b472
```

---

# Should LM stop sending packets if an entity has died?

```yaml
assert-entity-validity-with-nametag-packets: true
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
<br /><br /><br />
# Customize Summon Command Limit

```yaml
customize-summon-command-limit: 10
```

This setting will forcibly limit the number of entities which can be summoned with LM's `/lm summon` command per use. This is used to help prevent any accidents or overloading your server with countless entity summons.
<br /><br /><br />
# Player-Head Drop Multiplier

```yaml
mobs-multiply-head-drops: false
```

`true` - Vanilla Entity 'head' drops **will not** be multiplied if they otherwise would be.<br />
`false` - Vanilla Entity 'head' drops **will** be multiplied as if they were any other `MATERIAL` drop.

On some servers, `PLAYER_HEAD`'s are considered too valuable of a resource to be multiplied alongside the other drops of an entity. This setting allows you to decide whether you want to allow these drops to multiply alongside everything else that would have dropped.
<br /><br /><br />
# Player-Head Drop Multiplier

```yaml
mobs-multiply-head-drops: false
```

`true` - The vanilla `PLAYER_HEAD` drop will not multiply if it otherwise would have.<br />
`false` - The vanilla `PLAYER_HEAD` will multiply based on the rules for any material drop.

On some servers, `PLAYER_HEAD`'s are considered too valuable of a resource to be multiplied alongside the other drops of an entity. This setting allows you to decide whether you want to allow these drops to multiply alongside everything else that would have dropped.
<br /><br /><br />
# Customize Command Drop Limiters

```yaml
customcommand-amount-limit: 100
```

This helps to prevent any accidental crashes through an entity running more commands than your server can handle upon death. This will set a hard-limit on any `customCommands` dropped through `CustomDrops`, overriding any set `amount:` which is above this value.
<br /><br /><br />
# Mob Processing Delay

```yaml
mob-process-delay: 0
```

This will add an additional amount of delay, counted in ticks, before LM begins to process the entity. Adding delay is only useful in situations where other plugins need time to process before LM applies any values. It is not recommended that you change this setting.
<br /><br /><br />
# Summon Command Spawn-Distance-from-Player

```yaml
summon-command-spawn-distance-from-player: 5
```

This will determine how far away from a player an entity will spawn when you utilize `/lm summon <quantity> <entity> <level> here`.
<br /><br /><br />
# Kill-Skip Conditions

```yaml
kill-skip-conditions:
  nametagged: true
  tamed: true
  leashed: true
  convertingZombieVillager: true
```
<br />
For each kill-skip condition above:<br />
`true` - Entities under that condition **WILL** be skipped during LM's kill command.<br />
`false` - Entities under that condition **WILL NOT** be skipped during LM's kill command.

These will specify what entities are skipped when you utilize `/lm kill`.
This is useful to prevent any pets or other unintended entity deaths. It is recommended that you do not adjust these settings without knowing what you are doing.
<br /><br /><br />
# Verify Entities on Chunk Load

```yaml
ensure-mobs-are-levelled-on-chunk-load: true
```

`true` - Loaded chunks nearby players will be checked for any entities which are missing a level which should not be.<br />
`false` - Entities which were not levelled for whatever reason will not be double-checked.

This system acts like a janitor, checking loaded chunks nearby players for any entities which should be levelled and are not. It is recommended that you do not change this setting without understanding what you are doing.
<br /><br /><br />
# Attributes Use Preset Base-Values

```yaml
attributes-use-preset-base-values: false
```

`true` - Use the static entity attribute values.<br />
`false` - Collect the attributes from the spawned entity itself.

Prior to LM3.X, we used a static file to generate the entity attributes. This helped to eliminate compatibility issues that existed at the time. Since then, we have significantly changed how attributes are gathered and modified. With that in mind, we decided to offer the static file as a backup solution incase future issues arise. It is not recommended that you alter this setting.
<br /><br /><br />
# Use 'CustomName' for Entity Nametags

```yaml
use-customname-for-mob-nametags: false
```

`true` - Use the entity's `CustomName` field for the LM nametag.<br />
`false` - Fake LM's nametag using packets/`ProtocolLib`.

Prior to LM2.X, we used the actual physical nametag associated with entities when applying the LM nametag. This caused conflicts with other plugins, and so we now fake the effect using packets/`ProtocolLib`. As a backup solution we have this config which allows you to revert to a very similar process which LM1.X used to process nametags. It is not recommended that you alter this setting.
<br /><br /><br />
# Level Entities on Spawn

```yaml
level-mobs-upon-spawn: true
```

`true` - Once an entity has been spawned into the world, LM will immediately attempt to apply a level to the entity.<br />
`false` - Entities will not receive a level until they either take damage from a player or have targeted a player.

<br /><br /><br />
# Player Levelling Strategy Settings

```yaml
player-levelling-mob-distance-squared: 250
player-levelling-relevel-min-time: 5000
```

`player-levelling-mob-distance-squared:` represents the distance necessary between a player and an entity before the level updates. The entity will always use the closest player to update it's level. This distance is calculated as the `raytraced` distance, not necessarily the number of blocks.<br />
`player-levelling-relevel-min-time:` represents the time, in `ms`, before an entity is updated against the nearest player.

These settings revolve around the levelling strategy known as `Player Levelling`.
<br /><br /><br />
# Updates and Debug Settings

```yaml
use-update-checker: true
debug-entity-damage: false
debug-misc: [ '' ]
file-version: 30
```

`use-update-checker:` When set to `true`, this will notify you once at server startup whether you have an up-to-date version of LM.<br />
`debug-entity-damage:` When set to `true`, this will display detailed attribute information in-game when you hit an entity.<br />
`debug-misc:` Refer to [settings.yml/Debug-Misc](https://github.com/lokka30/LevelledMobs/wiki/Documentation---Debug-Misc) for further details.<br />
`file-version:` This value represents the config processing version. Do not alter this value, or you may break your plugin and configs.<br />