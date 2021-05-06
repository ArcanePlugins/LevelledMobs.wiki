Rules:

Conditions:
  minLevel: 1 - integer

  maxLevel: 10 - integer

  chance: 1.0 - double (not implemented yet)

  mob-customname-status: EITHER - enum, must be one of these values: EITHER, NAMETAGGED, NOT_NAMETAGGED, NOT_SPECIFIED

  mob-tamed-status: EITHER - enum, must be one of these values: EITHER, TAMED, NOT_TAMED, NOT_SPECIFIED

  apply-above-y: 64 - integer

  apply-below-y: 64 - integer

  allowed-worldguard-regions: (modal-list).

  allowed-spawn-reasons: (modal-list).  See this list for options: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html

  custom-names: (modal-list).

  entities: (modal-list).

  biomes: (modal-list).

  apply-plugins: (modal-list).


Restriction:
  fine-tuning:
    max-health: 25
    movement-speed: 0.1
    attack-damage: 4
    ranged-attack-damage: 1.5
    item-drop: 3
    xp-drop: 2