```
This page was last updated for LevelledMobs 3.1.0 b475
```

***

In this Wiki page, we aim to inform server owners of which server configurations are guaranteed to work and which ones aren't.

Almost all plugins will work with LevelledMobs. If you are unsure, please contact us.

***

# Minecraft versions
The LevelledMobs team only guarantees functionality & provides support for servers running Minecraft 1.16.x or 1.17.x.

The plugin could possibly work to a limited capacity on versions as old as 1.14. Versions older than 1.14 lack the required Minecraft code that makes LevelledMobs possible, so don't try your luck that far :)

To reiterate, we will not support or guarantee stability for any server owners who choose to run LevelledMobs on unsupported versions.

# Java versions
The LevelledMobs team began using Java 11 in LevelledMobs v3.1, so this means all servers running LevelledMobs must also use **Java 11 or newer**.

# **Incompatible** plugins
We have specifically tested the following plugins, with negative results. We have listed known remedies to the conflicts tested.

## ViaBackwards
> Please set `suppress-metadata-errors` to `true` in the **ViaVersion** config file, otherwise you may get [these](https://cdn.discordapp.com/attachments/760051505067458590/827936457493577788/Screen_Shot_2021-04-03_at_1.03.37_PM.png) warnings in your console.

> LM even ensures mobs are valid before applying nametags, but for some reason ViaBw doesn't think so. It could be an issue on our end, we haven't confirmed yet.

> This may have been fixed in a recent ViaBackwards update although we have not tested this.

## mcMMO and 'health bar in name tag' plugins
> Plugins that try to temporarily modify nametags, such as health bar plugins that modify the nametag to display mob's health (**especially** if they are packet-based!), mess with LevelledMob's nametag system, and also vice versa.

> To address this, either install an alternative (health bar on action bar, boss bar, etc), or disable LevelledMobs' name tag feature in the `rules.yml` file.

## Plugins that modify mob attributes
> If other plugins modify the attributes of levelled mobs, there could be feature conflict between the two plugins and thus cause issues, such as excessive movement speed and whatnot.

> Usually other 'Mobs' plugins do this, it is very likely LevelledMobs has a rule condition which allows you to not level mobs that belong to other plugins, such as MythicMobs.

## 'Stacker' plugins
> May cause issues with LevelledMobs' drop multiplication system, if your mob stacker plugin messes with drops, then either disable their system or disable LevelledMobs drop multiplication.

> May cause issues with LevelledMobs' nametag system, if the plugin modifies the nametag of levelled mobs. In this case, disable either the mob stacker plugins' nametags or LevelledMobs' nametags.

> Personal opinion: I (@lokka30) believe that mob stackers are pretty useless, if used incorrectly they can cause more harm than good. Consider optimising your server in the server configuration files (spigot.yml, bukkit.yml, and so on). Decreasing the amount of entities per-player will probably yield more benefits than using a stacker plugin.

> Yes, this includes plugins like WildStacker, RoseStacker, MergedMob, and so on.

## PerWorldPlugins
> PerWordPlugins and similar plugins may break LM's behaviour. Note that LevelledMobs allows you to enable it in specific worlds anyways, so it should not be required to use PerWorldPlugins for LevelledMobs.

## OhTheDungeonsYou'llGo
> This plugin is not only discontinued, but also uses bad mechanics that modify spawners. We have spoken to the PaperMC developers who suggest that the methods they use are misusing the API, causing issues in many places.

> LevelledMobs will receive a patch (writing this as of 3.1.0) in the near future that will band-aid the issue although not solve it on that plugin's end.

***

# **Compatible** plugins
We have specifically tested the following plugins, with positive results, and may have included our own integrations to provide compatibility:

## Selection of plugins that also modify mobs
> LM integrates with several plugins which then allow you to stop LevelledMobs from levelling mobs that belong to such other plugins. These are:
> * MythicMobs
> * InfernalMobs
> * EliteMobs
> * Shopkeepers
> * Citizens
> * DangerousCaves

## The following plugins contain their own intercompatibility code:
> * [MobHunting](http://www.spigotmc.org/resources/mobhunting.3582/)