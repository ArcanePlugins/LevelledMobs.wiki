```
This page was last updated for LevelledMobs 2.0.0
```

***

Here are the list of permissions you can utilise with an installed permissions plugin (we recommend LuckPerms).

***

⚠

**This page is partly outdated as it was last modified in Jan 2021, when LevelledMobs 2 was first released.** We will update this information in the near future. Please chat to us on our Discord if you have any issues.

***

* `levelledmobs.*`
  * Access to all LevelledMobs permissions.
  * Given to operators by default.

* `levelledmobs.command.*`
  * Access to all LevelledMobs commands.
  * Given to operators by default.

* `levelledmobs.compatibility-notice`
  * If the compatibility checker found any incompatibilities, then users with this permission will be notified on join.
  * Given to operators by default.

* `levelledmobs.command`
  * Allows access to `/levelledmobs`, but not all subcommands.
  * Given to all users by default.

* `levelledmobs.command.summon`
  * Allows access to `/levelledmobs summon`.
  * Also requires permission `levelledmobs.command`.
  * Given to operators by default.

* `levelledmobs.command.kill.*`
  * Allows access to `/levelledmobs kill <all/near>`.
  * Also requires permission `levelledmobs.command`.
  * Given to operators by default.

* `levelledmobs.command.kill`
  * Allows access to `/levelledmobs kill` but does not give access to `all` or `near` without their individual permissions below.
  * Also requires permission `levelledmobs.command`.
  * Given to operators by default.

* `levelledmobs.command.kill.all`
  * Allows access to `/levelledmobs kill all` but not `near`.
  * Also requires permissions `levelledmobs.command` and `levelledmobs.command.kill`.
  * Given to operators by default.

* `levelledmobs.command.kill.near`
  * Allows access to `/levelledmobs kill near` but not `all`.
  * Also requires permissions `levelledmobs.command` and `levelledmobs.command.kill`.
  * Given to operators by default.

* `levelledmobs.command.reload`
  * Allows access to `/levelledmobs reload`.
  * Also requires permission `levelledmobs.command`.
  * Given to operators by default.

* `levelledmobs.command.info`
  * Allows access to `/levelledmobs info`.
  * Also requires permission `levelledmobs.command`.
  * Given to all players by default.

* `levelledmobs.command.compatibility`
  * Allows access to `/levelledmobs compatibility`.
  * Also requires permission `levelledmobs.command`.
  * Given to operators by default.