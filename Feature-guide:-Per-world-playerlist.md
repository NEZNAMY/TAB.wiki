# Content
* [About](#about)  
* [Enabling](#enabling)
* [Configuration](#configuration)  
  * [Grouping playerlist from multiple worlds](#grouping-playerlist-from-multiple-worlds)  
  * [Seeing all players on the server from some world](#seeing-all-players-on-the-server-from-some-world)  
  * [Additional settings](#additional-settings)  

# About
This feature allows you to limit players you see in tablist to only players in your world, or in a group of worlds.  

To use it, you need TAB installed on bukkit server. This option is not available on bungeecord.  
  
# Enabling
Open **config.yml** and find this section:
```
per-world-playerlist:
  enabled: false
  allow-bypass-permission: false
  ignore-effect-in-worlds:
    - ignoredworld
    - build
  shared-playerlist-world-groups:
    lobby:
      - lobby1
      - lobby2
    minigames:
      - paintball
      - bedwars
```
To enable the feature, set  
```
per-world-playerlist:
  enabled: true
```

# Configuration
## Grouping playerlist from multiple worlds
In case you want multiple worlds to share playerlist despite this option enabled, create a group and put world names there. The default example  
```
per-world-playerlist:
  shared-playerlist-world-groups:
    lobby:
      - lobby1
      - lobby2
    minigames:
      - paintball
      - bedwars
```
contains 2 groups, each of them consisting of 2 worlds. World group name can be anything (in our case they're called "lobby" and "minigames"). Under group name, list the actual world names.  
  
With this setup, "lobby1" and "lobby2" will share playerlist, as well as "paintball" with "bedwars". All other worlds will have playerlist not shared with any other worlds. Creating a group for 1 world only is completely useless.  

## Seeing all players on the server from some world
If despite enabling this option you want players to see everyone on the server from specific worlds, you can list those worlds at  
```
per-world-playerlist:
  ignore-effect-in-worlds:
    - ignoredworld
    - build
```
Now, players in "ignoredworld" and "build" worlds will see everyone on the server.  

## Additional settings
`  allow-bypass-permission: false`  
If enabled, players with `tab.bypass` permission will see everyone in tablist despite this feature enabled.  