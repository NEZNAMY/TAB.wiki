# Advanced config  

Advanced options for advanced users, they are separated to prevent newbies from accidentally enabling them not knowing what they are doing and then complaining plugin doesn't work (it happens anyway, but much less).  
  
List of options:  
* [per-world-playerlist](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#per-world-playerlist)
* [allow-pwp-bypass-permission](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#allow-pwp-bypass-permission)
* [ignore-pwp-in-worlds](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#ignore-pwp-in-worlds)
* [sort-players-by-permissions](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#sort-players-by-permissions)
* [fix-pet-names](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#fix-pet-names)
* [use-primary-group](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#use-primary-group)
* [primary-group-finding-list](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#primary-group-finding-list)
* [bukkit-bridge-mode](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#bukkit-bridge-mode)
* [assign-groups-by-permissions](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#assign-groups-by-permissions)

## per-world-playerlist
**data type: Boolean**  
**Description:** When enabled, makes everyone only see players in the same world in tablist.  

## allow-pwp-bypass-permission
**data type: Boolean**  
**Description:** Allows players with `tab.bypass` permission to see everyone in the tablist despite [`per-world-playerlist`](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#per-world-playerlist) enabled.

## ignore-pwp-in-worlds
**data type: ArrayList**  
**Description:** Players in these worlds will see all players in tablist despite [`per-world-playerlist`](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#per-world-playerlist) enabled.

## sort-players-by-permissions
**data type: Boolean**  
**Description:** If enabled, players will be sorted by permissions. Order is taken from config.yml option `group-sorting-priority-list` and permission node is `tab.sort.<group>`

## fix-pet-names
**data type: Boolean**  
**Description:** If enabled, makes tamed animals (cats, dogs..) no longer copy nametag options from their owner. This typically includes getting owner's name tag prefix or name being completely invisible when unlimited nametag mode is enabled.  
**Note:** Players will need to reconnect to see the change as making it update live would be extremely complicated and not worth doing.

## use-primary-group
**data type: Boolean**  
**Description:** If enabled, plugin will ask permission plugin for primary group only and used that one. If disabled, it will ask for all groups and pick one of them as primary based on [`primary-group-finding-list`](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#primary-group-finding-list)

## primary-group-finding-list
**data type: ArrayList**  
**Description:** If [`use-primary-group`](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#use-primary-group) is enabled, this list is used to find primary group of players based on the order groups are put into it.

## bukkit-bridge-mode
**data type: Boolean**  
**Description:** Turs the entire plugin into a plugin messaging bridge to allow PlaceholderAPI to work on bungeecord.  
**Note:** This option will be added in TAB v2.7.0

## assign-groups-by-permissions
**data type: Boolean**  
**Description:** Makes plugin assign players into groups based on `tab.group.<group name>` permission. List of permissions to look for is taken from [`primary-group-finding-list`](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#primary-group-finding-list) in the same order.  
**Note 1:** This option completely overrides [`use-primary-group`](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#use-primary-group) option  
**Note 2:** This option will be added in TAB v2.7.0