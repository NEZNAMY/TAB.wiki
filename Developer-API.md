# Page content
* [Adding the dependency](#adding-the-dependency)
* [Getting started](#getting-started)
* [Scoreboard teams](#scoreboard-teams)
  * [Changing prefix and suffix](#changing-prefix-and-suffix)
  * [Unlimited nametags](#unlimited-nametags)
  * [Manipulating visibility](#manipulating-visibility)
  * [Collision](#collision)
  * [Altering team names](#altering-team-names)
  * [Disabling team handling](#disabling-team-handling)
* [Scoreboards](#scoreboards)
  * [Creating custom scoreboards](#creating-custom-scoreboards)
  * [Showing custom scoreboards](#showing-custom-scoreboards)
  * [Toggling scoreboard visibility](#toggling-scoreboard-visibility)
  * [Announcing a scoreboard](#announcing-a-scoreboard)
* [Events](#Events)
* [Other information](#other-information)

# External Content
* The tab list
  * [Player formatting](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Tablist-name-formatting#api)
  * [Header and footer](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Header-&-Footer#api)
* [BossBar](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Bossbar#api)
* [Placeholders](https://github.com/NEZNAMY/TAB/wiki/Placeholders#api)

# Adding the dependency

For Maven users, you can add the API dependency like this:

```xml
<repositories>
  <repository>
    <id>krypton</id>
    <url>https://repo.kryptonmc.org/releases</url>
  </repository>
</repositories>

<dependencies>
  <!-- TAB -->
  <dependency>
    <groupId>me.neznamy</groupId>
    <artifactId>tab-api</artifactId>
    <version>3.1.4</version>
    <scope>provided</scope>
  </dependency>
</dependencies>
 ```

Or, for Gradle users, here's a few examples:

Groovy:
```groovy
repositories {
    maven { url 'https://repo.kryptonmc.org/releases' }
}

dependencies {
    compileOnly 'me.neznamy:tab-api:3.1.4'
}
```

Kotlin:
```kotlin
repositories {
    maven("https://repo.kryptonmc.org/releases")
}

dependencies {
    compileOnly("me.neznamy", "tab-api", "3.1.4")
}
```

**WARNING: DO NOT SHADE THE API IN TO YOUR JAR! DO NOT RELOCATE THE API FROM ITS ORIGINAL PACKAGE!**  

If you relocate, the API that you are calling will also get relocated in your code, meaning that you will be trying to call the relocated API. If you shade the API in, your code could load that bundled API, causing class path conflicts.
Ensure that you are using **`<scope>provided</scope>` for Maven**, or **`compileOnly` for Gradle**.

# Getting started
First of all, you need to get an instance of the API. You can do this with `TabAPI.getInstance()`.  
The `TabAPI` class that you want to import is located in the `me.neznamy.tab.api` package. If you do not see this imported, or it is imported but the package is not `me.neznamy.tab.api`, then you have the **wrong class**.

Now you have the instance, you can get a `TabPlayer` with the methods `getPlayer(UUID)` and `getPlayer(String)`, to get players by UUID and name respectively.  
If no player was found with the UUID or the name that you gave, these methods will return `null`. It is important that you catch this, to avoid running in to a `NullPointerException`. You should **NOT** assume that just because a player has logged in that TAB will already have a player for them, as players are processed asynchronously. This will be especially true for join events like `PlayerJoinEvent`, as TAB's join handler may not fire before yours if it is at a lower priority to yours.

If you want to be 100% sure that the player you want is loaded when you want to process them, use `PlayerLoadEvent`. This will give you the `TabPlayer` that has been loaded, so that you can process that `TabPlayer`. See below for more details how to use the event.  

# Scoreboard teams

## Changing prefix and suffix
To change these, you first need access to a `TabPlayer` instance. See above for how to get one of those.  
You can then use the `TeamManager` to do this.

First, get an instance of the `TeamManager` with `TabAPI.getInstance().getTeamManager()`, then set the prefix of a player with `TeamManager#setPrefix(TabPlayer, String)`, or if you want to set the suffix, use `TeamManager#setSuffix(TabPlayer, String)`.

For properties that require the unlimited nametag feature, you can get the team manager with `TabAPI.getInstance().getTeamManager()`, and check if it is an instance of the `UnlimitedNametagManager` with `TabAPI.getInstance().getTeamManager() instanceof UnlimitedNametagManager`.

## Unlimited nametags
Unlimited nametags is a feature that uses armour stands instead of scoreboard teams to allow much greater freedom and customisation for nametags.  
This is an optional, opt-in feature, meaning not all servers will have it enabled. To check if the server has this enabled, check if the `TeamManager` is an `UnlimitedNametagManager`.

To set a custom nametag name for a player, use `UnlimitedNametagManager#setName(TabPlayer, String)`.  
To reset a player's nametag back to it's original value, use `UnlimitedNametagManager#resetName(TabPlayer)`.

To set the above/below name lines, use `UnlimitedNametagManager#setLine(TabPlayer, String, String)`. The `line` parameter must be defined in static or dynamic lines in configuration, by default `abovename` and `belowname`.  
To reset a specific line, either above or below the player's nametag, use `UnlimtedNametagManager#resetLine(TabPlayer, String)`.

You can retrieve the values through their respective `get` methods. For example, to get a player's custom (the one set in the API) nametag name, use `UnlimitedNametagManager#getCustomName(TabPlayer)`, or to get the original value, use `UnlimitedNametagManager#getOriginalName(TabPlayer)`.

## Manipulating visibility
To change whether a player's nametag is visible, you first need a `TabPlayer`. Then, you can do so using the `TeamManager`.

To hide a player's nametag from everyone, you can use `TeamManager#hideNametag(TabPlayer)`, or to hide it from a specific player, you can use `TeamManager#hideNametag(TabPlayer, TabPlayer)`, where the first `TabPlayer` is the player who's nametag you want to hide, and the second `TabPlayer` is the player who you want to hide the first player's nametag from.

To show a player's nametag to everyone, you can use `TeamManager#showNametag(TabPlayer)`, or to show it to a specific player, you can use `TeamManager#showNametag(TabPlayer, TabPlayer)`, where the first `TabPlayer` is the player who's nametag you want to show, and the second `TabPlayer` is the player who you want to show the first player's nametag to.

To see if a player's nametag is hidden from everyone, you can use `TeamManager#hasHiddenNametag(TabPlayer)`, or to see if a player's nametag is hidden from a specific player, you can use `TeamManager#hasHiddenNametag(TabPlayer, TabPlayer)`, where the first `TabPlayer` is the player who's nametag you want to check is hidden, and the second `TabPlayer` is the player who you want to check if they can see the first player's nametag.

## Collision
To access collision rules for players, you need to use the `TeamManager`. Get it using `TabAPI.getInstance().getTeamManager()`.

To get the collision rule for a player, use `TeamManager#getCollisionRule(TabPlayer)`.  
To set the collision rule for a player, use `TeamManager#setCollisionRule(TabPlayer, Boolean)`, where the `Boolean` is whether the collision rule is enabled or not.

## Altering team names
To alter team names for players, you need to use the `TeamManager`.  Get it using `TabAPI.getInstance().getTeamManager()`.

To get the forced team name, use `TeamManager#getForcedTeamName(TabPlayer)`.  
To force the player to have a specific team name, use `TeamManager#forceTeamName(TabPlayer, String)`, where the `String` is the forced name of the team.

## Disabling team handling
To disable team handling, you need to use the `TeamManager`. Get it using `TabAPI.getInstance().getTeamManager()`.

To pause team handling for a specific player, use `TeamManager#pauseTeamHandling(TabPlayer)`. This will unregister the player's team and disable anti-override for teams. If team handling was already paused for the player, this simply returns.  
To resume team handling for a specific player, use `TeamManager#resumeTeamHandling(TabPlayer)`. This will register the player's team and enable anti-override for teams. If team handling was not already paused for the player, this simply returns.  
To determine whether a player has their team handling paused, use `TeamManager#hasTeamHandlingPaused(TabPlayer)`.

# Scoreboards
For scoreboard management, you should use the `ScoreboardManager`. Get it using `TabAPI.getInstance().getScoreboardManager()`.

## Creating custom scoreboards

You can create and register new scoreboards using `ScoreboardManager#createScoreboard(String, String, List<String>)`, where the first `String` is the name, the second `String` is the title that will be displayed, and the `List<String>` is the list of lines that the scoreboard will display.

## Showing custom scoreboards

To show your new scoreboard to a player, you can use `ScoreboardManager#showScoreboard(TabPlayer, Scoreboard)`, where the `TabPlayer` is the player you want to show the scoreboard to, and the `Scoreboard` is the scoreboard you want to show. Doing this will also disable automatic scoreboard updating for the player, so that your scoreboard does not get overridden until you unregister it.  
To reset the scoreboard that a player is using to the default scoreboard that they should be seeing as determined by the config, use `ScoreboardManager#resetScoreboard(TabPlayer)`.  
To determine whether a player has a custom scoreboard set (one that was shown through the API), use `ScoreboardManager#hasCustomScoreboard(TabPlayer)`.

## Toggling scoreboard visibility

To change whether a player can see scoreboards, use `ScoreboardManager#setScoreboardVisible(TabPlayer, boolean, boolean)`, and to determine whether a player can see scoreboards, use `ScoreboardManager#hasScoreboardVisible(TabPlayer)`.  
To toggle whether a player can see scoreboards, use `ScoreboardManager#toggleScoreboard(TabPlayer, boolean)`. This will either make scoreboards visible if they are not already, or make them hidden if they are currently visible.

## Announcing a scoreboard

To announce a scoreboard to all players on the server for a given amount of ticks, use `ScoreboardManager#announceScoreboard(String, int)`, which will lookup a scoreboard with the given `String` name, and if one is found, send it to all players for the given `int` ticks.

# Events
TAB is using a custom platform-independent event API. As such, the same event listener code will work on all supported platforms. Usage is also different, let's take a look at an example:  
```
TabAPI.getInstance().getEventBus().register(PlayerLoadEvent.class, event -> {
   TabPlayer tabPlayer = event.getPlayer();

   if (event.isJoin()) {
      //Code
   } else {
      //Code
   }
});
```
Currently, the plugin provides three events:
* `TabLoadEvent` - Called when the plugin has finished its load, either on startup or plugin reload.
* `PlayerLoadEvent` - Called when the plugin has finished loading a player (either join or plugin reload).
* `PlaceholderRegisterEvent` - Called when the plugin is about to register a parser for used PlaceholderAPI placeholder, allowing to override it.
# Other information
The `TabPlayer` interface contains many other methods that may provide you with useful information, or that are not designed for usage, and so have not been documented here.

You should view its source code and read the documentation for this information.