```
This page was last updated for LevelledMobs 3.9.3 b735
```

***

In this Wiki page, we aim to inform server owners of which server configurations are guaranteed to work and which ones aren't.

> There are very few plugins that are incompatible with LevelledMobs. If a plugin of concern is not listed below as compatible or incompatible, feel free to [contact us](https://www.discord.io/arcaneplugins) if you are unsure about its intercompatibility with LevelledMobs.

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
        <td>🟢</td>
        <td>🟢</td>
        <td>17</td>
        <td>Reference version; recommended</td>
    </tr>
    <tr>
        <td>1.18.2</td>
        <td>🟢</td>
        <td>🟢</td>
        <td>17</td>
        <td>
Compatibility and support for 1.18.2 may (unlikely) cease in LM v4.
        </td>
    </tr>
    <tr>
        <td>1.17.1</td>
        <td>🟢</td>
        <td>🟡</td>
        <td>17</td>
        <td>
Compatibility and support for 1.17.1 <u>will</u> cease in LM v4.
<br/>
Requires <a href="https://www.spigotmc.org/resources/protocollib.1997/">ProtocolLib</a>.</td>
    </tr>
    <tr>
        <td>1.16.5</td>
        <td>🟢</td>
        <td>🟡</td>
        <td>17</td>
        <td>
Compatibility and support for 1.16.5 <u>will</ul> cease in LM v4.
<br/>
Requires <a href="https://www.spigotmc.org/resources/protocollib.1997/">ProtocolLib</a>.
<br/>
If your PaperMC server isn't starting, try adding the <code>-DPaper.IgnoreJavaVersion=true</code> flag.
<i>Our support staff cannot assist you with Java version issues.</i>
        </td>
    </tr>
    <tr>
        <td>1.15.2 and older</td>
        <td>🔴</td>
        <td>🔴</td>
        <td>N/A</td>
        <td>
Ancient versions! LevelledMobs utilises newer Minecraft features added by Mojang, so these are not compatible or supported.
        </td>
    </tr>
  </table>

# Server software

Users may only receive support if they are running server software which is listed below.
<u>No other server software is supported.</u>

<table width="100%">
    <tr>
        <th>Server Software</th>
        <th>Compatibility</th>
        <th>Support</th>
        <th>Comment</th>
    </tr>
    <tr>
        <td>PaperMC</td>
        <td>🟢</td>
        <td>🟢</td>
        <td>Reference software; recommended</td>
    </tr>
    <tr>
        <td>PurpurMC</td>
        <td>🟢</td>
        <td>🟢</td>
        <td></td>
    </tr>
    <tr>
        <td>SpigotMC</td>
        <td>🟡</td>
        <td>🟢</td>
        <td>Slightly limited compatibility. Consider <a href="https://papermc.io/">switching to PaperMC</a> for full compatibility (and a much faster server).</td>
    </tr>
</table>

## Don't use "Mods + Plugins" server software!

Mohist, Cauldron, Magma, etc - these are NOT supported whatsoever by LevelledMobs support staff.

**The Bukkit API was never written to accommodate mods**, with [all of the hacky methods](https://essentialsx.net/do-not-use-mohist.html) used to try get around this, lots of things get broken in ways which are very difficult for plugin developers to track down. We've come across multiple server owners with very quirky bugs, which were found to be caused by the mod+plugin server software.

LevelledMobs is not alone in not supporting the usage of server software which try to squeeze Bukkit and mods (forge, fabric, etc) into the same server.

# Java versions

* Java 17, or newer, is required. Only MC 1.16 and MC 1.17 servers will need to make sure they're satisfying this requirement, as MC 1.18+ requires Java 17+ to run at all.

* Having trouble updating Java?
  * If you're with a hosting provider, kindly ask them for assistance.
  * If you're self-hosting, shut down any processes using Java (i.e., your servers), uninstall the old Java version, then install the new Java, and finally restart your machine. Run `java -version` to check that you are running the new version.
    * If this doesn't work out, try to find answers on the internet.
    * <b><u>LevelledMobs support can't help you with Java installations; this is out-of-scope for us.</u></b>

# LevelledMobs versions

We will **only** support users running the **latest** release or dev build of LevelledMobs. By running an outdated version you are not only missing out on features, but also various enhancements such as bug fixes and performance upgrades. If there is anything that is stopping you from updating, please let us know so we can help you out. Usually, it's an invalid concern, so don't be afraid to ask us.

# **Incompatible** plugins
This does not mean that they are **fully** incompatible - please read the descriptions.

<table>
    <tr>
        <th width="15%">Plugin</th>
        <th width="15%">Severity</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>mcMMO</td>
        <td>🟢 Low</td>
        <td>mcMMO has a health bar function you'll need to disable, it causes visual issues with LM's name-tags.</td>
    </tr>
    <tr>
        <td>'Health bar in nametag' plugins</td>
        <td>🟡 Medium</td>
        <td>Plugins that mess with nametags such as health bar plugins conflict with LevelledMobs. Either disable their feature(s) or disable our nametags. Consider using boss-bar or action-bar health indication plugins instead.</td>
    </tr>
    <tr>
        <td>ModelEngine</td>
        <td>🟡 Medium</td>
        <td>Packets sent by LevelledMobs appear to be overridden by ModelEngine; which means that LevelledMobs is not able to display it's nametag on those entities. Entities are still levelled according to the rules associated with that entitytype/plugin combination.</td>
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