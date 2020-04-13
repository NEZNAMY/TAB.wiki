
This guide will explain how to solve the incompatibility with nick plugins.

* [Reason for compatibility issue](#reason-for-compatibility-issue)
* [Solution](#Solution)
* [Examples of compatible plugins](#examples-of-compatible-plugins)
* [Additional info](#Additional-info)

## Reason for compatibility issue
Nick plugins try to display modified name on 2 places:  
*Tablist*: TAB fully manages tablist names of all players and prevents any plugins from modifying it.  
*Name tag*: TAB intentionally prevents plugins from changing names of players in nametag as this would result in 2 problems:  
1. Player with modified name would not have any prefix/suffix from TAB as nametag properties are bound to player names, for which TAB uses player's real name.  
1. Player with modified name would appear on top of tablist (unsorted) because nametag properties (nametag feature handles sorting as well, as mentioned on many places) are bound to player names, for which TAB uses player's real name. This way TAB would not handle sorting for that player.  

## Solution
The solution to get around this issue is to use a placeholder from nick plugins.  
This placeholder has to be configured as `customtabname` and/or `customtagname` of groups which should use nicknames, or `_OTHER_` group for all groups.  
*Note:* `customtagname` requires [unlimtied nametag mode](https://github.com/NEZNAMY/TAB/wiki/config.yml#unlimited-nametag-prefix-suffix-mode) enabled to work.  

**Example:**
This example uses the placeholder of Essentials.  
```
Groups:
  _OTHER_:
    customtabname: '%essentialsnick%'
    customtagname: '%essentialsnick%'
```
*Note:* `%essentialsnick%` is plugin's internal placeholder that hooks into essentials. For other nick plugins you need their PlaceholderAPI placeholder.  
## Examples of compatible plugins
* [Essentials](https://www.spigotmc.org/resources/9089/) (%essentialsnick%) (Free)
* [EazyNick](https://www.spigotmc.org/resources/51398/) (%eazynick_display_name%) (Free)
* ... more ?