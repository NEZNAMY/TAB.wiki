# Plugin's own placeholders

Basic placeholders provided by the plugin. Most of these placeholders were added because they were requested by people who don't want to install another plugin just to show username. Some of them have configurable output in config.yml in `Placeholders` section. Unused placeholders do not affect performance in any way.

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
%luckperms-prefix% - prefix from LuckPerms
%luckperms-suffix% - suffix from LuckPerms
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
%canseeonline%
    amount of online players the player can see in tablist (typically everyone except vanished players)  
    Note: This counts how many players the viewer sees in tablist. It should work with all vanish plugins  
    that remove vanished players from tablist. If your vanish plugin doesn't hide vanished players from tablist,
    then this placeholder won't work. In that case, check if they offer a placeholder for PlaceholderAPI 
    that you can use instead.
%canseestaffonline% - combination of %canseeonline% and %staffonline%
%xPos%              - X position of player
%yPos%              - Y position of player
%zPos%              - Z position of player
%afk%               - afk status of player, detected by xAntiAFK / AFKPlus / AutoAFK / Essentials / AntiAFKPlus
%displayname%       - display name set by permission plugin, typically prefix + name + suffix
%deaths%            - death count of a player
%essentialsnick%    - nickname of player set by essentials (if no nickname is set, uses player's name)
```

## Bungee only
```
%server%                    - name of server where player is
%serveronline%              - amount of online players on server where the player is
%online_<servername>%       - online players on specified server
%canseeonline%              - amount of non-vanished (using PremiumVanish) online players
%canseestaffonline%         - combination of %canseeonline% and %staffonline%
%canseeonline_<servername>% - amount of non-vanished (using PremiumVanish) online players on a specified server
```

# PlaceholderAPI
PlaceholderAPI is supported and relational placeholders are supported too.\
\
TAB also offers it's own placeholders into PlaceholderAPI. This was added because it was requested ([#19](https://github.com/NEZNAMY/TAB/issues/19))\
Placeholders are in two main categories.
* `%tab_<property>%` - Showing value of player's currently displayed property
* `%tab_<property>_raw%` - Showing raw value of a currently used property of a player (without placeholders being parsed)
### Full list:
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