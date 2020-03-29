# Advanced Configuration

Advanced options for advanced users, they are separated to prevent newbies from accidentally enabling them not knowing what they are doing and then complaining plugin doesn't work (it happens anyway, but much less).  
  
List of options:  
* [per-world-playerlist](#per-world-playerlist)  
      [enabled](#per-world-playerlistenabled)  
      [allow-bypass-permission](#per-world-playerlistallow-bypass-permission)  
      [ignore-effect-in-worlds](#per-world-playerlistignore-effect-in-worlds)  
      [shared-playerlist-world-groups](#per-world-playerlistshared-playerlist-world-groups)  
* [allow-pwp-bypass-permission](#allow-pwp-bypass-permission)
* [ignore-pwp-in-worlds](#ignore-pwp-in-worlds)
* [sort-players-by-permissions](#sort-players-by-permissions)
* [fix-pet-names](#fix-pet-names)
* [use-primary-group](#use-primary-group)
* [primary-group-finding-list](#primary-group-finding-list)
* [bukkit-bridge-mode](#bukkit-bridge-mode)
* [assign-groups-by-permissions](#assign-groups-by-permissions)

## per-world-playerlist  
**Data Type:** Map  
**Description:** When enabled, makes everyone only see players in the same world in tablist.  

## per-world-playerlist.enabled  
**Data Type:** Boolean  
**Description:** Whether the feature should be enabled or not.   

## per-world-playerlist.allow-bypass-permission  
**Data Type:** Boolean  
**Description:** Allows players with `tab.bypass` permission to see everyone in the tablist despite [`per-world-playerlist`](#per-world-playerlist) enabled.

## per-world-playerlist.ignore-effect-in-worlds  
**Data Type:** ArrayList  
**Description:** Players in these worlds will see all players in tablist despite [`per-world-playerlist`](#per-world-playerlist) enabled.

## per-world-playerlist.shared-playerlist-world-groups  
**Data Type:** Map  
**Description:** Map<Name of group, List of worlds to share playerlist>. Worlds in the same group will share playerlist. Worlds not used in any group will not share playerlist with any world. Group names can be any (but cannot be same).  

## sort-players-by-permissions
**Data Type:** Boolean  
**Description:** If enabled, players will be sorted by permissions. Order is taken from config.yml option [`group-sorting-priority-list`](https://github.com/NEZNAMY/TAB/wiki/config.yml#group-sorting-priority-list) and permission node is `tab.sort.<group>`  
**Note:** OP = all permissions, make sure you negate permissions to OP users.

## fix-pet-names
**Data Type:** Boolean  
**Description:** If enabled, makes tamed animals (cats, dogs..) no longer copy nametag options from their owner. This typically includes getting owner's name tag prefix or name being completely invisible when unlimited nametag mode is enabled.  
**Note:** Players will need to reconnect to see the change as making it update live would be extremely complicated and not worth doing.

## use-primary-group
**Data Type:** Boolean  
**Description:** If enabled, plugin will ask permission plugin for primary group only and used that one. If disabled, it will ask for all groups and pick one of them as primary based on [`primary-group-finding-list`](#primary-group-finding-list)

## primary-group-finding-list
**Data Type:** ArrayList  
**Description:** If [`use-primary-group`](#use-primary-group) is enabled, this list is used to find primary group of players based on the order groups are put into it.

## bukkit-bridge-mode
**Data Type:** Boolean  
**Description:** Turns the entire plugin into a plugin messaging bridge to allow PlaceholderAPI to work on bungeecord. No longer manages anything, tablist, prefixes etc. Only listens for PlaceholderAPI requests from bungeecord to allow support.  
**Note:** This option will be added in TAB v2.7.0

## assign-groups-by-permissions
**Data Type:** Boolean  
**Description:** Makes plugin assign players into groups based on `tab.group.<group name>` permission. List of permissions to look for is taken from [`primary-group-finding-list`](#primary-group-finding-list) in the same order.  
**Note 1:** This option completely overrides [`use-primary-group`](#use-primary-group) option  
**Note 2:** This option will be added in TAB v2.7.0