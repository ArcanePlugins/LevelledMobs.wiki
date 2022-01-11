```
This page was last updated for LevelledMobs v3.3.2 b596
```

***

In this Wiki page, we aim to inform server owners of which server configurations are guaranteed to work and which ones aren't.

> There are very few plugins that are incompatible with LevelledMobs. If a plugin of concern is not listed below as compatible or incompatible, feel free to [contact us](https://www.discord.io/arcaneplugins) if you are unsure about its intercompatibility with LevelledMobs.

***

# Minecraft versions

We will not support or guarantee stability for any server owners who choose to run LevelledMobs on unsupported Minecraft versions.

<table>
    <tr>
      <th width="15%">MC Version</th>
      <th width="15%">Compatibility</th>
      <th width="15%">Support</th>
      <th width="15%">Minimum Java Ver</th>
      <th>Comment</th>
    </tr>
    <tr>
      <td>1.18</td>
      <td>🟢 High</td>
      <td>🟢 High</td>
      <td>17</td>
      <td>Long term support available.</td>
    </tr>
    <tr>
      <td>1.17</td>
      <td>🟢 High</td>
      <td>🟢 High</td>
      <td>16</td>
      <td>Long term support available.</td>
    </tr>
    <tr>
        <td>1.16</td>
        <td>🟢 High</td>
        <td>🟢 High</td>
        <td>11</td>
        <td>Will be unsupported in LevelledMobs 4 (but still compatible). Please update your server to the latest version.</td>
    </tr>
    <tr>
        <td>1.14 - 1.15</td>
        <td>🟠 Limited</td>
        <td>🔴 None</td>
        <td>11</td>
        <td>LevelledMobs can run on these versions, so long you replace the hex color codes in the nametags. Do not expect support. Please update your server to the latest version.</td>
    </tr>
    <tr>
        <td>1.13 and older</td>
        <td>🔴 None</td>
        <td>🔴 None</td>
        <td>11</td>
        <td>These versions don't have specific features in Minecraft that LevelledMobs uses to function. Please update your server, these versions are very old.</td>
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
        <td col="4">Bukkit servers</td>
    </tr>
    <tr>
        <td>PaperMC</td>
        <td>🟢 High</td>
        <td>🟢 High</td>
        <td>Highly recommended software.</td>
    </tr>
    <tr>
        <td>Airplane</td>
        <td>🟢 High</td>
        <td>🟢 High</td>
        <td>Highly recommended software.</td>
    </tr>
    <tr>
        <td>Purpur</td>
        <td>🟢 High</td>
        <td>🟢 High</td>
        <td>No comment.</td>
    </tr>
    <tr>
        <td>Tuinity</td>
        <td>🟢 High</td>
        <td>🟢 High</td>
        <td>Tuinity is being <a href="https://papermc.io/forums/t/what-is-new-with-the-tuinity-merge/8839">merged into PaperMC</a>.</td>
    </tr>
    <tr>
        <td>SpigotMC</td>
        <td>🟢 High</td>
        <td>🟢 High</td>
        <td>Consider <a href="https://papermc.io/">switching to PaperMC</a>. It's far better.</td>
    </tr>
    <tr>
        <td>CraftBukkit</td>
        <td>🟡 Medium</td>
        <td>🟢 High</td>
        <td>Hex color codes are unable to work on CraftBukkit servers, you will need to edit rules.yml to replace them. Switch to <a href="https://papermc.io/">PaperMC</a>, it's <b><i>far</i></b> better software.</td>
    </tr>
    <tr>
        <td>Sponge, and other non-bukkit software</td>
        <td>🔴 None</td>
        <td>🔴 None</td>
        <td>LevelledMobs requires a Bukkit-based server to run - e.g. SpigotMC, CraftBukkit, Paper and so on.</td>
    </tr>
    <tr>
        <td>Other unlisted Bukkit/Spigot-based servers</td>
        <td>❓ High, is very likely.</td>
        <td>🟡 Medium</td>
        <td>We only test LM and resolve bugs for the 'full support' software above. We will answer questions although unusual bug reports may be discarded.</td>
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
        <td>'Health bar in nametag' plugins</td>
        <td>🟡 Medium</td>
        <td>Plugins that mess with nametags such as health bar plugins conflict with LevelledMobs. Either disable their feature(s) or disable our nametags. Consider using boss-bar or action-bar health indication plugins instead.</td>
    </tr>
    <tr>
        <td>mcMMO</td>
        <td>🟡 Medium</td>
        <td>mcMMO has a health bar function you'll need to disable, otherwise it will override LevelledMobs' nametag - since both plugins use packet-based nametags, mcMMO doesn't know that LevelledMobs has even put a nametag on the mob (vice-versa)</td>
    </tr>
    <tr>
        <td>'Mob attribute modification' plugins</td>
        <td>🟠 High</td>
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
        <td>PerWorldPlugins breaks a lot of things, both in LevelledMobs and many, many other plugins. LevelledMobs has per-world functionality via the Rules System, it is entirely pointless to use PWP for LevelledMobs.</td>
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