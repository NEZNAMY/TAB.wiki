# Content
* [About](#about)  
* [Configuration](#configuration)  
* [Disabling in worlds / servers](#disabling-in-worlds--servers)
* [Additional notes](#additional-notes)  
* [Limitations](#limitations)  
* [Additional info](#additional-info)
  * [Additional note 1 - Bedrock client incompatibility](#additional-note-1---bedrock-client-incompatibility)

# About
![](https://images-ext-1.discordapp.net/external/ioDTFWFe9qUGg8ZgNFCPIoXN6B-EnbqHb0WXE9200a8/https/image.prntscr.com/image/w8sjR4y9QhuaEcnU5tGTmw.png)  
The scoreboard objective with PLAYER_LIST display slot. It supports 2 display types:  
* yellow number  
* hearts  

# Enabling
Open **config.yml** and set:  
```
yellow-number-in-tablist:
  enabled: true
```
Setting it to false will disable the feature.

# Configuration
`value` defines value displayed.  
You can set this to any placeholder that outputs a number. Setting value to [`%health%`, `%player_health%` or `%player_health_rounded%`](https://github.com/NEZNAMY/TAB/blob/master/shared/src/main/java/me/neznamy/tab/shared/features/YellowNumber.java#L35-L36) will result in the display type being changed to hearts instead of number.

![](https://images-ext-2.discordapp.net/external/RxWu_5hBSLUWqS7vCvSPY9PnNxkYfAMQQXwkbi6GEyU/https/image.prntscr.com/image/edpM4XpOT1q3SsQ5vYNjzQ.png)  
If you want to display health but as a number not hearts, set value to `0%health%` for example.  

# Disabling in worlds / servers
```
yellow-number-in-tablist:
  disable-in-worlds:
    - disabledworld
  disable-in-servers:
    - disabledserver
```
To disable the feature in all worlds except listed ones, add `WHITELIST` keyword to the list, which will make it a list of enabled worlds / servers instead. Example:  
```
yellow-number-in-tablist:
  disable-in-worlds:
    - WHITELIST
    - enabledworld
```
**Note**: Disabling in servers is BungeeCord only. To make disabling in worlds work on BungeeCord, install [TAB-Bridge](https://www.mc-market.org/resources/21641) plugin on backend servers.

# Additional notes
**Note 1:** The feature will not be visible on players with spectator gamemode. To resolve this, check out [Spectator fix](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Spectator-fix) feature.  
  
# Limitations
Only 2 display types are supported - number and hearts. As the name implies, number's color is yellow and cannot be changed.  
This can be bypassed with [Aligned Tabsuffix feature](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Aligned-Tabsuffix).

# Additional info
## Additional note 1 - Bedrock client incompatibility
This minecraft function has a completely different implementation on Bedrock. One of the problems is that it still displays players who were supposed to be removed (left the game / vanished). There is no known fix for this other than disabling this feature.