TODO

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
    <version>2.8.8</version>
  </dependency>
</dependencies>
 ```

# TABAPI
To start, import `me.neznamy.tab.api.TABAPI` class. Here you can access several basic methods:  
`getPlayer(UUID id)` - returns player based on uuid  
`getPlayer(String name)` - returns players based on exact name  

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