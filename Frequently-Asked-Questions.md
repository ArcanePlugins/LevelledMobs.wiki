Here are some questions which we are frequently asked - and of course, our answer!

## Why are LM's custom nametags not showing?
> Please ensure you have followed the installation instructions page on the Wiki :)

> Install [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/). This should fix it.

> If you have indeed installed ProtocolLib - I'm sorry for assuming you haven't. Please ensure you have installed the correct version of ProtocolLib (ProtocolLib have different versions of the plugin for different versions of Minecraft, these are linked at the top of their page). If you are still unable to see the LevelledMobs nametags then please contact us. If there are any errors in your console then please attach these when you contact ArcanePlugins support.

## Why are mobs only Level 1?
> By default, LevelledMobs uses the **Blended** levelling system. As you go deeper and farther from the spawn point in the world, the levels will increase.

> If you wish to use an alternative levelling system such as **Random** levelling, please see the question below.

## How do I switch to another levelling system?
> Find this area at the start of the default-rules section:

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

> Comment out the levelling system you don't want to use and uncomment the one you want to use. Then run `/lm reload` or restart your server so the changes apply.

> Note that existing mobs will not have their levels changed. You can run `/lm kill all *` to regenerate all Levelled Mobs.

## Does LM change how many mobs spawn on my server?
> **No.** LevelledMobs only 'levels up' mobs that spawn. It doesn't spawn more mobs in, and it doesn't stop mobs from spawning.

> If you are having issues regarding mob spawning, please configure your server software and/or anti-lag plugin.

## What server software is supported?
> We support SpigotMC, PaperMC, Tuinity and Purpur servers. Other implementations will receive limited support from our team.

> LevelledMobs runs on CraftBukkit although without RGB color support for nametags and chat messages.

## Is LevelledMobs compatible with (resource)?
> If it isn't listed on our Compatibility wiki page as compatible/incompatible, then we are unsure. We encourage you to test the compatibility on a separate test server, not your production server.

## How are attribute values calculated?
> The formula for each attribute value is `newValue = defaultValue + ((defaultValue x configValue) x ((entityLevel - 1) / (maxLevel - 1)))`

## Will LM make my server lag?
> It should not. If you find that LM is the cause of significant lag on your server, then please send your timings to us and we will try our best to promptly solve the issue. Very few lag reports have ever been sent to us, we aim to address new reports as soon as possible.

> LevelledMobs runs some tasks asynchronously, so LevelledMobs should not have a significant impact on your TPS at all.

## Your question not listed?
> Please ask our staff on the ArcanePlugins Discord Server below. Thanks :)