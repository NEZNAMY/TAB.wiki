# Content
* All API classes can be found in [api package](https://github.com/NEZNAMY/TAB/tree/master/src/main/java/me/neznamy/tab/api)  
* [Maven repository](#maven-repository)  
* [TABAPI](#TABAPI)  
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
    <artifactId>TAB-API</artifactId>
    <version>2.8.10</version>
  </dependency>
</dependencies>
 ```

# TABAPI
**To start, import `me.neznamy.tab.api.TABAPI` class. Here you can access several static methods:**  

`TabPlayer getPlayer(UUID id)` - returns player based on uuid  
`TabPlayer getPlayer(String name)` - returns players based on exact name  
`boolean isUnlimitedNameTagModeEnabled()` - returns true if it is, false if not  
`void enableUnlimitedNameTagModePermanently()` - enabled the feature if it's disabled (bukkit only)  
`void registerServerPlaceholder(ServerPlaceholder placeholder)` - registers a custom server placeholder (output same for all players)  
`void registerPlayerPlaceholder(PlayerPlaceholder placeholder)` - registers a custom player placeholder (output may be different for each player)  
`void registerRelationalPlaceholder(RelationalPlaceholder placeholder)` - registers a custom relational placeholder  
`Scoreboard createScoreboard(String name, String title, List<String> lines)` - created a custom scoreboard with specified parameters  
`void registerAFKProvider(AFKProvider afk)` - registers a custom provider for %afk% placeholder  
`void registerPermissionPlugin(PermissionPlugin permission)` - registers a custom permission plugin interface  
`BossBar createBossBar(String name, String title, float progress, BarColor color, BarStyle style)` - creates a bossbar with specified parameters  
`BossBar createBossBar(String name, String title, String progress, String color, String style)` - creates a bossbar with specified parameters that can contain placeholders  


# Useful TabPlayer methods  
`void setValueTemporarily(EnumProperty type, String value)` - temporarily (until plugin reload) changes property value of player  
`void setValuePermanently(EnumProperty type, String value)` - permanently (saves into config) changes property value of player  
`String getTemporaryValue(EnumProperty type)` - returns temporary value set using API or null if none is set  
`boolean hasTemporaryValue(EnumProperty type)` - returns true if temporary value is assigned, false if not  
`void removeTemporaryValue(EnumProperty type)` - removes temporary value if any is set  
`String getOriginalValue(EnumProperty type)` - returns original value configured in config.yml, useful if you want to add something to it but keep original value  
`void hideNametag()` - makes player's nametag invisible to everyone  
`void showNametag()` - reverts the API call from above  
`void hideNametag(UUID viewer)` - makes player's nametag invisible for that specific viewer  
`void showNametag(UUID viewer)` - reverts the API call from above  
`boolean hasHiddenNametag()` - returns true if nametag was hidden using API, false if not  

**Other notable methods**  
`String getName()` - returns player's name  
`UUID getUniqueId()` - returns player's UUID  
`ProtocolVersion getVersion()` - returns player's protocol version  
`Object getPlayer()` - returns platform-specific player object, casting is required  
`boolean hasPermission(String permission)` - calls platform-specific API method and returns the result  
`void sendCustomPacket(UniversalPacketPlayOut packet)` - sends the player a packet defined in `me.neznamy.tab.shared.packets`  
`void sendPacket(Object packet)` - sends the player a platform-specific packet  
`void sendMessage(String message, boolean translateColors)` - sends a message to the player  
`String getGroup()` - returns primary permission group chosen based on [How to assign players into groups](https://github.com/NEZNAMY/TAB/wiki/How-to-assign-players-into-groups)  
`Property getProperty(String name)` - returns an instance of `me.neznamy.tab.shared.Property` with specified name or null if not defined  


# Manipulating scoreboard
Forcing a scoreboard to player will automatically disable automatic scoreboard assignment so it doesn't overwrite your scoreboard until you unregister it.  

**Sending a scoreboard defined in premiumconfig.yml**  
Get an instance of TabPlayer from TABAPI class and use `TabPlayer#showScoreboard(String name)` where `name` is name of the scoreboard defined in premiumconfig.yml  

**Sending a custom scoreboard**  
First, create a scoreboard using `TABAPI.createScoreboard(String name, String title, List<String> lines)`.  
`name` is name of scoreboard (can be anything you want), this will allow you to use that scoreboard in premiumconfig.yml despite it not being defined directly. If you don't want to do it, just put any name.  
`title` and `lines` support placeholders that update automatically by the plugin, so you don't need to do anything to refresh it.

**Removing custom scoreboard**  
Call `TabPlayer#removeCustomScoreboard()`  

# Events
Plugin only has 1 event, which is different for every platform:  
`BukkitTABLoadEvent`  
`BungeeTABLoadEvent`  
`VelocityTABLoadEvent`  
It is called once the plugin fully loads. This includes server startup, reload, plugman reload and /tab reload.