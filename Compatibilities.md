```
This page was last updated for LevelledMobs 3.0.7 b465
```

***

Compatibility state with other plugins and resources

In this Wiki page, we aim to inform server owners of which server configurations are guaranteed to work and which ones aren't.

***

**Almost all plugins will work with LevelledMobs. If you are unsure, please contact us.**

***

# Verified **incompatible**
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

## 'Stacker' plugins
> May cause issues with LevelledMobs' drop multiplication system, if your mob stacker plugin messes with drops, then either disable their system or disable LevelledMobs drop multiplication.

> May cause issues with LevelledMobs' nametag system, if the plugin modifies the nametag of levelled mobs. In this case, disable either the mob stacker plugins' nametags or LevelledMobs' nametags.

> Personal opinion: I (@lokka30) believe that mob stackers are pretty useless, if used incorrectly they can cause more harm than good. Consider optimising your server in the server configuration files (spigot.yml, bukkit.yml, and so on). Decreasing the amount of entities per-player will probably yield more benefits than using a stacker plugin.

## PerWorldPlugins
> PerWordPlugins and similar plugins may break LM's behaviour. Note that LevelledMobs allows you to enable it in specific worlds anyways, so it should not be required to use PerWorldPlugins for LevelledMobs.

***

# Verified **compatible**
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