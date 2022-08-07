```
This page was last updated for LevelledMobs 3.6.2 b650
```

***

Here are some questions which we are frequently asked - and of course, the answers!

***

## How do I enable/disable LevelledMobs in certain worlds?

<details>
<summary>See answer</summary>

Around line 180 in `rules.yml`, you should see the `allowed_worlds` preset:
```yaml
 allowed_worlds:
    # This controls the allowed worlds to apply levels too.
    name: 'Excluded Worldlist'
    conditions:
      worlds:
        # allowed-list: ['*']
        excluded-list: [ 'world_the_end' ]
```

### Whitelist

If you want to use a *allowed-list*/*whitelist*, i.e., only worlds X, Y and Z are allowed to have levelled mobs, then use the following:

```yaml 
allowed-list: [ 'X', 'Y', 'Z' ]
# excluded-list: [ 'world_the_end' ]
```

Make sure `excluded-list` line has the comment symbol (`#`) so it is disabled.

### Blacklist

If you want to use a *excluded-list*/*blacklist*, i.e., all worlds except X, Y and Z are allowed to have levelled mobs, then use the following:

```yaml
# allowed-list: ['my_world']
excluded-list: [ 'X', 'Y', 'Z' ]
```

Make sure `allowed-list` line has the comment symbol (`#`) so it is disabled.
 
</details>

## Why are LM's custom mob labels/nametags not being displayed?

<details>
<summary>See answer</summary>

> **Note:** This information does not pertain to LevelledMobs v3.5 or older, which requires ProtocolLib for 1.16-1.18 (and does not run on 1.19+). Keep your plugins and server software up-to-date!

* MC 1.16 and 1.17 servers need [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) installed.
* MC 1.18+ servers should display the labels natively - if this is not the case, contact support.
* If you are using a brand new Minecraft version and we haven't stated that LM is compatible with it, then it is highly likely that we are yet to add the custom label feature for that version.

</details>

## What levelling systems are available?

<details>
<summary>See answer</summary>
 
- **Weighted Random Levelling** (**default**)
    - Levels are a random number, but you can make certain level ranges more common than others.
    - By default, lower levels are more common than higher levels.
    - Comes with easy, normal, and hard mode presets.
- **Random Levelling**
    - Levels are a random number, each level has an equal chance of occurring.
- **Spawn-Distance Levelling**
    - Levels are based upon mobs' distance from their world's spawnpoint.
- **Y-Coord Levelling**
    - When mobs spawn, their level is based upon their current Y coordinate.
- **Blended Levelling**
    - Combines Spawn-Distance Levelling and Y-Coord Levelling together.
- **Player Levelling**
    - A special levelling system which allows you to use any player statistic from thousands of plugins (any PlaceholderAPI placeholder!) and make mobs levelled based upon that.
    - For example, you can make mobs have higher levels for players that have more EXP or money. All up to you!
    - We have an answer a few questions below this one where we explain in detail how you can use Player Levelling on your server.
- .. and more to come!

</details>

## How do I switch to another levelling system?

<details>
<summary>See answer</summary>

> **Note:** We have documented enabling the Player Levelling system for a separate question below, in case you were looking to enable that instead.

Find this area at the start of the default-rules section (your file may look slightly different):

```yaml
default-rule:
  use-preset:
    - allowed_worlds
    - nametag_using_numbers
    #- nametag_using_indicator
    #- basic_challenge
    - average_challenge
    #- advanced_challenge
    #- extreme_challenge
    #- apply_LevellingVariance
    #- weighted_random_basic
    - weighted_random_average
    #- weighted_random_advanced
    #- weighted_random_extreme
    #- spawn_Levelling
    #- blended_Levelling
    #- ycoord_Levelling
    #- random_Levelling
    #- player_Levelling
```

*Comment* out the levelling system you *don't* want to use, and *uncomment* the one you *want* to use.

Afterwards, run `/lm reload` or restart your server, so that your changes apply.

