When using a placeholder, you should know if it's a [TAB's internal placeholder](https://github.com/NEZNAMY/TAB/wiki/Placeholders) or a PlaceholderAPI placeholder.  
  
**Note:** Don't forget that using `%` symbol will mess up placeholder starts and ends. To avoid this, you can for example create a single frame animation and just put the `%` symbol as text and use it. Since the next TAB release, using `%%` will be a new way around this which will display the symbol correctly.

# Internal placeholder is not working
All TAB's internal placeholders are listed on the [Placeholders](https://github.com/NEZNAMY/TAB/wiki/Placeholders) page. Some of them are bukkit only (meaning they won't work on bungeecord) and some are bungee only. **Trying to use a bukkit-only placeholder on bungeecord as a result of copypasting the config from bukkit version thinking it's identical will not work for you and those placeholders will not work.**  
If you want to use those, [set up PlaceholderAPI support on bungeecord](https://github.com/NEZNAMY/TAB/wiki/How-to-set-up-PlaceholderAPI-support-on-bungeecord) and find their PlaceholderAPI equivalent. Large portion of those are included on [PlaceholderAPI's wiki](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders).  
For example you can use %vault_prefix% instead of %vault-prefix%, %essentials_nickname% instead of %essentialsnick%, %essentials_afk% instead of %afk% and so on.  

# PlaceholderAPI placeholder is not working
If you have TAB installed on bungeecord, make sure you [set up PlaceholderAPI support on bungeecord](https://github.com/NEZNAMY/TAB/wiki/How-to-set-up-PlaceholderAPI-support-on-bungeecord) as there is no other way to retrieve data from technically a different server.  
  
If you have TAB on bukkit or the previous step did not work, make sure it works when using `/papi parse me <placeholder>`. If it does not work, the issue is not on TAB's end and this should be discussed with author of the placeholder. Most of the time it's just missing expansion, although TAB is made to automatically download those you are using.  