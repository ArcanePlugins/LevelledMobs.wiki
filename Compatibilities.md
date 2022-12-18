```
This page was last updated for LevelledMobs v3.8.2
```

***

In this Wiki page, we aim to inform server owners of which server configurations are guaranteed to work and which ones aren't.

> There are very few plugins that are incompatible with LevelledMobs. If a plugin of concern is not listed below as compatible or incompatible, feel free to [contact us](https://www.discord.io/arcaneplugins) if you are unsure about its intercompatibility with LevelledMobs.

***

# Announcement: 1.19.3 users! Read this!

LevelledMobs v3.8.2 is not compatible with v1.19.3 at the moment. Please use the latest dev LevelledMobs build on our [Discord](https://discord.gg/HqZwdcJ) for early access to v3.9.0 which resolves this.

If LM v3.9 has been released to Spigot and we have forgotten to update this page, please inform (and ping) @lokka30 on the Discord or create an issue on the issue tracker.

***

# Minecraft versions

We will not support or guarantee stability for any server owners who choose to run LevelledMobs on unsupported Minecraft versions.

<table width="100%">
    <tr>
        <th>MC Version</th>
        <th>Compatibility</th>
        <th>Support</th>
        <th>Minimum Java Ver</th>
        <th>Comment</th>
    </tr>
    <tr>
        <td>1.19.3</td>
        <td>⚠️</td>
        <td>🟢</td>
        <td>17</td>
        <td><b>Dev Build Required!</b> LM v3.8 is not compatible with MC 1.19.3, instead, join our Discord and use the latest dev build for LM v3.9.</td>
    </tr>
    <tr>
        <td>1.19.2</td>
        <td>🟢</td>
        <td>🟢</td>
        <td>17</td>
        <td></td>
    </tr>
    <tr>
        <td>1.18.2</td>
        <td>🟢</td>
        <td>🟢</td>
        <td>17</td>
        <td>
If you're not running PaperMC (or a derivative), you'll need to install <a href="https://www.spigotmc.org/resources/protocollib.1997/">ProtocolLib</a> as well.</td>
    </tr>
    <tr>
        <td>1.17.1</td>
        <td>🟢</td>
        <td>🟡</td>
        <td>17</td>
        <td>
Reduced support: compatibility will be dropped in LM v4.0.
<br/>
Requires <a href="https://www.spigotmc.org/resources/protocollib.1997/">ProtocolLib</a>.</td>
    </tr>
    <tr>
        <td>1.16.5</td>
        <td>🟢</td>
        <td>🟡</td>
        <td>17</td>
        <td>
Reduced support: compatibility will be dropped in LM v4.0.
<br/>
Requires <a href="https://www.spigotmc.org/resources/protocollib.1997/">ProtocolLib</a>.
<br/>
If your PaperMC server isn't starting, try adding the <code>-DPaper.IgnoreJavaVersion=true</code> flag.</td>
    </tr>
    <tr>
        <td>1.15.2 and older</td>
        <td>🔴</td>
        <td>🔴</td>
        <td>N/A</td>
        <td>Server software in older Minecraft versions do not contain the code required by LevelledMobs to run.</td>
    </tr>
  </table>

# Server software
We support users running mainstream server software, as indicated below.
<table width="100%">
    <tr>
        <th>Server Software</th>
        <th>Compatibility</th>
        <th>Support</th>
        <th>Comment</th>
    </tr>
    <tr>
        <td colspan="4">Bukkit Server Software</td>
    </tr>
    <tr>
        <td>PaperMC</td>
        <td>🟢</td>
        <td>🟢</td>
        <td>Highly recommended.</td>
    </tr>
    <tr>
        <td>Purpur</td>
        <td>🟢</td>
        <td>🟢</td>
        <td>N/A</td>
    </tr>
    <tr>
        <td>SpigotMC</td>
        <td>🟢</td>
        <td>🟢</td>
        <td>Consider <a href="https://papermc.io/">switching to PaperMC</a>. It's a monumental upgrade.</td>
    </tr>
    <tr>
        <td>CraftBukkit</td>
        <td>🔴</td>
        <td>🔴</td>
        <td>There is no reason to run CraftBukkit. Switch to <a href="https://papermc.io/">PaperMC</a>.</td>
    </tr>
    <tr>
        <td>'Forge with Bukkit' merging software</td>
        <td>❓</td>
        <td>🔴</td>
        <td>Most of these seem to work with LevelledMobs, though we will offer zero support for these servers. Bukkit was never intended to be used with mods, implementations which try to combine modding platforms with Bukkit are renown for being unstable.</td>
    </tr>
    <tr>
        <td>Other Bukkit-based software</td>
        <td>❓</td>
        <td>🔴</td>
        <td>LM will certainly work unless the software has broken something in the Bukkit API (which happens all too frequently). However, we will not provide support for other Bukkit-based software as it will be a great burden on our support team to do so.</td>
    </tr>
    <tr>
        <td colspan="4">Non-Bukkit-based server software</td>
    </tr>
    <tr>
        <td>Sponge, Minestom, KryptonMC and other non-bukkit-based software</td>
        <td>🔴</td>
        <td>🔴</td>
        <td>LevelledMobs requires a Bukkit-based server to run, such as PaperMC (recommended). There are no plans of porting it yet; we first want to "complete" the Bukkit plugin.</td>
    </tr>
</table>

# Java versions

* Java 17 or newer is required. This only affects 1.17 and 1.16 servers.

* Having trouble updating Java?
  * If you're with a hosting provider, kindly ask them for assistance.
  * If you're self-hosting, shut down any processes using Java (i.e., your servers), uninstall the old Java version, then install the new Java, and finally restart your machine. Run `java -version` to check that you are running the new version.
    * If this doesn't work out, try to find answers on the internet. LevelledMobs support can't help you with Java installations.

# LevelledMobs versions

We will **only** support users running the **latest** version of LevelledMobs. By running an outdated version you are not only missing out on features but also various enhancements and bug fixes. If you need help getting updated or are facing any issues please contact our team, we are happy to help you get updated.

# **Incompatible** plugins
This does not mean that they are **fully** incompatible - please read the descriptions.

<table>
    <tr>
        <th width="15%">Plugin</th>
        <th width="15%">Severity</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>'Health bar in nametag' plugins</td>
        <td>🟡 Medium</td>
        <td>Plugins that mess with nametags such as health bar plugins conflict with LevelledMobs. Either disable their feature(s) or disable our nametags. Consider using boss-bar or action-bar health indication plugins instead.</td>
    </tr>
    <tr>
        <td>mcMMO</td>
        <td>🟢 Low</td>
        <td>mcMMO has a health bar function you'll need to disable, it causes visual issues with LM's name-tags.</td>
    </tr>
    <tr>
        <td>Plugins which adjust mob attributes (and don't have an internal/external compatibility layer)</td>
        <td>🟠 High</td>
        <td>Any plugins that will adjust levelled mobs' attributes may conflict - e.g., highly excessive movement speed and so on. It's rare anyone has a plugin installed that will do this, but if you do, please ensure it is compatible with LevelledMobs (ask their developer). We provide a compatibiity layer for MythicMobs, EliteMobs, and some of the other popular plugins (see below).</td>
    </tr>
    <tr>
        <td>'Mob Stacker' plugins</td>
        <td>🟠 High</td>
        <td>Stackers cause issues with LevelledMobs unless configured: you need to <b>disable mob stacking</b> in your stacker plugin as these can break LM's name-tags and custom drop system. RoseStacker is recommended if you need stacking because it is performant and very configurable.</td>
    </tr>
    <tr>
        <td>PerWorldPlugins</td>
        <td>🔴 Very High</td>
        <td>PerWorldPlugins breaks a lot of things, both in LevelledMobs and many, many other plugins. LevelledMobs has per-world functionality via the Rules System, it is entirely pointless to use PWP for LevelledMobs. You can run PWP and LM together on a server, just do not use PWP to manage LevelledMobs at all.</td>
    </tr>
</table>

***

# **Compatible** plugins
We have specifically tested the following plugins, with positive results, and may have included our own integrations to provide compatibility:

## Selection of plugins that also modify mobs
LM integrates with several plugins which then allow you to stop LevelledMobs from levelling mobs that belong to such other plugins. These are:
* MythicMobs
* InfernalMobs
* EliteMobs
* Shopkeepers
* Citizens
* DangerousCaves 2
* EcoBosses
* SimplePets

We usually forget to update this list, there may be a few missing plugins. Ask us if you're unsure!

## The following plugins support and integrate with LevelledMobs:
* [MobHunting](http://www.spigotmc.org/resources/mobhunting.3582/)
* [Money From Mobs](https://www.spigotmc.org/resources/money-from-mobs-1-12-1-17.79137/)