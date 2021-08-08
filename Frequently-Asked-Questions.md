```
This page was last updated for LevelledMobs 3.1.1 b481
```

***

Here are some questions which we are frequently asked - and of course, our answer!

## Why are LM's custom nametags not showing?
> If you haven't already, install the latest suitable version of [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) for your server. This should fix it.

> Still unable to see LevelledMobs nameatags?

> * Make sure you have restarted the server after installing ProtocolLib and LevelledMobs. This allows both plugins to start up normally.
> * Note that only new mobs (mobs that spawn *after* LevelledMobs is installed) will become levelled. This is because we don't want to cause issues with other plugins.
> * If you still can't see the nametags then please contact us on our Discord. Ensure you check for any console errors as these are very useful for us.

## Why are mobs only Level 1?
> You are most likely using an alternative levelling system, such as Blended/Spawn-Distance/Y-Levelling. Please experiment with moving away from the spawnpoint, perhaps underground, and see if levels change. You can switch to Weighted Random levelling if you wish to have just random numbers.

## How do I switch to another levelling system?
> Find this area at the start of the default-rules section:

```yaml
# +-------------------------------------------------------------------------------------------LM3
# +                                                                                          +LM3
# +   L O W E S T   P R I O R I T Y                                                          +LM3
# +   Section 03 - Default Rules                                                             +LM3
# +                                                                                          +LM3
# +-------------------------------------------------------------------------------------------LM3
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

> Comment out the levelling system you don't want to use and uncomment the one you want to use. Then run `/lm reload` or restart your server so the changes apply.

> Note that existing mobs will not have their levels changed. You can run `/lm kill all *` to regenerate all levelled mobs.

## Does LM change how many mobs spawn on my server?
> **No.** LevelledMobs only 'levels up' mobs that spawn. It doesn't spawn more mobs in, and it doesn't stop mobs from spawning. Zero spawning mechanics are altered. We are highly reluctant to change this behavior with LevelledMobs.

> If you are having issues regarding mob spawning, please configure your server software and/or anti-lag plugin.

## What server software is supported?
> We support SpigotMC, PaperMC, Tuinity and Purpur servers. Other implementations will receive limited support from our team, although LM could work perfectly on them.

> LevelledMobs runs on CraftBukkit although without RGB color support for nametags and chat messages. (Switch to Paper!! It is far better than CB.)

## Is LevelledMobs compatible with (resource)?
> Check the [Compatibility wiki page](https://github.com/lokka30/LevelledMobs/wiki/Compatibilities). If it isn't listed there as incompatible, then there is no known incompatibility between the two plugins. It is very rare we come across plugins that are incompatible with LM, and we attempt to fix such issues promptly.

> Plugins that are usually incompatible with LevelledMobs are ones which modify mob attributes or name tags on mobs. If it isn't listed as incompatible and the plugin does one or both of these, then we encourage you to test it, and optionally let us know how it went so we know it is compatible or not :)

## How are attribute values calculated?
> The formula for each attribute value is `newValue = defaultValue + ((defaultValue x configValue) x ((entityLevel - 1) / (maxLevel - 1)))`

## Will LM make my server lag?
> It should not. If you find that LM is the cause of significant lag on your server, then please send your timings to us and we will try our best to promptly solve the issue. Few lag reports have ever been sent to us, we aim to address new reports as soon as possible.

> LevelledMobs runs some tasks asynchronously, so LevelledMobs should not have a significant impact on your TPS at all.

> Make sure you keep your server software up-to-date.

> Sometimes, other plugins cause server freezes, and LevelledMobs appears in the log. This is because LevelledMobs runs background tasks. We have received a few reports from Paper-based servers with LevelledMobs appearing in their crash log even though we have not been the cause at all.

## Why does the name tag indicator symbols look like a musical note?
> The user on our discord `___MrCrazy___` found that the **Faithful resource pack** is a cause. Delete the `fonts` folder inside the resource pack - you will lose the Faithful font but the rest of the pack will still be there, and the issue should be resolved!

> If you're not using the Faithful pack then please contact our support.

## Your question not listed?
> Please ask our staff on the [ArcanePlugins Discord Server](https://www.discord.io/arcaneplugins).