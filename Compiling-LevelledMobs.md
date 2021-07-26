```
This page was last updated for LevelledMobs 3.0.7 b465
```

***

Here's a guide on how to compile LevelledMobs.

***

# Resolve all dependencies

## Important:
⚠ ⚠ ⚠ ⚠
In the (as of writing this) upcoming version, LevelledMobs v3.1, this entire step is no longer necessary. Please let us know if we forget to remove this section.

## Back to the guide:

LevelledMobs utilises some resources which are not available via a public Maven repository, so individuals are required to install them via our local dependencies system. We are against redistributing other people's work, unless we are permitted to.

> **Note:** This section is currently only written for Windows users. The development team currently only uses Windows so we don't know how this will be done on other operating systems. If you use Mac or Linux and manage to set this up, please let us know and we can include the setup process here. Thanks :)

## 1: Create a libs folder
* Anywhere you are comfortable with on your system, create a `/libs/` directory. This will contain all of the resources that LevelledMobs uses, which are not available via a public Maven repository.
* For example: `D:/Coding/Spigot Plugins/libs/`

## 2: Add resources to libs folder
Download the following resources, and place them into the libs folder:
1. [MythicMobs v4.12.0](https://www.mythiccraft.io/downloads/mythicmobs/free/MythicMobs-4.12.0.jar)

## 3: Create a user environment variable pointing to the libs folder
1. Open up your Start Menu.
2. Type `environment variables`. Click on the result that says `Edit the system environment variables`.
3. Near the bottom of that small window, click on `Environment Variables...`.
4. Under `User variables for <USERNAME>`, press `New`.
5. In the `Variable name:` box, type `libs`.
6. In the `Variable value:` box, put the **full path** to your `/libs/` directory. Ensure you are using **forward-slashes** (`/`) instead of **back-slashes** (`\`).
7. Press `OK`, and close the three windows.

## 4: Done!
Re-start your IDE if it is already open, and check if Maven is able to access all of the dependencies. If not, please contact us via the [Support Discord](https://www.discord.io/arcaneplugins).

***

# Compiling the plugin

Simply run `mvn clean package`, and you're good to go!

The compiled `.jar` will be processed and become available inside the `/target/` folder, located inside the project you are working in. The `/target/` folder is in the same folder as `/src/`, `pom.xml`, and so on.