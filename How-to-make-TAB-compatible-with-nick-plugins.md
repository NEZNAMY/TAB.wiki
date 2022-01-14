
This guide will explain how to solve the incompatibility with nick plugins.

# Content
* [Reason for compatibility issue](#reason-for-compatibility-issue)
* [Solution](#Solution)
  * [Making nicknames appear correctly](#making-nicknames-appear-correctly)  
  * [Making players sorted based on user they are nicked as](#making-players-sorted-based-on-user-they-are-nicked-as)  
* [Examples of nick plugins](#examples-of-nick-plugins)

# Reason for compatibility issue
Nick plugins try to display modified name on 2 places:  
**Tablist**: TAB fully manages tablist names of all players and prevents any plugins from modifying it.  
**Name tag**: TAB intentionally prevents plugins from changing names of players in nametag as this would result in 2 problems:  
1. Player with modified name would not have any prefix/suffix from TAB as nametag properties are bound to player names, for which TAB uses player's real name.  
1. Player with modified name would appear on top of tablist (unsorted) because nametag properties (nametag feature handles sorting as well, as mentioned on many places) are bound to player names, for which TAB uses player's real name. This way TAB would not handle sorting for that player.  

# Solution
## Making nicknames appear correctly
The solution to get around this issue is to use a placeholder from nick plugins.  
This placeholder has to be configured as `customtabname` and/or `customtagname` of groups which should use nicknames, or `_DEFAULT_` group for all groups.  
**Note:** `customtagname` requires [unlimited nametag mode](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-nametag-mode) enabled to work.  

**Example:**
This example uses the Essentials placeholder `%essentials_nickname%` from PlaceholderAPI, don't forget to get the PAPI expansion.  
```
Groups:
  _DEFAULT_:
    customtabname: '%essentials_nickname%'
    customtagname: '%essentials_nickname%'
```
This can also be done via commands by running  
  
If you want to add a prefix before your nickname (like Essentials does in the chat with `~`), check [this](https://github.com/NEZNAMY/TAB/wiki/Mini-guides-collection#adding-nickname-prefix).

# Examples of nick plugins
Here are a few PlaceholderAPI placeholders from the most commonly used nickname plugins. For other check their documentation or [PlaceholderAPI list](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders).  
Essentials: `%essentials_nickname%`  
EazyNick: `%eazynick_display_name%`  
CMI: `%cmi_user_nickname%`  
This is not a final list. All plugins with placeholders are supported.

# Making players sorted based on user they are nicked as
To make this work, you need your nick plugin to change permission group of the player in your permission plugin. If this is not an option (such as losing permissions because of it), you have another option.  
Make your nick plugin **add** a permission group to the player (such as group default when nicking as a normal player) and use Method 2 from [How to assign players into groups](https://github.com/NEZNAMY/TAB/wiki/How-to-assign-players-into-groups), but instead of the expected way or configuring the list, revert it.  
When you for example put `default` above `owner` and you have both (got `default` from nick plugin), TAB will choose and sort you as `default`.  
**Warning:** This will only work if your players only have 1 group at a time. If the owner/admin/whatever already have default group, this will not work for you as it will break base sorting and group assignment will be completely broken.