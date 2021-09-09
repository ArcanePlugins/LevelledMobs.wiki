```
This page was last updated for LevelledMobs 3.1.7 b508
```

***

Here are some questions which we are frequently asked - and of course, our answer!

## Navigation
* [Why are LM's custom nametags not showing?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions/_edit#why-are-lms-custom-nametags-not-showing)
* [I don't have a phone number, so I can't join the Discord.](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions/_edit#i-dont-have-a-phone-number-so-i-cant-join-the-discord)
* [How can I change / extend the view distance of LevelledMobs nametags?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#how-can-i-change--extend-the-view-distance-of-levelledmobs-nametags)
* [Why are mobs only Level 1 on my server?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#why-are-mobs-only-level-1)
* [How do I switch to another levelling system?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#how-do-i-switch-to-another-levelling-system)
* [Does LM change how many mobs spawn on my server?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#does-lm-change-how-many-mobs-spawn-on-my-server)
* [What server software is supported?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#what-server-software-is-supported)
* [Is LevelledMobs compatible with (resource)?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#is-levelledmobs-compatible-with-resource)
* [How are attribute values calculated?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#how-are-attribute-values-calculated)
* [Will LM make my server lag?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#will-lm-make-my-server-lag)
* [Why does the name tag indicator symbols look like a musical note?](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions#why-does-the-name-tag-indicator-symbols-look-like-a-musical-note)

***

## Why are LM's custom nametags not showing?
Remember, by default you need to be very close to a mob and look at them directly to see their nametag. This can be changed in rules.yml.

If you haven't already, install the latest suitable version of [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) for your server. This should fix it.

Still unable to see LevelledMobs nameatags?

* Make sure you have restarted the server after installing ProtocolLib and LevelledMobs. This allows both plugins to start up normally.
* Note that only new mobs (mobs that spawn *after* LevelledMobs is installed) will become levelled. This is because we don't want to cause issues with other plugins.
* If you still can't see the nametags then please contact us on our Discord. Ensure you check for any console errors as these are very useful for us.

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions/_edit#navigation)

## I don't have a phone number, so I can't join the [Discord](https://www.discord.io/arcaneplugins).
Please [send a private message to lokka30 on SpigotMC.org](https://www.spigotmc.org/conversations/add?to=lokka30), saying that this is the case and make sure to note your Discord tag (e.g. `lokka30#6659`, it should be in the bottom left corner of the application). You will then be given a special hidden role that makes you bypass this requirement. :smiley:

## How can I change / extend the view distance of LevelledMobs nametags?
Minecraft gives us only two options to display nametags:
* Only display it when the player is very close to the mob, can see the mob, and is looking directly at the mob (enabled by default)
* Display it all the time, can still be seen through blocks (e.g. see ones in caves even when above ground)

Many of us wish there was a third, essentially the second option except it's hidden through blocks.

In the future we will be working on a custom system that does just that - displays the nametag if the player can see the mob. To do this we will repeatedly have to check if the player can see the mob. If the player can't see the mob, use option 1 for the mob, effectively hiding the nametag. Otherwise, option 2 will be enabled so the player can see the mob nametag. Since we need to prioritize performance very highly with this feature, it will take longer to add in.


So, unfortunately for now you'll have to either:
* Stick with option 1, but the view distance won't be extended
* Switch to option 2, but nametags are visible even through blocks
* Use option 1 or 2 for the mean time and wait a few months (or longer? unsure) for the new nametag system to come out

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions/_edit#navigation)

## Why are mobs only Level 1?
You are most likely using an alternative levelling system, such as Blended/Spawn-Distance/Y-Levelling. Please experiment with moving away from the spawnpoint, perhaps underground, and see if levels change. You can switch to Weighted Random levelling if you wish to have just random numbers.

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions/_edit#navigation)

## How do I switch to another levelling system?
Find this area at the start of the default-rules section:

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

Comment out the levelling system you don't want to use and uncomment the one you want to use. Then run `/lm reload` or restart your server so the changes apply.

Note that existing mobs will not have their levels changed. You can run `/lm kill all *` to regenerate all levelled mobs. Unfortunately this command does not kill unloaded mobs, we are working on a different solution that re-levels mobs instead of having to kill them.

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions/_edit#navigation)

## Does LM change how many mobs spawn on my server?
**No.** LevelledMobs only 'levels up' mobs that spawn. It doesn't spawn more mobs in, and it doesn't stop mobs from spawning. Zero spawning mechanics are altered. We are highly reluctant to change this behavior with LevelledMobs.

If you are having issues regarding mob spawning, please configure your server software and/or anti-lag plugin.

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions/_edit#navigation)

## What server software is supported?
See the [Compatibilities Wiki page](https://github.com/lokka30/LevelledMobs/wiki/Compatibilities).

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions/_edit#navigation)

## Is LevelledMobs compatible with (resource)?
See the [Compatibilities Wiki page](https://github.com/lokka30/LevelledMobs/wiki/Compatibilities).

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions/_edit#navigation)

## How are attribute values calculated?
The formula for each attribute value is `newValue = defaultValue + ((defaultValue x configValue) x ((entityLevel - 1) / (maxLevel - 1)))`

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions/_edit#navigation)

## Will LM make my server lag?
It should not. If you find that LM is the cause of significant lag on your server, then please send your timings to us and we will try our best to promptly solve the issue. Few lag reports have ever been sent to us, we aim to address new reports as soon as possible.

LevelledMobs runs some tasks asynchronously, so LevelledMobs should not have a significant impact on your TPS at all.

Make sure you keep your server software up-to-date.

Sometimes, other plugins cause server freezes, and LevelledMobs appears in the log. This is because LevelledMobs runs background tasks. We have received a few reports from Paper-based servers with LevelledMobs appearing in their crash log even though we have not been the cause at all.

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions/_edit#navigation)

## Why does the name tag indicator symbols look like a musical note?
The user on our discord `___MrCrazy___` found that the **Faithful resource pack** is a cause. Delete the `fonts` folder inside the resource pack - you will lose the Faithful font but the rest of the pack will still be there, and the issue should be resolved!

If you're not using the Faithful pack then please contact our support.

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions/_edit#navigation)

## Your question not listed?
Please ask our staff on the [ArcanePlugins Discord Server](https://www.discord.io/arcaneplugins).

> [Back to Top](https://github.com/lokka30/LevelledMobs/wiki/Frequently-Asked-Questions/_edit#navigation)