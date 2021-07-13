## What are the levelling systems available?
* Blended levelling (default).  Mob levels increase as you go farther away or deeper in the ground from the spawn area.
* Spawn distance levelling. Mob levels increase as you go farther from the world spawn area.
* Y level levelling.

## All mobs are only level 1s
By default the blended levelling system in used.  This means when you're near the world spawn you will get level 1 mobs.
As you go deep and farther from the spawn area, the mob levels slowly increase

## How do I change the levelling system used?
Find this area at the start of the `default-rules section`:

```
default-rule:
  use-preset:
    - spawn_Levelling
    - blended_Levelling
    - allowed_worlds
#    - random_Levelling
#    - ycoord_Levelling
#    - apply_LevellingVariance
```

Comment out the levelling system you don't want to use and uncomment the one you want to use