# Content
* [About](#about)  
* [Configuration](#configuration)  
* [Limitations](#limitations)  
* [Additional info](#additional-info)
  * [Additional note 1 - Appearance on Bedrock edition](#additional-note-1---appearance-on-bedrock-edition)
  * [Additional note 2 - Spectator gamemode](#additional-note-2---spectator-gamemode)
* [Tips & Tricks](#tips--tricks)
  * [Tip 1 - Displaying both ping and hearts](#tip-1---displaying-both-ping-and-hearts)

# About
The scoreboard objective with PLAYER_LIST display slot. It supports 2 display types:  
* yellow number  
![](https://images-ext-1.discordapp.net/external/ioDTFWFe9qUGg8ZgNFCPIoXN6B-EnbqHb0WXE9200a8/https/image.prntscr.com/image/w8sjR4y9QhuaEcnU5tGTmw.png)  
* hearts  
![](https://images-ext-2.discordapp.net/external/RxWu_5hBSLUWqS7vCvSPY9PnNxkYfAMQQXwkbi6GEyU/https/image.prntscr.com/image/edpM4XpOT1q3SsQ5vYNjzQ.png)  

This feature can be configured in **config.yml** under **yellow-number-in-tablist** section.  

# Configuration
| Option name | Default value | Description |
| ------------- | ------------- | ------------- |
| enabled | true | Enables / Disables the feature |
| value | "%ping%" | Defines value displayed. You can set this to any placeholder that outputs a number. Setting value to [`%health%`, `%player_health%` or `%player_health_rounded%`](https://github.com/NEZNAMY/TAB/blob/master/shared/src/main/java/me/neznamy/tab/shared/features/YellowNumber.java#L35-L36) will result in the display type being changed to hearts instead of number. If you want to display health but as a number and not hearts, set value to `0%health%` for example. |
| disable-in-worlds | *List* | List of worlds where the feature should be disabled. See [Disabling features in worlds / servers](https://github.com/NEZNAMY/TAB/wiki/Disabling-features-in-worlds-%7C-servers) for more info. |
| disable-in-servers | *List* | List of servers where the feature should be disabled. See [Disabling features in worlds / servers](https://github.com/NEZNAMY/TAB/wiki/Disabling-features-in-worlds-%7C-servers) for more info. |

# Limitations
Only 2 display types are supported - number and hearts. As the name implies, number's color is yellow and cannot be changed.  
This can be bypassed with [Aligned Tabsuffix feature](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Aligned-Tabsuffix).

# Additional info
## Additional note 1 - Appearance on Bedrock edition
This minecraft function has a completely different implementation on Bedrock.  
First problem is that it still displays players who were supposed to be removed (left the game / vanished). There is no known fix for this.  
Second, the title, which is completely unused in java version, is displayed on bedrock.  
Disabling this feature is the only way to avoid these problems.  

## Additional note 2 - Spectator gamemode
The feature will not be visible on players with spectator gamemode. To resolve this, check out [Spectator fix](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Spectator-fix) feature.  

# Tips & Tricks
## Tip 1 - Displaying both ping and hearts
The feature does not allow you to display both hearts and ping at the same time.  
However, you can put ping into tabsuffix (`/tab group _DEFAULT_ tabsuffix " &e%ping%"`). Alternatively, you can use healthbar expansion from PlaceholderAPI and use `%healthbar_default%` in tabsuffix (but it won't look as good).  
You can also enable [Aligned tabsuffix](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Aligned-Tabsuffix) for alignment.