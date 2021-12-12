**Installed the plugin on bungeecord but realized PlaceholderAPI doesn't support bungeecord ? We offer a solution.**

## Setting up support
1. Install TAB on bungeecord.
2. Install [PlaceholderAPI](https://www.spigotmc.org/resources/6245/) and [TAB-BukkitBridge](https://www.mc-market.org/resources/21641/) on all bukkit servers.  
  
**WARNING!** This **does not** add support for [TAB's internal bukkit-only placeholders](https://github.com/NEZNAMY/TAB/wiki/Placeholders#bukkit-only), only [PlaceholderAPI placeholders](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders)!  

**Note**: PlaceholderAPI placeholders will display their identifier on plugin reload/join at first before values are initialiazed. You can avoid display the identifier by using [Placeholder output replacements](https://github.com/NEZNAMY/TAB/wiki/Feature-guide%3A-Placeholder-output-replacements/) and replace identifier itself with empty text (or whatever you want). This delay is mostly visible only in scoreboard. Another solution would be to set up join delay for scoreboard (set it just slightly higher than placeholder with slowest refresh).