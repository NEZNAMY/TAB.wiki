# Content
* [Maven repository](#maven-repository)  
* [Getting started](#getting-started)  
* [Scoreboard teams](#scoreboard-teams)  
  * [Changing prefix/name/suffix](#changing-prefixnamesuffix)  
  * [Manipulating visibility](#manipulating-visibility)  
  * [Collision](#collision)
  * [Altering team names](#altering-team-names)
  * [Disabling team handling](#disabling-team-handling)
* [Sidebar scoreboard](#sidebar-scoreboard)  
  * [Sending a scoreboard defined in premiumconfig.yml](#sending-a-scoreboard-defined-in-premiumconfigyml)  
  * [Sending a custom scoreboard](#sending-a-custom-scoreboard)  
  * [Removing custom scoreboard](#removing-custom-scoreboard)  
* [Creating placeholders](#creating-placeholders)
  * [Server placeholders](#server-placeholders)
  * [Player placeholders](#player-placeholders)
  * [Relational placeholders](#relational-placeholders)
* [Other notable TabPlayer methods](#other-notable-tabplayer-methods)  
* [Events](#Events)  

# Maven repository

```
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependencies>
  <!-- TAB -->
  <dependency>
    <groupId>com.github.NEZNAMY</groupId>
    <artifactId>TAB</artifactId>
    <version>2.9.0</version>
  </dependency>
</dependencies>
 ```

# Getting started
To start, import `me.neznamy.tab.api.TABAPI` class. Here you can access several static methods, most notably being  
`TabPlayer getPlayer(UUID id)` - returns player based on uuid  
`TabPlayer getPlayer(String name)` - returns players based on exact name  
These return instance of player, which you can then further work with. They will return null if player was not found.  
**Warning: You can't use these methods in PlayerJoinEvent immediately, because TAB loads players asynchronously to not drop down server TPS. You'll need to delay the task, 1 tick should be enough in most cases.**  

# Scoreboard teams
## Changing prefix/name/suffix
To change these values, you have 2 methods you can use:  
`void setValueTemporarily(EnumProperty type, String value)` - temporarily (until plugin reload) changes property value of player  
`void setValuePermanently(EnumProperty type, String value)` - permanently (saves into config) changes property value of player  
As EnumProperty you can use `TAGPREFIX` and `TAGSUFFIX`.  
After [enabling unlimited nametag mode](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-nametag-mode#enabling) you will unlock additional properties:  `CUSTOMTAGNAME` (name itself), `ABOVENAME` (a line of text above nametag), `BELOWNAME` (a line of text below nametag).  
You can also check for it and enable it using  
`boolean isUnlimitedNameTagModeEnabled()` - returns true if it is, false if not  
`void enableUnlimitedNameTagModePermanently()` - enables the feature if it's disabled (bukkit only)  

## Manipulating visibility
You can use the following methods in TabPlayer class:  
`void hideNametag()` - makes player's nametag invisible to everyone  
`void showNametag()` - reverts the API call from above  
`void hideNametag(UUID viewer)` - makes player's nametag invisible for that specific viewer  
`void showNametag(UUID viewer)` - reverts the API call from above  
`boolean hasHiddenNametag()` - returns true if nametag was hidden using API, false if not  
Nametag is shown by default, unless it's hidden. Using `hideNametag()` will make it invisible for everyone and the only way to revert is by calling `showNametag()`. When hiding for specific player, this can be reverted by calling show with the viewer uuid. Calling `hideNametag()` and then `showNametag(UUID)` will not work that way.  

## Collision
`TabPlayer#setCollisionRule(Boolean)` - forces collision rule of player (true = enabled, false = disabled). Setting it to null removes forced value and lets plugin's internal logic control collision again.  
`TabPlayer#getCollisionRule()` - returns forced value or null if no value is forced.

## Altering team names
`TabPlayer#forceTeamName(String)` - forces team name of player. TAB will no longer try to refresh player's team name. Calling this method unregisters player's current team and registers new one. Team name cannot be longer than 16 characters long. Calling this method with `null` argument removes forced name, resumes refreshing and registers team with original name.  
`TabPlayer#getForcedTeamName()` - returns forced team name if set. Returns `null` if no team name is forced.  

## Disabling team handling
`TabPlayer#pauseTeamHandling()` - unregisters player's team and no longer handles it, as well as disables anti-override for teams. If team handling was paused already, nothing happens.  
`TabPlayer#resumeTeamHandling()` - registers player's team andm resumes team handling if it was before paused, if not, nothing happens.  
`TabPlayer#hasTeamHandlingPaused()` - returns true if team handling is paused, false if not.  

# Sidebar scoreboard
Forcing a scoreboard to player will automatically disable automatic scoreboard assignment so it doesn't overwrite your scoreboard until you unregister it.  

## Sending a scoreboard defined in premiumconfig.yml
Get an instance of TabPlayer from TABAPI class and use `TabPlayer#showScoreboard(String name)` where `name` is name of the scoreboard defined in premiumconfig.yml  

## Sending a custom scoreboard
First, create a scoreboard using `TABAPI.createScoreboard(String name, String title, List<String> lines)`.  
`name` is name of scoreboard (can be anything you want), this will allow you to use that scoreboard in premiumconfig.yml despite it not being defined directly. If you don't want to do it, just put any name.  
`title` and `lines` support placeholders that update automatically by the plugin, so you don't need to do anything to refresh it.  
Then, send your scoreboard using `TabPlayer#showScoreboard(Scoreboard)`.  

## Removing custom scoreboard
Use `TabPlayer#removeCustomScoreboard()`. This will remove current scoreboard sent using the API and reactivate automatic scoreboard sending based on configuration.  

# Creating placeholders
Each placeholder constructor has 2 arguments, first being the identifier and second being refresh interval in milliseconds.  

## Server placeholders
These placeholders return the same value for all players. They can be registered using  
`void registerServerPlaceholder(ServerPlaceholder placeholder)`,  
where you must define your own ServerPlaceholder class. Example:  
```
TABAPI.registerServerPlaceholder(new ServerPlaceholder("%MyPlaceholder%", 1000) {

	@Override
	public String get() {
		return "Welcome to our server";
	}
});
```

## Player placeholders
These placeholders (may) return different value for each player. They can be registered using  
`void registerPlayerPlaceholder(PlayerPlaceholder placeholder)`,  
where you must define your own PlayerPlaceholder class. Example:  
```
TABAPI.registerPlayerPlaceholder(new PlayerPlaceholder("%MyPlaceholder%", 1000) {

	@Override
	public String get(TabPlayer p) {
		return "Welcome " + p.getName();
	}
});
```

## Relational placeholders
These placeholders return different output for each pair of players. They can be registered using  
`void registerRelationalPlaceholder(RelationalPlaceholder placeholder)`,  
where you must define your own RelationalPlaceholder class. Example:  
```
TABAPI.registerRelationalPlaceholder(new RelationalPlaceholder("%rel_world_color%", 10000) {

	@Override
	public String get(TabPlayer viewer, TabPlayer target) {
		if (viewer.getWorldName().equals(target.getWorldName())) {
			//they are in same world
			return "&7";
		} else {
			//they are not in the same world
			return "&8";
		}
	}
});
```

# Other notable TabPlayer methods
`String getName()` - returns player's name  
`UUID getUniqueId()` - returns player's UUID  
`ProtocolVersion getVersion()` - returns player's protocol version  
`Object getPlayer()` - returns platform-specific player object, casting is required  
`void sendCustomPacket(UniversalPacketPlayOut packet)` - sends the player a packet defined in `me.neznamy.tab.shared.packets`  
`void sendPacket(Object packet)` - sends the player a platform-specific packet  
`void sendMessage(String message, boolean translateColors)` - sends a message to the player  
`String getGroup()` - returns primary permission group chosen based on [How to assign players into groups](https://github.com/NEZNAMY/TAB/wiki/How-to-assign-players-into-groups)  
`void setValueTemporarily(EnumProperty type, String value)` - temporarily (until plugin reload) changes property value of player  
`void setValuePermanently(EnumProperty type, String value)` - permanently (saves into config) changes property value of player  
`String getTemporaryValue(EnumProperty type)` - returns temporary value set using API or null if none is set  
`boolean hasTemporaryValue(EnumProperty type)` - returns true if temporary value is assigned, false if not  
`void removeTemporaryValue(EnumProperty type)` - removes temporary value if any is set  
`String getOriginalValue(EnumProperty type)` - returns original value configured in config.yml, useful if you want to add something to it but keep original value  

# Events
Currently the plugin only has 1 event, which is different for every platform:  
`BukkitTABLoadEvent`  
`BungeeTABLoadEvent`  
It is called once the plugin fully loads. This includes server startup, reload, plugman reload and /tab reload.  