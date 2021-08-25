```
This page was last updated for LevelledMobs 3.1.4 b502
```

***

In this Wiki page, we aim to inform server owners of which server configurations are guaranteed to work and which ones aren't.

Almost all plugins will work with LevelledMobs. If you are unsure, please contact us.

***

# Minecraft versions
The LevelledMobs team only guarantees functionality & provides support for servers running Minecraft **1.16.x or 1.17.x**.

The plugin could possibly work to a limited capacity on versions as old as 1.14. Versions older than 1.14 lack the required Minecraft code that makes LevelledMobs possible, so don't try your luck that far.

**To reiterate, we will not support or guarantee stability for any server owners who choose to run LevelledMobs on unsupported versions.**

<table>
    <tr>
      <th width="15%">MC Version</th>
      <th width="15%">Compatibility</th>
      <th width="15%">Support</th>
      <th>Description</th>
    </tr>
    <tr>
      <td>1.17</td>
      <td>🟢 Full</td>
      <td>🟢 Full</td>
      <td>Recommended version</td>
    </tr>
    <tr>
        <td>1.16</td>
        <td>🟢 Full</td>
        <td>🟢 Full</td>
        <td>Requires Java 11 or newer.</td>
    </tr>
    <tr>
        <td>1.14 and 1.15</td>
        <td>🟡 Partial</td>
        <td>🔴 None</td>
        <td>Requires Java 11 or newer. Default nametags aren't colored - to fix this, replace hex color codes with standard color codes (&b, &a, &c, &f, etc). Compatibility is observed, not guaranteed.</td>
    </tr>
    <tr>
        <td>1.13 and older</td>
        <td>🔴 None</td>
        <td>🔴 None</td>
        <td>These Minecraft versions lack the features that makes LevelledMobs possible. Don't even try :)</td>
    </tr>
  </table>

# Server software
We support users running mainstream server software, as indicated below.
<table>
    <tr>
        <th>Server Software</th>
        <th width="15%">Compatibility</th>
        <th width="15%">Support</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Purpur</td>
        <td>🟢 Full</td>
        <td>🟢 Full</td>
        <td></td>
    </tr>
    <tr>
        <td>Tuinity</td>
        <td>🟢 Full</td>
        <td>🟢 Full</td>
        <td>Tuinity is being merged into Paper, we will drop support for Tuinity in the future.</td>
    </tr>
    <tr>
        <td>PaperMC</td>
        <td>🟢 Full</td>
        <td>🟢 Full</td>
        <td>Recommended software by the LM team.</td>
    </tr>
    <tr>
        <td>SpigotMC</td>
        <td>🟢 Full</td>
        <td>🟢 Full</td>
        <td></td>
    </tr>
    <tr>
        <td>CraftBukkit</td>
        <td>🟡 Mostly</td>
        <td>🟢 Full</td>
        <td>Hex color codes are unable to work on CraftBukkit servers, you will need to edit rules.yml to replace them. Switch to Paper or Spigot.</td>
    </tr>
    <tr>
        <td>Sponge and other non-bukkit software</td>
        <td>🔴 None</td>
        <td>🔴 None</td>
        <td>LevelledMobs requires a Bukkit-based server to run - e.g. SpigotMC, CraftBukkit, Paper and so on.</td>
    </tr>
    <tr>
        <td>Unlisted servers</td>
        <td>🟢 Most likely full</td>
        <td>🟠 Somewhat</td>
        <td>We only test LM and resolve bugs for the 'full support' software above. We will answer questions although unusual bug reports may be disregarded.</td>
    </tr>
</table>

# Java versions
Any Minecraft server using a version older than 1.17 must use **Java 11** on their server.

* If you're with a hosting provider, ask them how to update.
* If you're self-hosting, shut down any processes using Java (i.e., your servers), install Java 11 and restart your machine.

# **Incompatible** plugins
This does not mean that they are **fully** incompatible - please read the descriptions.

## ViaBackwards
> If you get [this](https://cdn.discordapp.com/attachments/760051505067458590/827936457493577788/Screen_Shot_2021-04-03_at_1.03.37_PM.png) spam in your console then set `suppress-metadata-errors` to `true` in the **ViaVersion (not ViaBackwards)** config file.

> Haven't heard of anyone having this issue for a long time, so ViaBackwards may have patched it.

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
> * DangerousCaves 2
> * EcoBosses

## The following plugins contain their own intercompatibility code:
> * [MobHunting](http://www.spigotmc.org/resources/mobhunting.3582/)