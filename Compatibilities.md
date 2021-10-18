```
This page was last updated for LevelledMobs 3.1.7 b508
```

***

In this Wiki page, we aim to inform server owners of which server configurations are guaranteed to work and which ones aren't.

> (Note: There are very few plugins that are incompatible with LevelledMobs. If a plugin of concern is not listed below as compatible or incompatible, feel free to [contact us](https://www.discord.io/arcaneplugins) if you are unsure about its intercompatibility with LevelledMobs.)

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
      <th width="15%">Minimum Java Ver</th>
      <th>Comment</th>
    </tr>
    <tr>
      <td>1.17</td>
      <td>🟢 High</td>
      <td>🟢 High</td>
      <td>16</td>
      <td>Highly recommended.</td>
    </tr>
    <tr>
        <td>1.16</td>
        <td>🟢 High</td>
        <td>🟢 High</td>
        <td>11</td>
        <td>Likely to be supported for quite a long time.</td>
    </tr>
    <tr>
        <td>1.14 and 1.15</td>
        <td>🟡 Medium</td>
        <td>🔴 None</td>
        <td>11</td>
        <td>Replace all hex color codes in the rules.yml file with standard color codes (&a, &b, &c, ...).</td>
    </tr>
    <tr>
        <td>1.13 and older</td>
        <td>🔴 None</td>
        <td>🔴 None</td>
        <td>11</td>
        <td>These versions lack the PersistentDataContainer for mobs, making it impossible to run the plugin.</td>
    </tr>
  </table>

# Server software
We support users running mainstream server software, as indicated below.
<table>
    <tr>
        <th>Server Software</th>
        <th width="15%">Compatibility</th>
        <th width="15%">Support</th>
        <th>Comment</th>
    </tr>
    <tr>
        <td>PaperMC</td>
        <td>🟢 High</td>
        <td>🟢 High</td>
        <td>Highly recommended</td>
    </tr>
    <tr>
        <td>Airplane</td>
        <td>🟢 High</td>
        <td>🟢 High</td>
        <td>Highly recommended</td>
    </tr>
    <tr>
        <td>Purpur</td>
        <td>🟢 High</td>
        <td>🟢 High</td>
        <td>No comment</td>
    </tr>
    <tr>
        <td>Tuinity</td>
        <td>🟢 High</td>
        <td>🟢 High</td>
        <td>Tuinity is being <a href="https://papermc.io/forums/t/what-is-new-with-the-tuinity-merge/8839">merged into PaperMC</a></td>
    </tr>
    <tr>
        <td>SpigotMC</td>
        <td>🟢 High</td>
        <td>🟢 High</td>
        <td>Consider <a href="https://papermc.io/">switching to PaperMC</a></td>
    </tr>
    <tr>
        <td>CraftBukkit</td>
        <td>🟡 Medium</td>
        <td>🟢 High</td>
        <td>Hex color codes are unable to work on CraftBukkit servers, you will need to edit rules.yml to replace them. Switch to <a href="https://papermc.io/">PaperMC</a>, it's far better software. Additionally, it is probable that LevelledMobs will eventually cease compatibility with CraftBukkit servers entirely.</td>
    </tr>
    <tr>
        <td>Sponge and other non-bukkit software</td>
        <td>🔴 None</td>
        <td>🔴 None</td>
        <td>LevelledMobs requires a Bukkit-based server to run - e.g. SpigotMC, CraftBukkit, Paper and so on.</td>
    </tr>
    <tr>
        <td>Other unlisted Bukkit/Spigot-based servers</td>
        <td>❓ High, is very likely.</td>
        <td>🟡 Medium</td>
        <td>We only test LM and resolve bugs for the 'full support' software above. We will answer questions although unusual bug reports may be disregarded.</td>
    </tr>
</table>

# Java versions
Any Minecraft server using a version older than 1.17 must use **Java 11** on their server.

* If you're with a hosting provider, ask them how to update.
* If you're self-hosting, shut down any processes using Java (i.e., your servers), install Java 11 and restart your machine.

# LevelledMobs versions
We will **only** support users running the **latest** version of LevelledMobs. By running an outdated version you are not only missing out on features but general enhancements and bug fixes. If you need help getting updated or are facing any issues please contact our team.

# **Incompatible** plugins
This does not mean that they are **fully** incompatible - please read the descriptions.

<table>
    <tr>
        <th width="15%">Plugin</th>
        <th width="15%">Severity</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>ViaVersion</td>
        <td>🔵 Resolved</td>
        <td>If you are getting <a href="https://cdn.discordapp.com/attachments/760051505067458590/827936457493577788/Screen_Shot_2021-04-03_at_1.03.37_PM.png">spam in your console</a> from this plugin relating to LevelledMobs' nametags, set `suppress-metadata-errors` to `true` in the <b>ViaVersion</b> config. Haven't heard any reports of this in a long time so it may have been resolved.</td>
    </tr>
    <tr>
        <td>'Health bar in nametag' plugins</td>
        <td>🟡 Medium</td>
        <td>Plugins that mess with nametags such as health bar plugins conflict with LevelledMobs. Either disable their feature(s) or disable our nametags. Consider using boss-bar or action-bar health indication plugins instead.</td>
    </tr>
    <tr>
        <td>mcMMO</td>
        <td>🟢 Low</td>
        <td>mcMMO has a health bar function you'll need to disable, otherwise it will override LevelledMobs' nametag - since both plugins use packet-based nametags, mcMMO doesn't know that LevelledMobs has even put a nametag on the mob (vice-versa)</td>
    </tr>
    <tr>
        <td>'Mob attribute modification' plugins</td>
        <td>🟡 Medium</td>
        <td>Any plugins that will adjust levelled mobs' attributes may conflict - e.g., highly excessive movement speed and so on. It's rare anyone has a plugin installed that will do this, but if you do, please ensure it is compatible with LevelledMobs (ask their developer).</td>
    </tr>
    <tr>
        <td>'Mob Stacker' plugins</td>
        <td>🟠 High</td>
        <td>Lots of them cause issues with our drop multiplication and also with our nametag system. In our opinion, these plugins are quite useless anyways. Either disable their conflicting systems or our conflicting systems. Mob stacker plugins tend to cause lots of issues...</td>
    </tr>
    <tr>
        <td>PerWorldPlugins</td>
        <td>🔴 Very High</td>
        <td>Manages other plugins very poorly. LevelledMobs has per-world functionality anyways, don't manage it using PWP.</td>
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

## The following plugins support and integrate with LevelledMobs:
* [MobHunting](http://www.spigotmc.org/resources/mobhunting.3582/)
* [Money From Mobs](https://www.spigotmc.org/resources/money-from-mobs-1-12-1-17.79137/)