This guide will explain all ways you can reduce plugin's CPU usage while not affecting output.  
The usage can be checked at any time using [**/tab cpu**](https://github.com/NEZNAMY/TAB/wiki/Commands-&-Permissions#tab-cpu) command. If the numbers appear to be higher than they should be, check this guide for various ways to optimize the plugin.  

# Content
* [#1 - Refresh intervals](#1---refresh-intervals)  
* [#2 - Static text instead of placeholders](#2---static-text-instead-of-placeholders)  
* [#3 - Using internal placeholders instead of PlaceholderAPI's](#3---using-internal-placeholders-instead-of-placeholderapis)
* [#4 - Placeholder refresh cooldowns](#4---placeholder-refresh-cooldowns)
* [#5 - Remove strings](#5---remove-strings)

## #1 - Refresh intervals  
**Impact level: Very high**  

Resource usage is based on two things: What the code does and how often. This is the "how often" part.  
Lower refresh rates will result in refresh checks running more often, therefore using more CPU. If you are using animations, refresh rate of a feature shouldn't be lower than refresh of fastest animation as it's a waste. For example, if you are using an animation with refresh 500ms, there's no need to make refresh of a feature 50 or 100ms, just make it 500. If you are not using any animations, refresh rates can go up to several seconds and even more.  

## #2 - Static text instead of placeholders
**Impact level: Low**
```
Groups:
  _OTHER_:
    tabprefix: "%vault_prefix%"
    tagprefix: "%vault_prefix%"
```
Genius idea, isn't it ? Not that much.  
Using placeholders on places where static text would work results in more unnecessary usage. This includes, but is not limited to:  
* Keeping list of placeholders and parsing them  
* hooking into placeholderapi which detects placeholders again, calls appropriate expansion which goes through it's placeholders list and then eventually hooks into another plugin  
* coloring text (as placeholders may return &)  
* performing final String operations  
* removing character sequences as defined in [remove-strings](https://github.com/NEZNAMY/TAB/wiki/config.yml#placeholdersremove-strings)

None of this is needed when static text is used as prefix, such as `tabprefix: "&2&lOwner &r`.  
[Soon - example of usage difference]  

## #3 - Using internal placeholders instead of PlaceholderAPI's  
**Impact level: Medium**  

PlaceholderAPI is made to be easy to use by both plugins hooking into it and creating placeholders for it. This is good for users, but performance-wise it can be better. It doesn't have a way to remember which text has which placeholders, therefore each time the API method is used, it has to detect all used placeholders, call expansions which go through their placeholders, which is a lot of extra code.  

Text such as header has set placeholders, which don't change randomly. Because of that, we can detect which placeholders exactly are used there, save them and directly call in the refresh loop. This is exactly what plugin's internal placeholders do. This allows level of optimization PlaceholderAPI cannot reach without entirely recoding it's system.  

TAB has a lot of important placeholders already included. Make sure to use plugin's internal ones if possible for maximum performance. For example if you are using `%vault_prefix%`, replace it with plugin's `%vault-prefix%`. All plugin's placeholders can be found at [Placeholders](https://github.com/NEZNAMY/TAB/wiki/Placeholders) page.

## #4 - Placeholder refresh cooldowns
**Impact level: Very High**  
Some placeholders take a long time to process and result in high cpu usage. However, this can be optimized by adding a refresh cooldown to placeholders. If a placeholder is about to be refreshed more often than cooldown says, last known value is displayed.  

To begin, add this section to your config.yml:
```
papi-placeholder-cooldowns:
  player:
    "%player_health%": 200
    "%player_ping%": 1000
  server:
    "%server_uptime%": 1000
    "%server_tps%": 1000
```
This is an example of setting refresh **cooldown** (not interval!) of placeholders. The number is cooldown in **milliseconds**.  
**Placeholders are separated into two categories for maximum performance:**  

**#1 - Server placeholders**: Placeholders that return the same output for all players such as %server_tps%. These aren't just placeholders from the server expansion, majority of expansions have both server and player placeholders.  

**#2 - Player placeholders**: Placeholder that return different output for players, for example %vault_prefix% - every player can have a different prefix.  
When using a placeholder you should know whether it's server or player placeholder.  

**If marked incorrectly:**  
**Putting a server placeholder into player placeholders** will result in the optimization not being as efficient as it can be. For example, with a server placeholder with cooldown 1000ms and 50 players online, marking it as server will result in all players sharing the cooldown and placeholder only being called once per 1000ms. Marking the placeholder as player one will result in every player having own cooldown, which would result in up to 50 refreshes per second.  
**Putting a player placeholder into server placeholders** will result in 2 main possibilites: 
- The placeholder not working at all and showing empty value
- The placeholder throwing an error

## #5 - Remove strings
**Impact level: Low**  
The config.yml option [remove-strings](https://github.com/NEZNAMY/TAB/wiki/config.yml#placeholdersremove-strings). Every value is an additional check.  
Remove those which you do not use. For empty list use `[]`.  