Note that existing mobs will not have their levels changed. You can run `/lm rules force_all` to force a rules evaluation for all entities in all worlds, taking any changes that have been made into account. You may alternatively choose to run `/lm kill all * /nodrops` in order to kill all levelled entities in all worlds without causing them to make any drops as well, allowing new ones to spawn into the world naturally.

</details>

## Does LM change how many mobs spawn on my server?

<details>
<summary>See answer</summary>

**No, LevelledMobs does not change the spawn rate.** LevelledMobs only 'levels up' mobs that spawn. It doesn't spawn more mobs in, and it doesn't stop mobs from spawning. Zero spawning mechanics are altered. We are highly reluctant to change this behavior with LevelledMobs, as we don't like to introduce any obscure behaviours. :)

If you are having issues regarding mob spawning, configure your server software and/or anti-lag plugin.

</details>

## What server software is supported?

<details>
<summary>See answer</summary>

See the
[Compatibilities Wiki page](https://github.com/lokka30/LevelledMobs/wiki/Compatibilities).

</details>

## What plugins is LM compatible/incompatible with?

<details>
<summary>See answer</summary>

See the
[Compatibilities Wiki page](https://github.com/lokka30/LevelledMobs/wiki/Compatibilities).

</details>

## How are attribute values calculated?

<details>
<summary>See answer</summary>

The formula for each attribute value is:

```
newValue = defaultValue + ((defaultValue x configValue) x ((entityLevel - 1) / (maxLevel - 1)))
```

This formula will be simplified in the upcoming LevelledMobs 4.

</details>

## Will LM make my server lag?

<details>
<summary>See answer</summary>

Nope! We take performance seriously – for the few performance issues that have ever been reported and validated, all were promptly solved.

</details>

## How do I use Player Levelling?

<details>
<summary>See answer</summary>

### [If you wish to watch a video alternative to this section, click here!](https://www.youtube.com/watch?v=qTZ_GlQjGD8)

Player Levelling is an add-on system, which modifies the level of an entity based on a variable provided by the nearest player. It requires an actual levelling strategy to be enabled alongside this to function properly (for example, Weighted Random or Spawn-Distance Levelling plus Player Levelling). The default `variable:` used for Player Levelling is the Minecraft level of the player, though any placeholder through PlaceholderAPI (PAPI) can be used (for example, AureliumSkills, MCMMO, etc.).

Below is the default preset used for Player Levelling, located in `rules.yml`.

```yaml
  player_Levelling:
    name: 'LVLling Strategy - Player Based NORMAL DIFFIULTY'
    strategies:
      player-levelling:
        match-level: true
        use-player-max-level: false
        decrease-level: true
        player-level-scale: 1.0
        level-cap: 30
        tiers:
          1-15: 1-10
          16-30: 11-20
          31-45: 21-25
        variable: '%level%'
```

If you are going to use any other `variable:`, you will want to set `match-level:` and `use-player-max-level:` to `false`, as they will override the `variable:` settings. Refer to the
[wiki for Player Levelling](https://github.com/lokka30/LevelledMobs/wiki/Documentation---Conditions,-Strategies,-and-Apply-Settings#player-levelling)
regarding the various settings and their descriptions.

When you change the variable, you will need to understand what range of possible values that variable can produce. Your variable might only provide numbers as high as 50-100, or as high as 100,000 or more. If you're unsure of the value, you can use `/papi parse me <placeholder>`, replacing `<placeholder>` with the variable of your choosing. Once you understand the range of your `variable:`, then you can adjust the possible `tiers:`, which determine the potential levels that an entity will be adjusted to when near a player, based on the possible values of the `variable:`. The values on the left side of `tiers:` represent the potential values of the `variable:`, while the values on the right side of `tiers:` represent the potential level that LevelledMobs will adjust the entity to.

By default, LevelledMobs includes this preset within your `rules.yml` file in a disabled state. To enable this feature, you can locate the below section and enable the `- player_Levelling` preset by removing the `#` before the line (uncommenting it). 

```yaml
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
    - player_Levelling
```

</details>

## How do I translate the names of entities/mobs?

<details>
<summary>See answer</summary>

> **Note:** There are several pre-made translations available in the
[Official Translations](https://github.com/lokka30/LevelledMobs/wiki/Official-Translations)
and
[Unofficial Translations](https://github.com/lokka30/LevelledMobs/wiki/Unofficial-Translations)
Wiki pages, which are ready to go!
There might be a translation for the language you want to translate the mob names to,
and the translations for your language might have entity names bundled too which you
can simply copy and paste into the `entity-name-override` section (see below for info on that).

See the `entity-name-override` section in `rules.yml`. This is at line `396` of the default `rules.yml` file, as of writing this answer.

> **Note:** The translation process has been significantly simplified in the upcoming LevelledMobs 4. :)

</details>

## Does LevelledMobs make higher level mobs drop more/better items/XP?

<details>
<summary>See answer</summary>

By default, LevelledMobs will multiply the item and experience orb drops on levelled mobs, where higher level mobs will drop more of them. You can customise the drops using our Custom Drops system.

</details>

## How does LevelledMobs work?

<details>
<summary>See answer</summary>

Here is a short explanation for laymen:

When mobs spawn on your server, LevelledMobs checks if they should be levelled. If they pass this inspection, then LevelledMobs will generate and assign a number to the mob (their 'level'). This level determines various qualities about the mob, such as the increase in strength and speed for higher level mobs. You can customise LevelledMobs to great extents, such as by adding your own custom drops for levelled mobs, and so much more!

</details>

## How do I change the label/nametag format?

<details>
<summary>See answer</summary>

Firstly, let's check which nametag type preset you are using.

Open up `rules.yml` and scroll down to the `use-presets` section for your `default-rule`.
As of writing, this is approximately line `348`.

You should see a section that looks similar to this:
```yaml
default-rule:
  use-preset:
    - allowed_worlds
    - nametag_using_numbers
    #- nametag_using_indicator
    ...
    ...
    ...
```

Now, the nametag preset you are using is either `nametag_using_numbers` or `nametag_using_indicator`,
whichever one is ***not*** commented out. By default, this is `nametag_using_numbers`.

Now that you know which nametag preset you're using, scroll up to the area where such preset is configured.
As of writing, this is either line `310` (for `nametag_using_indicator`), or line `328` (for `nametag_using_numbers`).

You should see a section that looks similar to this:
```yaml
nametag_using_indicator:
    name: 'Nametag - Health Indicator'
    apply-settings:
        nametag: '&8&l༺ %tiered%Lvl %mob-lvl%&8 | &f%displayname%&8 | &f%entity-health-rounded% %tiered%%heart_symbol% &r%health-indicator% &8&l༻'
        health-indicator:
            ...
            ...
            ...
            merge: true

nametag_using_numbers:
    name: 'Nametag - Health Numerical'
    apply-settings:
        nametag: '&8&l༺ %tiered%Lvl %mob-lvl%&8 | &f%displayname%&8 | &f%entity-health-rounded%&8/&f%entity-max-health-rounded% %tiered%%heart_symbol% &8&l༻'
```

Simply edit the value of the relevant `nametag` option to customise the format. Then, run `/lm reload`
(or restart your server) to apply the changes. 

</details>

## How do I edit mob drops?

<details>
<summary>See answer</summary>

Check out `customdrops.yml`. That file is documented [here](https://github.com/lokka30/LevelledMobs/wiki/Documentation---customdrops.yml).

</details>

## Answers we would like to add here in the future:

- "How can I make levelled mobs easier/harder?"
- "How do I make certain worlds have levelled or non-levelled mobs?"
- "How do I make certain entities levelled or not levelled?"
- "How can I change the max level?"
- "How do I allow mobs to drop items from other plugins such as ExecutableItems and EcoItems?"
- "What formula is used to determine mob attributes and drop amounts?"


## Your question not listed?
Please ask our staff on the
[ArcanePlugins Discord Server](https://www.discord.io/arcaneplugins).