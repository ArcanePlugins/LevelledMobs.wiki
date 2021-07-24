---

### Last updated: 07/24/21

### Version: 3.1.0 b472

---

# Should LM stop sending packets if an entity has died?

```yaml
assert-entity-validity-with-nametag-packets: true
```

`true` - Once an entity has reached zero health, packets for that entity will no longer be sent.  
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