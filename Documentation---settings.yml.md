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