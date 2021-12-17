# What's changing with the Rules system in LM4?
In LevelledMobs 4, I have decided that we need to make changes to the Rules system in hopes to upgrade its capability, ease of use and performance significantly.

# Can I take a look?
Sure, you can access the latest version of our rules system prototype files here: https://github.com/lokka30/LevelledMobs/tree/4.0-dev/src/main/resources/external/rules
(This is in the 4.0-dev branch on our GitHub, not master. The changes it for you, just a heads up.)

# Any way I can pitch in on the changes?
Please do, [here](https://discord.gg/CdC2fv6WVg) links to the Discord text channel.

# Anything major I should consider?
Absolutely. A lot has changed.

## Split into three
- The rules file has been split into three files: `rule-presets.yml`, `rule-groups`, and most importantly, `rule-listeners.yml`.
- The presets file will shift all the presets out of `rules.yml` and put them in its own file. Makes it easier to edit the rest of the files and you can have it open in another window whilst you edit your actual rules.
- The groups file shifts all of the `mob-groups`, `biome-groups` and so on to its own file for the exact same reason. Just de-clutters the main file so it's easier for you to edit.
- The `listeners` file is where the gold is. I'll talk about the listeners below. This is pretty much the successor to the old `rules.yml` file, all the rules are stored in here.

## Listeners
The Rules system is now based on Listeners. Each Listener processes its own set of rules when an event happens on your server. An event is something like `entity-spawn`, when an entity spawns in, or `player-join`, when a player joins the server.

This means you can make separate rules process for different things. For example, you can make the mob's nametag change when they are damaged. And, you can make endermen change their level each time they teleport. There are a lot of new possibilities with this system.

Each listener can 'listen' to multiple events at once so you don't have to duplicate your rules for each event. For example, LevelledMobs will include a listener in the default rules file that will update the nametag of a mob when its health changes and when players teleport or join the server, for example.

## Not backwards compatible
LM3's rules files are incompatible with LM4's rules parser as so much has changed, down to the core of LevelledMobs. We can't feasibly add backwards compatibility.

## Various renaming of things
Too much to list here. For example: `apply-settings` ➡️ `actions`

## Fully customisable formulas
LM will use [Crunch](https://github.com/Redempt/Crunch) to process custom formulas for levelling and individual attribute multipliers. See the `rule-presets.yml` file for a demonstration of both being used. The custom formulas will replace an assortment of placeholders available to server owners. You can use a combination of levelling systems to generate values and use them in your equation. It's extremely powerful now.

## Increased control over LevelledMobs' core
Besides from customisable attribute calculation, we have also shifted the nametag updating functionality all to the rules system, except for packet management which will remain hard-coded for obvious reasons.

## Rule groups
* Rules can now be grouped into 'rule groups'
* Rule groups can be nested
* Each rule group has an `enabled` boolean which allows you to switch off an entire branch of your rules file without disabling each individual rule.

## Other smaller scale changes
* We are experimenting with changing the default max level to `100` for all difficulties.
* The `TARGETING` nametag visibility method is no longer included in the Rules file by default.
* The nametag `visibility-duration` has changed units - from milliseconds to seconds.

***

This page is work in progress.