# Content
* [About](#about)
* [Internal placeholders](#internal-placeholders)
  * [Bukkit + Bungee](#bukkit--bungee)
  * [Bukkit only](#bukkit-only)
  * [Bungee only](#bungee-only)
* [PlaceholderAPI](#placeholderapi)
* [Refreshing](#refreshing)
  * [Refresh intervals](#refresh-intervals)
  * [Async refreshing](#async-refreshing)
* [Placeholder is not working](#placeholder-is-not-working)
  * [Internal placeholder is not working](#internal-placeholder-is-not-working)
  * [PlaceholderAPI placeholder is not working](#placeholderapi-placeholder-is-not-working)

# About
TAB offers various placeholders to display the most common information. It also supports [PlaceholderAPI placeholders](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders).

# Internal placeholders

Basic placeholders provided by the plugin. Most of these placeholders were added because they were requested by people who don't want to install another plugin just to show username. Some of them have configurable output in config.yml in `Placeholders` section. Unused placeholders do not affect performance in any way.  
**Warning: Trying to use a bukkit-only placeholder on bungeecord because you decided to copypaste config to bungee installation will result in those placeholders to not work!** Use their PlaceholderAPI alternatives with [PlaceholderAPI support on bungeecord](https://github.com/NEZNAMY/TAB/wiki/How-to-set-up-PlaceholderAPI-support-on-bungeecord).

## Bukkit + Bungee
```
%online%         - total online player count
%maxplayers%     - player limit configured in server files
%ping%           - player's ping (measured by server)
%player%         - player's real name, result of .getName(), cannot be fooled by plugins that change player name
%time%           - current real time, output configurable in config.yml
%date%           - current date, output configurable in config.yml
%rank%           - permission group of player, output can be improved with rank-aliases in config
%staffonline%    - amount of online players with tab.staff permission
%nonstaffonline% - amount of online players without tab.staff permission ( online - staffonline )
%memory-used%    - used RAM of server in MB
%memory-max%     - total RAM of server in MB
%memory-used-gb% - used RAM of server in GB
%memory-max-gb%  - total RAM of server in GB
%player-version% - version of player, such as "1.14.4"
%player-version-id% - network ID of player's version
%luckperms-prefix% - prefix from LuckPerms
%luckperms-suffix% - suffix from LuckPerms
%canseeonline%
    amount of online players the player can see in tablist (typically everyone except vanished players)  
    Note: This counts how many players the viewer sees in tablist. It should work with all vanish plugins  
    that remove vanished players from tablist. If your vanish plugin doesn't hide vanished players from tablist,
    then this placeholder won't work. In that case, check if they offer a placeholder for PlaceholderAPI 
    that you can use instead.
%canseestaffonline% - combination of %canseeonline% and %staffonline%
```

## Bukkit only
```
%world%             - name of world where player is
%worldonline%       - amount of players in the same world, might be useful with per-world-playerlist enabled
%money%             - money of player
%health%            - health of player
%tps%               - TPS of server from the last minute (measured by server)
%vault-prefix%      - prefix of player detected by Vault
%vault-suffix%      - suffix of player detected by Vault
%xPos%              - X position of player
%yPos%              - Y position of player
%zPos%              - Z position of player
%afk%               - afk status of player, detected by Essentials / AFKPlus / AntiAFKPlus / Purpur
%displayname%       - display name set by permission plugin, typically prefix + name + suffix
%deaths%            - death count of a player
%essentialsnick%    - nickname of player set by essentials (if no nickname is set, uses player's name)
```

## Bungee only
```
%server%                    - name of server where player is
%serveronline%              - amount of online players on server where the player is
%online_<servername>%       - online players on specified server
%canseeonline_<servername>% - amount of non-vanished (using PremiumVanish) online players on a specified server
```

# PlaceholderAPI
PlaceholderAPI is supported and relational placeholders are supported too.  
  
TAB also offers it's own placeholders into PlaceholderAPI. Full list:  
```
Current values with replaced placeholders:
%tab_tabprefix%
%tab_tabsuffix%
%tab_tagprefix%
%tab_tagsuffix%
%tab_customtabname%
%tab_customtagname%
%tab_belowname%
%tab_abovename%

Raw values without placeholders being replaced:
%tab_tabprefix_raw%
%tab_tabsuffix_raw%
%tab_tagprefix_raw%
%tab_tagsuffix_raw%
%tab_customtabname_raw%
%tab_customtagname_raw%
%tab_belowname_raw%
%tab_abovename_raw%

Other:
%tab_scoreboard_visible% - "Enabled" if visible, "Disabled" if not
%tab_bossbar_visible% - "Enabled" if visible, "Disabled" if not
%tab_ntpreview% - "Enabled" if previewing armor stands using /tab ntpreview, "Disabled" if not  
%tab_replace_<placeholder>% - applies placeholder output replacements to a PAPI placeholder (for example %tab_replace_essentials_vanished%)
%tab_placeholder_<placeholder>% - returns value of tab's internal placeholder (such as %tab_placeholder_rank% for %rank%)
```

# Refreshing
## Refresh intervals
TAB is refreshing placeholders in intervals. For internal placeholders it's using values I found the most optimal and set directly in the plugin. Refresh intervals for PlaceholderAPI placeholders can be [configured](https://github.com/NEZNAMY/TAB/wiki/Optimizing-the-plugin#2---placeholder-refresh-intervals).  
  
## Async refreshing
By default, all placeholders are refreshed asynchronously so they don't slow down the server. Some placeholders however require to be refreshed in the main thread, causing problems or throwing errors. For those, replace them with `%sync:<original placeholder>%` and they will be refreshed in the main thread, for example `%sync:server_total_entities%`.  
Keep in mind that you should configure reasonable refresh interval for these placeholders to not cause TPS drops. Configured refresh intervals and CPU usage of placeholders can be checked using `/tab cpu`.

# Placeholder is not working
When using a placeholder, you should know if it's a [TAB's internal placeholder](#internal-placeholders) or a [PlaceholderAPI placeholder](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders). If you don't, that's the problem.  
  
**Note:** Don't forget that using `%` symbol will mess up placeholder starts and ends, breaking all placeholders after it. To make the symbol display correctly without messing up placeholders, use `%%` instead.

## Internal placeholder is not working
All TAB's internal placeholders are listed above. Some of them are bukkit only (meaning they won't work on bungeecord) and some are bungee only. **Trying to use a bukkit-only placeholder on bungeecord as a result of copypasting the config from bukkit version thinking it's identical will not work for you and those placeholders will not work.**  
If you want to use those, [set up PlaceholderAPI support on bungeecord](https://github.com/NEZNAMY/TAB/wiki/How-to-set-up-PlaceholderAPI-support-on-bungeecord) and find their PlaceholderAPI equivalent. Large portion of those are included on [PlaceholderAPI's wiki](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders).  
For example you can use %vault_prefix% instead of %vault-prefix%, %essentials_nickname% instead of %essentialsnick%, %essentials_afk% instead of %afk% and so on.  

## PlaceholderAPI placeholder is not working
If you have TAB installed on bungeecord, make sure you [set up PlaceholderAPI support on bungeecord](https://github.com/NEZNAMY/TAB/wiki/How-to-set-up-PlaceholderAPI-support-on-bungeecord) as there is no other way to retrieve data from technically a different server.  
  
If you have TAB on bukkit or the previous step did not work, make sure it works when using `/papi parse me <placeholder>`. If it does not work, the issue is not on TAB's end and this should be discussed with author of the placeholder.