```
This page was last updated for LevelledMobs 3.3.3 b604
```

***

Here are some questions which we are frequently asked - and of course, our answer!

## Navigation
* [Why are LM's custom nametags not showing?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#why-are-lms-custom-nametags-not-showing)
* [I don't have a phone number, so I can't join the Discord.](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#i-dont-have-a-phone-number-so-i-cant-join-the-discord)
* [How do I switch to another levelling system?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#how-do-i-switch-to-another-levelling-system)
* [Does LM change how many mobs spawn on my server?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#does-lm-change-how-many-mobs-spawn-on-my-server)
* [What server software is supported?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#what-server-software-is-supported)
* [Is LevelledMobs compatible with (resource)?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#is-levelledmobs-compatible-with-resource)
* [How are attribute values calculated?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#how-are-attribute-values-calculated)
* [Will LM make my server lag?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#will-lm-make-my-server-lag)
* [How do I use Player Levelling?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#how-do-i-use-player-levelling)

***

## Why are LM's custom nametags not showing?

**1.18 servers! You might need to use a dev build of ProtocolLib instead of their latest release. Check their Spigot page.**

If you haven't already, install the latest suitable version of [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) for your server. This should fix it.

Still unable to see LevelledMobs nameatags?

* Make sure you have restarted the server after installing ProtocolLib and LevelledMobs. This allows both plugins to start up normally.
* Note that only new mobs (mobs that spawn *after* LevelledMobs is installed) will become levelled. This is because we don't want to cause issues with other plugins.
* If you still can't see the nametags then please contact us on our Discord. Ensure you check for any console errors as these are very useful for us.

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#navigation)

## I don't have a phone number, so I can't join the [Discord](https://www.discord.io/arcaneplugins).
Please [send a private message to lokka30 on SpigotMC.org](https://www.spigotmc.org/conversations/add?to=lokka30), saying that this is the case and make sure to note your Discord tag (e.g. `lokka30#6659`, it should be in the bottom left corner of the application). You will then be given a special hidden role that makes you bypass this requirement. :smiley:

## How do I switch to another levelling system?
Find this area at the start of the default-rules section: (your file may look slightly different)

```yaml
default-rule:
  use-preset:
    - allowed_worlds
    - nametag_using_numbers
#    - nametag_using_indicator
#    - hard_difficulty
    - normal_difficulty
#    - easy_difficulty
#    - apply_LevellingVariance
#    - weighted_random_hard
    - weighted_random_normal
#    - weighted_random_easy
#    - spawn_Levelling
#    - blended_Levelling
#    - ycoord_Levelling
#    - random_Levelling
#    - player_Levelling
```

Comment out the levelling system you don't want to use and uncomment the one you want to use. Then run `/lm reload` or restart your server so the changes apply.

Note that existing mobs will not have their levels changed. You can run `/lm rules force_all` to force a rules evaluation for all entities in all worlds, taking any changes that have been made into account. You may alternatively choose to run `/lm kill all * /nodrops` in order to kill all levelled entities in all worlds without causing them to make any drops as well, allowing new ones to spawn into the world naturally.

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#navigation)

## Does LM change how many mobs spawn on my server?
**No.** LevelledMobs only 'levels up' mobs that spawn. It doesn't spawn more mobs in, and it doesn't stop mobs from spawning. Zero spawning mechanics are altered. We are highly reluctant to change this behavior with LevelledMobs.

If you are having issues regarding mob spawning, please configure your server software and/or anti-lag plugin.

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#navigation)

## What server software is supported?
See the [Compatibilities Wiki page](https://github.com/lokka30/LevelledMobs/wiki/Compatibilities).

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#navigation)

## Is LevelledMobs compatible with (resource)?
See the [Compatibilities Wiki page](https://github.com/lokka30/LevelledMobs/wiki/Compatibilities).

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#navigation)

## How are attribute values calculated?
The formula for each attribute value is `newValue = defaultValue + ((defaultValue x configValue) x ((entityLevel - 1) / (maxLevel - 1)))`

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#navigation)

## Will LM make my server lag?
No. Only few performance issues have ever been confirmed in LevelledMobs and we address these promptly.

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#navigation)

## How do I use Player Levelling?
Player Levelling is an add-on system, which modifies the level of an entity based on a variable provided by the nearest player. It requires an actual levelling strategy to be enabled alongside this to function properly (for example, Weighted Random or Spawn-Distance Levelling plus Player Levelling). The default `variable:` used for Player Levelling is the Minecraft level of the player, though any placeholder through PlaceholderAPI (PAPI) can be used (for example, AureliumSkills, MCMMO, etc.).

Below is the default preset used for Player Levelling, located in `rules.yml`.

```yaml
  player_Levelling:
#   This Strategy Preset controls the player-stat based levelling system.
    name: 'LVLling Strategy - Player Based NORMAL DIFFIULTY'
    strategies:
      player-levelling:
        match-level: true
        use-player-max-level: false
        decrease-level: true
        player-level-scale: 1.0
        level-cap: 30
        tiers:
          1-15: 1-10
          16-30: 11-20
          31-45: 21-25
        variable: '%level%'
```

If you are going to use any other `variable:`, you will want to set `match-level:` and `use-player-max-level:` to `false`, as they will override the `variable:` settings. Refer to the [wiki for Player Levelling](https://github.com/lokka30/LevelledMobs/wiki/Documentation---Conditions,-Strategies,-and-Apply-Settings#player-levelling) regarding the various settings and their descriptions.

When you change the variable, you will need to understand what range of possible values that variable can produce. Your variable might only provide numbers as high as 50-100, or as high as 100,000 or more. If you're unsure of the value, you can use `/papi parse me <placeholder>`, replacing `<placeholder>` with the variable of your choosing. Once you understand the range of your `variable:`, then you can adjust the possible `tiers:`, which determine the potential levels that an entity will be adjusted to when near a player, based on the possible values of the `variable:`. The values on the left side of `tiers:` represent the potential values of the `variable:`, while the values on the right side of `tiers:` represent the potential level that LevelledMobs will adjust the entity to.

By default, LevelledMobs includes this preset within your `rules.yml` file in a disabled state. To enable this feature, you can locate the below section and enable the `- player_Levelling` preset by removing the `#` before the line (uncommenting it). 

```yaml
default-rule:
  use-preset:
    - allowed_worlds
    - nametag_using_numbers
#    - nametag_using_indicator
#    - hard_difficulty
    - normal_difficulty
#    - easy_difficulty
#    - apply_LevellingVariance
#    - weighted_random_hard
    - weighted_random_normal
#    - weighted_random_easy
#    - spawn_Levelling
#    - blended_Levelling
#    - ycoord_Levelling
#    - random_Levelling
    - player_Levelling
```

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#navigation)

## Your question not listed?
Please ask our staff on the [ArcanePlugins Discord Server](https://www.discord.io/arcaneplugins).

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#navigation)