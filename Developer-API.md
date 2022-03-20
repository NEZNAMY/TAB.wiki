# Content
* [Adding the dependency](#adding-the-dependency)
* [Getting started](#getting-started)
* [The tab list](#the-tab-list)
  * [Formatting](#formatting)
  * [Header and footer](#header-and-footer)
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
* [Boss Bars](#boss-bars)
  * [Creating a boss bar](#creating-a-boss-bar)
  * [Retrieving existing boss bars](#retrieving-existing-boss-bars)
  * [Players and boss bars](#players-and-boss-bars)
  * [Announcing boss bars](#announcing-boss-bars)
* [Placeholders](#placeholders)
  * [Types of placeholders](#types-of-placeholders)
    * [Server](#server)
    * [Player](#player)
    * [Relational](#relational)
* [Events](#Events)
* [Other information](#other-information)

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
    <version>3.0.2</version>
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
    compileOnly 'me.neznamy:tab-api:3.0.2'
}
```

Kotlin:
```kotlin
repositories {
    maven("https://repo.kryptonmc.org/releases")
}

dependencies {
    compileOnly("me.neznamy", "tab-api", "3.0.2")
}
```

**WARNING: DO NOT SHADE THE API IN TO YOUR JAR! DO NOT RELOCATE THE API FROM ITS ORIGINAL PACKAGE!**  

If you relocate, the API that you are calling will also get relocated in your code, meaning that you will be trying to call the relocated API. If you shade the API in, your code could load that bundled API, causing class path conflicts.
Ensure that you are using **`<scope>provided</scope>` for Maven**, or **`compileOnly` for Gradle**.

# Getting started
First of all, you need to get an instance of the API. You can do this with `TabAPI.getInstance()`.  
The `TabAPI` class that you want to import is located in the `me.neznamy.tab.api` package. If you do not see this imported, or it is imported but the package is not `me.neznamy.tab.api`, then you have the **wrong class**.

Now you have the instance, you can get a `TabPlayer` with the methods `getPlayer(UUID)` and `getPlayer(String)`, to get players by UUID and name respectively.  
It is recommended to get players by **UUID** if you are dealing with players that may be offline, as names are not unique past a single session (players can log out, change their username, and log back in again, and they'll have a different username).  
If no player was found with the UUID or the name that you gave, these methods will return `null`. It is important that you catch this, to avoid running in to a `NullPointerException`. You should **NOT** assume that just because a player has logged in that TAB will already have a player for them, as players are processed asynchronously. This will be especially true for join events like `PlayerJoinEvent`, as TAB's join handler may not fire before yours if it is at a lower priority to yours.

If you want to be 100% sure that the player you want is loaded when you want to process them, use `TabPlayerLoadEvent`. This will give you the `TabPlayer` that has been loaded, so that you can process that `TabPlayer`.

# The tab list

## Formatting
To view or update the formatting for a player, you first need access to a `TabPlayer` instance. See above for how to get one of those.  
You can then use the `TablistFormatManager` to do this. Get its instance using `TabAPI.getInstance().getTablistFormatManager()`.

To get the values for the respective formatting, use the following:
* For prefixes, use `TablistFormatManager#getCustomPrefix(TabPlayer)` to get the current custom prefix, or `TablistFormatManager#getOriginalPrefix(TabPlayer)` to get the original prefix.
* For names, use `TablistFormatManager#getCustomName(TabPlayer)` to get the current custom name, or `TablistFormatManager#getOriginalName(TabPlayer)` to get the original name.
* For suffixes, use `TablistFormatManager#getCustomSuffix(TabPlayer)` to get the current custom suffix, or `TablistFormatManager#getOriginalSuffix(TabPlayer)` to get the original suffix.
  
To set the values for the respective formatting, use the following:
* For prefixes, use `TablistFormatManager#setPrefix(TabPlayer, String)`.
* For names, use `TablistFormatManager#setName(TabPlayer, String)`.
* For suffixes, use `TablistFormatManager#setSuffix(TabPlayer, String)`.

To reset the values for the respective formatting back to their original values, use the following:
* For prefixes, use `TablistFormatManager#resetPrefix(TabPlayer)`.
* For names, use `TablistFormatManager#resetName(TabPlayer)`.
* For suffixes, use `TablistFormatManager#resetSuffix(TabPlayer)`.

## Header and footer
To view or update the formatting for a player, you first need access to a `TabPlayer` instance. See above for how to get one of those.  
You can then use the `HeaderFooterManager` to do this. Get its instance using `TabAPI.getInstance().getHeaderFooterManager()`.

To set the header and/or footer for a player, use the following:
* For just the header, use `HeaderFooterManager#setHeader(TabPlayer, String)`.
* For just the footer, use `HeaderFooterManager#setFooter(TabPlayer, String)`.
* For both the header and the footer, use `HeaderFooterManager#setHeaderAndFooter(TabPlayer, String, String)`.

To reset the header and/or footer for a player back to their original values, use the following:
* For just the header, use `HeaderFooterManager#resetHeader(TabPlayer, String)`.
* For just the footer, use `HeaderFooterManager#resetFooter(TabPlayer, String)`.
* For both the header and the footer, use `HeaderFooterManager#resetHeaderAndFooter(TabPlayer, String, String)`.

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

# Boss Bars

Boss bars can either be created or retrieved using the `BossBarManager`. Get it using `TabAPI.getInstance().getBossBarManager()`.

A boss bar is made up of a few things:
* A name. This is either the name given in the config, if the bar was loaded from the config, or the string form of the unique identifier described below.
* A unique identifier. This is randomly generated, and is designed for use internally on older versions, where dedicated boss bars did not exist, and so an entity had to be used to create a boss bar.
* A title. This is the display message of the boss bar. If placeholders are used, this will contain their raw identifiers, **without replacement**.
* The progress. This is used to determine how many bars on the boss bar should be full.
* The colour. This determines what colour the boss bar will appear when it is shown to clients.
* The style. This determines how many segments, if any, the boss bar will be split in to.
* The viewers. This is a list of all the players that can currently see the boss bar.

## Creating a boss bar

To create a boss bar, you can use `BossBarManager#createBossBar`. The first variant of this accepts a title string, the progress as a float, and the colour and style as enum constants.  
The second variant accepts all of the previous as strings, to allow for placeholders, though the given placeholders must adhere to the following requirements:
* Progress placeholders MUST return something that can be converted to a float with `Float.valueOf(String)`.
* Colour and style placeholders MUST return something that can be converted to a `BarColor` or `BarStyle` respectively, using `Enum#valueOf(String)`. Note that `valueOf` is **case sensitive**.

## Retrieving existing boss bars

To retrieve a boss bar, you can either get by name (for boss bars defined in the configuration), or by unique ID (for boss bars defined by the API), using `BossBarManager#getBossBar`.

## Players and boss bars

To temporarily send a boss bar to a player, use `BossBarManager#sendBossBarTemporarily`, which accepts a `TabPlayer`, the target player to send the boss bar to, a `String`, the name of the boss bar to send, and an `int`, the duration that the boss bar will be shown for.

To toggle a player's boss bar, you can use `BossBarManager#toggleBossBar`, which accepts a `TabPlayer`, the target player to toggle the boss bar for, and a `boolean`, whether to send a message to the player indicating that their boss bar has been toggled.

To determine whether a given player can see their boss bar, use `BossBarManager#hasBossBarVisible`, and to set whether they have their boss bar visible, use `BossBarManager#setBossBarVisible`.

## Announcing boss bars

To send a boss bar to all players on the server using `BossBarManager#announceBossBar`, which accepts a `String`, the name of the boss bar, and an `int`, the duration that the boss bar will be displayed for before it disappears.

To retrieve the list of currently announced boss bars with `BossBarManager#getAnnouncedBossBars`.

# Placeholders
For working with placeholders, you will need the `PlaceholderManager`. Get it using `TabAPI.getInstance().getPlaceholderManager()`.

Placeholders have two attributes:
* An identifier, which is used to uniquely identify the placeholder. This is also what's usually used for replacement. For example, in `%uptime%`, the identifier is `%uptime%`.
* A refresh rate, which is how often the placeholder's refresh function will be called, to get a new value to display.

## Types of placeholders

### Server
Server placeholders are global to the entire plugin. Their values are not dependent on player.  
Examples of server placeholders would be uptime and TPS placeholders.  
  
To register a new server placeholder, use `PlaceholderManager#registerServerPlaceholder(String, int, Supplier<Object>)`. The first two parameters are explained above, and the last parameter is a function that will be called to refresh the value of the placeholder. Example:  
```
TabAPI.getInstance().getPlaceholderManager().registerServerPlaceholder("%system-time%", 50, () -> System.currentTimeMillis());
```
This placeholder will show current system time and update every 50 milliseconds.

### Player
Player placeholders are calculated on a per-player basis. These depend on the player that we want to get the value for.  
Examples of player placeholders would be nickname and prefix.  
  
To register a new player placeholder, use `PlaceholderManager#registerPlayerPlaceholder(String, int, Function<TabPlayer, Object>)`. The first two parameters are explained above, and the last parameter is a function that will be called to refresh the value of the placeholder. Example:  
```
TabAPI.getInstance().getPlaceholderManager().registerPlayerPlaceholder("%player-uuid%", -1, player -> player.getUniqueId());
```
This placeholder will show player's UUID and never refreshes, since UUID doesn't change at runtime.  

### Relational
Relational placeholders are calculated using a pair of players, instead of a single one. These depend on the player pair that we want to get the value for. Their identifier must start with `rel_`.  
  
To register a new relational placeholder, use `PlaceholderManager#registerRelationalPlaceholder(String, int, BiFunction<TabPlayer, TabPlayer, Object>)`. The first two parameters are explained above, and the last parameter is a function that will be called to refresh the value of the placeholder. Example:  
```
TabAPI.getInstance().getPlaceholderManager().registerRelationalPlaceholder("%rel_staff_version%", 1000, (viewer, target) -> {
    if (viewer.hasPermission("tab.staff")) {
        return target.getVersion().getFriendlyName();
    } else {
        return "";
    }
});
```
This placeholder will show version of players, but only to those, who have `tab.staff` permission. First player in the method is viewer, second player is target. Same order is applied when hooking into PlaceholderAPI as well.

# Events
Currently, the plugin provides three events, though these are only available on the respective platforms.

The events are:
* `TabLoadEvent` - Called when the plugin has finished its initial load.
* `PlayerLoadEvent` - Called when the plugin has finished loading a player.
* `PlaceholderRegisterEvent` - Classed when the plugin has finished adding an internal placeholder.

With the introduction of an event bus in the API the way of working with these events has changed.  
Take a look at the example below making use of the `PlayerLoadEvent`.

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

# Other information
The `TabPlayer` interface contains many other methods that may provide you with useful information, or that are not designed for usage, and so have not been documented here.

You should view it's source code and read the documentation for this information.