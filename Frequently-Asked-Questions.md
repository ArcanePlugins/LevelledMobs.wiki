```
This page was last updated for LevelledMobs 3.1.0 b475
```

***

Here are some questions which we are frequently asked - and of course, our answer!

## Why are LM's custom nametags not showing?
> If you haven't already, install the latest suitable version of [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) for your server. This should fix it.

> If you have indeed installed ProtocolLib, and you are still unable to see the LevelledMobs nametags then please contact us. If there are any errors in your console then please attach these when you contact ArcanePlugins support.

## Why are mobs only Level 1?
> By default, LevelledMobs uses the **Blended** levelling system. As you go deeper and farther from the spawn point in the world, the levels will increase.

> If you wish to use an alternative levelling system such as **Random** levelling (uses random numbers), please see [this question/answer](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#how-do-i-switch-to-another-levelling-system), you will most likely want to enable the `random_Levelling` preset. Make sure you disable the other `..._Levelling` presets :)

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

> Note that existing mobs will not have their levels changed. You can run `/lm kill all *` to regenerate all Levelled Mobs.

## Does LM change how many mobs spawn on my server?
> **No.** LevelledMobs only 'levels up' mobs that spawn. It doesn't spawn more mobs in, and it doesn't stop mobs from spawning.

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
> It should not. If you find that LM is the cause of significant lag on your server, then please send your timings to us and we will try our best to promptly solve the issue. Very few lag reports have ever been sent to us, we aim to address new reports as soon as possible.

> LevelledMobs runs some tasks asynchronously, so LevelledMobs should not have a significant impact on your TPS at all.

> Make sure you keep your server software up-to-date.

## Why does the name tag indicator symbols look like a musical note?
> The user on our discord `___MrCrazy___` found that the **Faithful resource pack** is a cause. Delete the `fonts` folder inside the resource pack - you will lose the Faithful font but the rest of the pack will still be there, and the issue should be resolved!

> If you're not using the Faithful pack then please contact our support.

## Your question not listed?
> Please ask our staff on the [ArcanePlugins Discord Server](https://www.discord.io/arcaneplugins).