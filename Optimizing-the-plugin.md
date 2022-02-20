This guide will explain all the ways you can reduce plugin's CPU usage.  
The usage can be checked at any time using [**/tab cpu**](https://github.com/NEZNAMY/TAB/wiki/Commands-&-Permissions#tab-cpu) command. If the numbers appear to be higher than they should be, check this guide for various ways to optimize the plugin.  

# Content
* [#1 - Static text instead of placeholders](#1---static-text-instead-of-placeholders)  
* [#2 - Placeholder refresh intervals](#2---placeholder-refresh-intervals)  
* [#3 - Don't use RGB](#3---dont-use-rgb)  
* [#4 - unregister-before-register option](#4---unregister-before-register-option)  
* [#5 - Disable anti-override](#5---disable-anti-override)  
* [#6 - Disabling ByteBuf deserialization (BungeeCord only)](#6---disabling-bytebuf-deserialization-bungeecord-only)

## #1 - Static text instead of placeholders
Static text doesn't need to be refreshed periorically, resulting in better performance. Some placeholders can be replaced with static text, such as placeholder for max player counts, since that value doesn't change at runtime. Another option is to configure prefixes per-group in config instead of using placeholders to take those values from permission plugin.

## #2 - Placeholder refresh intervals
Some placeholders take a long time to process and result in high cpu usage. However, this can be optimized by configuring refresh interval of placeholders.  
  
This only works for PlaceholderAPI placeholders, internal ones have an interval hardcoded already with values I found the most optimal.  

To begin, find this part in your config  
```yml
placeholderapi-refresh-intervals:
  default-refresh-interval: 100
  server:
    "%server_uptime%": 1000
    "%server_tps_1_colored%": 1000
  player:
    "%player_health%": 200
    "%player_ping%": 1000
    "%vault_prefix%": 1000
  relational:
    "%rel_factionsuuid_relation_color%": 500
```
Refresh interval is in milliseconds. It must be divisible by 50, which is refresh interval of the repeating task refreshing placeholders.  

**Placeholders are separated into 3 categories:**  

**#1 - Server placeholders**: Placeholders that return the same output for all players such as %server_tps%. These aren't just placeholders from the server expansion, many expansions offer both server and player placeholders.  
Placeholders put into this category will use `<amount of online players>` times less CPU than if put into `player` category.  
**Warning: If TAB is on bungeecord, this section does not apply for placeholderapi placeholders anymore, because players are on different servers with different values of placeholders such as TPS. Use player category for bungee installation.**  

**#2 - Player placeholders**: Placeholders that (may) return different output each player, for example %vault_prefix% - every player can have a different prefix.  

**#3 - Relational placeholders**: Placeholder that (may) return different value for each player duo. Typically all placeholders that start with `%rel_`.  
  
`default-refresh-interval` is refresh interval for all unlisted PlaceholderAPI placeholders. They are automatically treated as `player` placeholders, except those starting with `%rel_`, which are put into `relational`.  
  
When using a placeholder you should know whether it's server or player placeholder. If you don't, put it to `player` category.  

**Warning!** Some placeholders return the same value for all players and could be put into `server` category, however they contain a null check for player argument copypasted from placeholderapi's tutorial which will prevent them from working. In that case you will need to put them into `player` category. Contacting expansion's author about this is recommended.

## #3 - Don't use RGB
Though RGB colors look good, they require the text to be split into several components with `color` field used instead of the whole text pasted into the `text` field. This is a complicated process that takes quite some time. Sticking to legacy colors results in better performance.  

## #4 - unregister-before-register option
A hidden config option enabled by default that attempts to bypass a bungeecord bug kicking players with "Team already exists in this scoreboard" message by sending unregister packets before every register packet. This results in an error in the client, but much better than getting kicked from bungeecord.  
  
If you have TAB installed on a bukkit server which is NOT under a bungeecord network, you can disable this by adding `unregister-before-register: false` into your config.yml. Now the plugin won't be sending additional unnecessary packets resulting in better performance and no more errors in the client.  

## #5 - Disable anti-override
By default, TAB prevents other plugins from overriding it. This is because many server owners are not competent enough to configure their plugins correctly, such as disabling CMI collision handling which breaks nametags or even disabling team handling in paper. This obviously causes higher CPU usage. TAB logs all override attemps into [anti-override.log](https://github.com/NEZNAMY/TAB/wiki/Action-logging#anti-overridelog) file. If you didn't get the file, it looks like you configured your plugins correctly. In that case, you can disable anti-override in TAB.  

```
tablist-name-formatting:
  anti-override: false

scoreboard-teams:
  anti-override: false
```

## #6 - Disabling ByteBuf deserialization (BungeeCord only)
In order for anti-override to work properly, some packets must be manually deserialized due to BungeeCord not doing it. If you don't need it, you can disable those functions, which will also disable the deserialization completely. To do so, disable:  
```
scoreboard-teams:
  anti-override: false

scoreboard:
  respect-other-plugins: false
```