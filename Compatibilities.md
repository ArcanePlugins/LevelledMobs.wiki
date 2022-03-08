```
This page was last updated for LevelledMobs v3.3.2 b596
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
      <td>1.18</td>
      <td>🟢</td>
      <td>🟢</td>
      <td>17</td>
      <td>Long term support guaranteed.</td>
    </tr>
    <tr>
      <td>1.17</td>
      <td>🟢</td>
      <td>🟢</td>
      <td>16</td>
      <td>Long term support guaranteed.</td>
    </tr>
    <tr>
        <td>1.16</td>
        <td>🟢</td>
        <td>🟢</td>
        <td>11</td>
        <td>You should update to 1.18. Fully compatible with LevelledMobs 3. Will be unsupported (but still compatible) in LevelledMobs 4.</td>
    </tr>
    <tr>
        <td>1.14 and 1.15</td>
        <td>🟠</td>
        <td>🔴</td>
        <td>11</td>
        <td>You should update to 1.18. LevelledMobs can run on these versions, so long you replace the hex color codes in the name-tags. Do not expect support.</td>
    </tr>
    <tr>
        <td>1.13 and older</td>
        <td>🔴</td>
        <td>🔴</td>
        <td>11</td>
        <td>You should update to 1.18. Impossible to run LM on these versions as they lack Minecraft technologies such as the PersistentDataContainer which LevelledMobs depends on.</td>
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
        <td colspan="4">Bukkit-based server software</td>
    </tr>
    <tr>
        <td>PaperMC</td>
        <td>🟢</td>
        <td>🟢</td>
        <td>Highly recommended software.</td>
    </tr>
    <tr>
        <td>Airplane</td>
        <td>🟢</td>
        <td>🟢</td>
        <td>Highly recommended software.</td>
    </tr>
    <tr>
        <td>Purpur</td>
        <td>🟢</td>
        <td>🟢</td>
        <td>N/A</td>
    </tr>
    <tr>
        <td>Tuinity</td>
        <td>🟢</td>
        <td>🔴</td>
        <td>Tuinity has been <a href="https://papermc.io/forums/t/what-is-new-with-the-tuinity-merge/8839">merged into PaperMC</a>. Thus, we no longer support Tuinity servers.</td>
    </tr>
    <tr>
        <td>SpigotMC</td>
        <td>🟢</td>
        <td>🟢</td>
        <td>Consider <a href="https://papermc.io/">switching to PaperMC</a>. It's <b><i>far</i></b> better software.</td>
    </tr>
    <tr>
        <td>CraftBukkit</td>
        <td>🟡</td>
        <td>🟢</td>
        <td>Hex color codes are unable to work on CraftBukkit servers, you will need to edit rules.yml to replace them. Switch to <a href="https://papermc.io/">PaperMC</a>, it's <b><i>far</i></b> better software. We may drop CraftBukkit compatibility in the future if it ever poses problems.</td>
    </tr>
    <tr>
        <td>'Forge with Bukkit' merging software</td>
        <td>❓</td>
        <td>🔴</td>
        <td>Most 'Forge with Bukkit' implementations (Cauldron, Mohist, etc) cause issues for many plugins. We will not support these configurations because they are so unstable.</td>
    </tr>
    <tr>
        <td>Other Bukkit-based software</td>
        <td>❓</td>
        <td>🟡</td>
        <td>We will answer questions although unusual bug reports may be discarded. LM works on almost all Bukkit servers. We will support software that is popular.</td>
    </tr>
    <tr>
        <td colspan="4">Non-Bukkit-based server software</td>
    </tr>
    <tr>
        <td>Sponge, Minestom, KryptonMC and other non-bukkit-based software</td>
        <td>🔴</td>
        <td>🔴</td>
        <td>LevelledMobs requires a Bukkit-based server to run, such as PaperMC or SpigotMC.</td>
    </tr>
</table>

# Java versions

* LevelledMobs 3 requires **at least** Java 11.
  * We highly recommend you use the latest compatible version of Java - hopefully Java 17 works well for you.
  * All 1.17+ servers have at least Java 16 installed, so 1.17+ servers don't need to worry about this at all.

* LevelledMobs 4 will require **at least** Java 17.
  * All 1.18+ servers have at least Java 17 installed, so 1.18+ servers don't need to worry about this at all.

* Having trouble updating?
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
        <td>'Mob attribute modification' plugins</td>
        <td>🟠 High</td>
        <td>Any plugins that will adjust levelled mobs' attributes may conflict - e.g., highly excessive movement speed and so on. It's rare anyone has a plugin installed that will do this, but if you do, please ensure it is compatible with LevelledMobs (ask their developer).</td>
    </tr>
    <tr>
        <td>'(Mob) Stacker' plugins</td>
        <td>🟠 High</td>
        <td>Stackers cause issues with LevelledMobs unless configured: you need to <b>disable mob stacking</b> in your stacker plugin as these can break LM's name-tags and custom drop system. RoseStacker is recommended if you need stacking because it is performant and very configurable.</td>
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