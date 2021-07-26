```
Last updated: 07/25/21
Version: 3.1.0 b472
```

---

# Messages

The `messages.yml` file handles the messages sent via the LM plugin.<br />
Below are a list of placeholders you can use within the file. Take note: if the event or command which is run would not normally include that placeholder information, then the value will most likely be represented as _null_.<br />
It is recommended that, if the default `messages.yml` config does not include a particular placeholder in that section of the config, then it probably does not reference it when processing.
<br /><br /><br />
* `%prefix%` - The prefix LevelledMobs uses before any messages sent via the plugin.<br />
* `%player%` - The name of the player who the event is directed towards.<br />
* `%label%` - The command used when accessing LM. Example: `/lm`<br />
* `%amount%` - The input value of the event .<br />
* `%entityType%` - The `EntityType` value of the event.<br />
* `%level%` - The level of the entity from the event being processed.<br />
* `%summonType%` - The input value of the summon `EntityType`<br />
* `%entity%` - The nametag, `CustomName`, or default name value of the entity being processed.<br />
* `%x%` `%y%` `%z%` - These three tags report back the **X**, **Y**, and **Z** coordinates of the event.<br />
* `%world%` - The value of the world name where the event took place.<br />
* `%targetUsername%` - The username of the target of the event.<br />
* `%targetDisplayname%` - The displayname of the target of the event.<br />
* `%maxAmount%` - Returns the value of the **_Summon Command Limiter_** from `settings.yml`.<br />
* `%minLevel%` - Returns the `minLevel` value present during the processed event.<br />
* `%maxLevel%` - Returns the `maxLevel` value present during the processed event.<br />
* `%killed%` - Returns the number of entities which were killed during the processed event.<br />
* `%skipped%` - Returns the number of entities which were skipped during a LM kill event.<br />
* `%radius%` - The input value of the radius used in LM's summon command.<br />
* `%minRadius%` - Returns the minimum radius value.<br />
* `%maxRadius%` - Returns the maximum radius value.<br />
* `%version%` - Returns the current version of LM, formatted `LM X.Y.Z b000`, where `X.Y.Z` represents the release version and `b000` represents the actual build number.<br />
* `%description%` - Returns the internal LM description text.<br />
* `%supportedVersions%` - Returns the internal LM supported version text.<br />
* `%contributors%` - Returns the internal LM contributors list text.<br />
* `%incompatibilities%` - Returns the internal LM incompatibilities text.
<br /><br /><br />