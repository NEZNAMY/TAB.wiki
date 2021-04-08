This guide will explain all the ways you can reduce plugin's CPU usage.  
The usage can be checked at any time using [**/tab cpu**](https://github.com/NEZNAMY/TAB/wiki/Commands-&-Permissions#tab-cpu) command. If the numbers appear to be higher than they should be, check this guide for various ways to optimize the plugin.  

# Content
* [#1 - Static text instead of placeholders](#1---static-text-instead-of-placeholders)  
* [#2 - Using internal placeholders instead of PlaceholderAPI's](#2---using-internal-placeholders-instead-of-placeholderapis)  
* [#3 - Placeholder refresh intervals](#3---placeholder-refresh-intervals)  
* [#4 - Remove strings](#4---remove-strings)  
* [#5 - Don't use RGB](#5---dont-use-rgb)  
* [#6 - unregister-before-register option](#6---unregister-before-register-option)  
* [#7 - Disable anti-override](#7---disable-anti-override)  

## #1 - Static text instead of placeholders
**Impact level: Medium**
```
Groups:
  _OTHER_:
    tabprefix: "%vault_prefix%"
    tagprefix: "%vault_prefix%"
```
Genius idea, isn't it ? It's not that simple.  
Using placeholders on places where static text would work results in more unnecessary usage. This includes, but is not limited to:  
* Keeping list of placeholders and parsing them  
* hooking into placeholderapi which detects placeholders again, calls appropriate expansion which goes through it's placeholders list and then eventually hooks into another plugin  
* coloring text (as placeholders may return &)  
* performing final String operations  
* removing character sequences as defined in [remove-strings](https://github.com/NEZNAMY/TAB/wiki/config.yml#placeholdersremove-strings)

None of this is needed when static text is used as prefix, such as `tabprefix: "&2&lOwner &r`.  

## #2 - Using internal placeholders instead of PlaceholderAPI's  
**Impact level: High**  

PlaceholderAPI is made to be easy to use by both plugins hooking into it and creating placeholders for it. This is good for users, but performance-wise it can be better. It doesn't have a way to remember which text has which placeholders, therefore each time the API method is used, it has to detect all used placeholders, call expansions which go through their placeholders, which is a lot of extra code.  

Text such as header has set placeholders, which don't change randomly. Because of that, we can detect which placeholders exactly are used there, save them and directly call in the refresh loop. This is exactly what plugin's internal placeholders do. This allows level of optimization PlaceholderAPI cannot reach without entirely recoding it's system.  

TAB has a lot of important placeholders already included. Make sure to use plugin's internal ones if possible for maximum performance. For example if you are using `%vault_prefix%`, replace it with plugin's `%vault-prefix%`. All plugin's placeholders can be found at [Placeholders](https://github.com/NEZNAMY/TAB/wiki/Placeholders) page.

## #3 - Placeholder refresh intervals
**Impact level: Very High**  
  
Some placeholders take a long time to process and result in high cpu usage. However, this can be optimized by configuring refresh interval of placeholders.  
  
This only works for PlaceholderAPI placeholders, internal ones have an interval hardcoded already with values I found the most optimal.  

To begin, find this part in your config  
```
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
Refresh interval is in milliseconds.  

**Placeholders are separated into 3 categories:**  

**#1 - Server placeholders**: Placeholders that return the same output for all players such as %server_tps%. These aren't just placeholders from the server expansion, many expansions offer both server and player placeholders.  
Placeholders put into this category will use `<amount of online players>` times less CPU than if put into `player` category.  

**#2 - Player placeholders**: Placeholders that (may) return different output each player, for example %vault_prefix% - every player can have a different prefix.  

**#3 - Relational placeholders**: Placeholder that (may) return different value for each player duo. Typically all placeholders that start with `%rel_`.  
  
`default-refresh-interval` is refresh interval for all unlisted PlaceholderAPI placeholders. They are automatically treated as `player` placeholders, except those starting with `%rel_`, which are put into `relational`.  
  
When using a placeholder you should know whether it's server or player placeholder. If you don't, put it to `player` category.  

**Warning!** Some placeholders return the same for all values and could be put into `server` category, however they contain a pointless null check for player argument which will prevent them from working. In that case you will need to put them into `player` category. Contacting expansion's author about this is recommended.

## #4 - Remove strings
**Impact level: Low**  
The config.yml option [remove-strings](https://github.com/NEZNAMY/TAB/wiki/config.yml#placeholdersremove-strings). Every value is an additional check.  
Remove those which you do not use. For empty list use `  remove-strings: []`.  

## #5 - Don't use RGB
**Impact level: Very High**  
Though RGB colors look good, they require the text to be split into several components with `color` field used instead of the whole text pasted into the `text` field. This is a complicated process that takes quite some time.  
**Comparison example:** When testing this in header/footer, RGB presence caused the feature to use **5x** more CPU than without RGB colors (0.7% vs 3.5% with 10 online players and many fast animations).  

## #6 - unregister-before-register option
A hidden config option enabled by default that attempts to bypass a bungeecord bug kicking players with "Team already exists in this scoreboard" message by sending unregister packets before every register packet. This results in an error in the client, but much better than getting kicked from bungeecord.  
  
If you have TAB installed on a bukkit server which is NOT under a bungeecord network, you can disable this by adding `unregister-before-register: false` into your config.yml. Now the plugin won't be sending additional unnecessary packets resulting in better performance and no more errors in the client.  

## #7 - Disable anti-override
**Note:** You need a [pre-release](https://github.com/NEZNAMY/TAB/releases) for this.  

By default, TAB prevents other plugins from overriding it. This is because many server owners are not competent enough to configure their plugins correctly, such as disabling CMI collision handling which breaks nametags or CMI header/footer. This obviously causes higher CPU usage. TAB logs all override attemps into [anti-override.log](https://github.com/NEZNAMY/TAB/wiki/Action-logging#anti-overridelog) file. If you didn't get the file, it looks like you configured your plugins correctly. In that case, you can disable anti-override in TAB.  

To disable this function, find this section in your config:
```
anti-override:
  scoreboard-teams: true
  scoreboard-objectives: true
  tablist-names: true
  header-footer: true
  usernames: true
```
and disable parts you don't need.