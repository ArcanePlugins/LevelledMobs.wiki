```
This page was last updated for LevelledMobs 3.6.0 b639
```

***

We use **Maven**.

Starting with LevelledMobs 3.6.0, NMS is now used. This means you'll have to build the supported remapped versions of Minecraft.<br>
At the time of writing, this includes the following versions:
- 1.18.1
- 1.18.2
- 1.19.0
<br>

## Follow these steps to build any remapped version of spigot:
1. Download buildtools.jar from https://hub.spigotmc.org/jenkins/job/BuildTools/
2. Run the following command, substituting the version you want to build: `java -jar BuildTools.jar --rev 1.19.0 --remapped`
3. Repeat for each desired version. Note that this puts it in your Maven .m2 directory, so it will now be recognized in your development environment
<br>

## Building LevelledMobs
1. Simply run `mvn clean package`, and you're good to go!

The compiled `.jar` will be processed and become available inside the `/target/` folder, located inside the project you are working in. The `/target/` folder is in the same folder as `/src/`, `pom.xml`, and so on.