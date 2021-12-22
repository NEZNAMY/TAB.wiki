# THIS WIKI PAGE HAS NOT BEEN UPDATED FOR TAB 3.0 YET

The main configuration file to modify the main features of the plugin.

# Content
* [header-footer](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Header-&-Footer)
* [tablist-name-formatting](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Tablist-name-formatting)
   * [align-tabsuffix-on-the-right](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Aligned-Tabsuffix)
* [scoreboard-teams](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Nametags)
   * [sorting-types](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Sorting-players-in-tablist)
   * [unlimited-nametag-mode **(BUKKIT ONLY)**](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-nametag-mode)
* [yellow-number-in-tablist](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Yellow-number)
* [global-playerlist **(PROXY ONLY)**](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Global-playerlist)
* [belowname-objective](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Belowname)
* [prevent-spectator-effect](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Spectator-fix)
* [bossbar](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Bossbar)
* [per-world-playerlist **(BUKKIT ONLY)**](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Per-world-playerlist)
* [scoreboard](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Scoreboard)
* ping-spoof
* [fix-pet-names **(BUKKIT ONLY)**](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Pet-name-fix)
* placeholders
* [placeholders-output-replacements](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Placeholder-output-replacements)
* [conditions](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Conditional-placeholders)
* [placeholderapi-refresh-intervals](https://github.com/NEZNAMY/TAB/wiki/Optimizing-the-plugin#2---placeholder-refresh-intervals)
* [assign-groups-by-permissions & primary-group-finding-list](https://github.com/NEZNAMY/TAB/wiki/How-to-assign-players-into-groups)
* debug
* mysql
* use-bukkit-permissions-manager **(PROXY ONLY)**

# Content  
* [change-nametag-prefix-suffix](#change-nametag-prefix-suffix)
* [change-tablist-prefix-suffix](#change-tablist-prefix-suffix)
* [enable-header-footer](#enable-header-footer-header-footer)
* [header](#enable-header-footer-header-footer)
* [footer](#enable-header-footer-header-footer)
* [yellow-number-in-tablist](#yellow-number-in-tablist)
* [group-sorting-priority-list](#group-sorting-priority-list)
* Groups
* Users
* [classic-vanilla-belowname](#classic-vanilla-belowname)
* [revert-collision-rule-in-worlds](#revert-collision-rule-in-worlds)
* [do-not-move-spectators](#do-not-move-spectators-allow-spectator-bypass-permission)
* [allow-spectator-bypass-permission](#do-not-move-spectators-allow-spectator-bypass-permission)
* [per-world-settings](#per-world-settings)
* [placeholders](#placeholders)  
      [afk-yes](#placeholdersafk-yes)  
      [afk-no](#placeholdersafk-no)  
      [date-format](#placeholdersdate-format)  
      [time-format](#placeholderstime-format)  
      [time-offset](#placeholderstime-offset)  
      [remove-strings](#placeholdersremove-strings)  
* [rank-aliases](#rank-aliases)
* [disable-features-in-worlds](#disable-features-in-worlds)  
* [sort-players-by-permissions](#sort-players-by-permissions)
* [use-primary-group](#use-primary-group)
* [primary-group-finding-list](#primary-group-finding-list)
* [assign-groups-by-permissions](#assign-groups-by-permissions)
* [invisible-nametags](#invisible-nametags)

**Bukkit only:**
* [per-world-playerlist](#per-world-playerlist)  
* [fix-pet-names](#fix-pet-names)
* [unlimited-nametag-prefix-suffix-mode](#unlimited-nametag-prefix-suffix-mode)  

**BungeeCord only:**
* [global-playerlist](#global-playerlist)  

**Hidden config options**  
These are not in config by default to not confuse people, they are only used by the person who requested them at the moment anyway. They need to be added manually into config.

List:
* [unregister-before-register](#unregister-before-register)
* [remove-ghost-players](#remove-ghost-players)
* [unlimited-nametag-prefix-suffix-mode.always-visible](#unlimited-nametag-prefix-suffix-modealways-visible)
* [debug](#debug)
* [multi-world-separator](#multi-world-separator)
* [essentials-nickname-prefix](#essentials-nickname-prefix)
* [rgb-support](#rgb-support)
***


### change-nametag-prefix-suffix
**Data Type:** Boolean  
**Description:** When enabled, will manage the prefix and suffix of players above their heads (nametag).  
**Note 1:** Nametags also handle player sorting. Disabling this option disables sorting as well. More info at [Behind the scenes: Why nametags affect sorting and glow color](https://github.com/NEZNAMY/TAB/wiki/Behind-the-scenes:-Why-nametags-affect-sorting-and-glow-color).  
**Note 2:** If [change-tablist-prefix-suffix](#change-tablist-prefix-suffix) is disabled, this feature will display prefixes in tablist as well (mojang coded the feature this way). This fact is used on <1.8 as tablist names there are limited to 16 characters total including name, but using this feature will allow up to 48.

### change-tablist-prefix-suffix
**Data Type:** Boolean  
**Description:** When enabled, will manage the prefix, name and suffix of players in tablist.  
**Note:** When disabling this feature, nametag prefix/suffix is used in tablist instead. This is a minecraft mechanic. If you don't want any prefixes in tablist, keep the feature enabled but don't set any prefixes. Disabling this option is only useful to allow other plugins to use the feature.

### enable-header-footer; header; footer
Explained at [Feature guide: Header/Footer](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Header-&-Footer)

### yellow-number-in-tablist
Explained at [Feature guide: Yellow number](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Yellow-number)

### group-sorting-priority-list
Explained at [Feature guide: Sorting players in tablist](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Sorting-players-in-tablist)

### classic-vanilla-belowname  
Explained at [Feature guide: Belowname](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Belowname)  

### enable-collision  
**Data Type:** Boolean  
**Description:** Whether players should push each other or not. This features is handled by scoreboard teams (nametags), so this plugin would override any others so it's configurable here.  
**Note:** Only works for 1.9+ clients on 1.9+ servers.  

### revert-collision-rule-in-worlds  
**Data Type:** ArrayList  
**Description:** List of worlds where the collision rule will be opposite than set in [enable-collision](#enable-collision).  

### do-not-move-spectators; allow-spectator-bypass-permission  
Explained at [Feature guide: Spectator fix](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Spectator-fix)  
  
### per-world-settings  
**Data Type:** Map  
**Description:** Settings in specific worlds. Supports multiple worlds to be configured at the same time using `-` such as `world1-world2`. Both of these worlds will share these settings.

### placeholders  
**Data Type:** Map  
**Description:** Configuring output of some of plugin's internal placeholders.  

### placeholders.afk-yes  
**Data Type:** String  
**Description:** Output of %afk% if one of the supported AFK plugins says the player is AFK.  

### placeholders.afk-no  
**Data Type:** String  
**Description:** Output of %afk% if player is not AFK.

### placeholders.date-format  
**Data Type:** String  
**Description:** Format of %date% placeholder. All options can be found at https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html.  

### placeholders.time-format  
**Data Type:** String  
**Description:** Format of %time% placeholder. All options can be found at https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html.  

### placeholders.time-offset  
**Data Type:** Double  
**Description:** Offset used for %time% placeholder in case it is not accurate for any reason (such as server being located elsewhere, your machine is not given correct time etc). The number is amount of hours to be changed. `-1` will result in time showing 1 hour less than without offset, `1` will result in 1 hour more than with no offset. Accepts decimal numbers too.  

### placeholders.remove-strings  
**Data Type:** ArrayList  
**Description:** List of strings to be removed from everywhere. This can typically be empty brackets in case you are using a placeholder which returned empty value (such as a clan, faction ..) to not have empty brackets. Don't forget this must also contain color codes from your configuration, such as when using `&8[&e%your_placeholder%&8]`, your remove-string should be `&8[&e&8]`.

### rank-aliases  
**Data Type:** Map  
**Description:** Better output of `%rank%` depending on user's permission group. If user's group is not in the list, `_OTHER_` is used. Group names are NOT case sensitive.  

### disable-features-in-worlds  
Explained at [Disabling certain features in worlds / servers](https://github.com/NEZNAMY/TAB/wiki/Disabling-features-in-worlds-%7C-servers)

### sort-players-by-permissions
**Data Type:** Boolean  
**Description:** If enabled, players will be sorted by permissions. Order is taken from [`group-sorting-priority-list`](#group-sorting-priority-list) and permission node is `tab.sort.<group>`  
**Note:** OP = all permissions, make sure you negate permissions to OP users.

### use-primary-group
**Data Type:** Boolean  
**Description:** If enabled, plugin will ask permission plugin for primary group only and used that one. If disabled, it will ask for all groups and pick one of them as primary based on [`primary-group-finding-list`](#primary-group-finding-list)

### primary-group-finding-list
**Data Type:** ArrayList  
**Description:** If [`use-primary-group`](#use-primary-group) is disabled, this list is used to find primary group of players based on the order groups are put into it.

### assign-groups-by-permissions
**Data Type:** Boolean  
**Description:** Makes plugin assign players into groups based on `tab.group.<group name>` permission. List of permissions to look for is taken from [`primary-group-finding-list`](#primary-group-finding-list) in the same order.  
**Note 1:** This option completely overrides [`use-primary-group`](#use-primary-group) option  

### invisible-nametags  
**Data Type:** Boolean  
**Description:** When enabled, everyone will have invisible nametag all the time.  
**Note:** Doesn't work if the Unlimited Nametag Mode is enabled, disable it if you want to use this option. It wouldn't change anything ingame anyway.  

# Bukkit only options


### per-world-playerlist  
Explained at [Feature guide: Per world playerlist](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Per-world-playerlist)  

### fix-pet-names
Explained at [Feature guide: Pet name fix](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Pet-name-fix)
  
### unlimited-nametag-prefix-suffix-mode  
Explained at [Feature guide: Unlimited nametag mode](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-nametag-mode)

# BungeeCord only options

### global-playerlist
Explained at [Feature guide: Global playerlist](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Global-playerlist)

# Hidden config options

### unregister-before-register  
**Data Type:** Boolean  
**Default value:** `unregister-before-register: true`  
**Description:** Send unregister team packet before sending register packet to avoid the critical bungeecord bug kicking all players. Despite performing this action the kick sometimes happens anyway, which proves it must be a bug. This action causes errors in client (visible when enabling client console) as it's trying to unregister non-existing teams. Disabling it will result in no more client errors, but a high chance for massive kicking from bungeecord if plugin is installed on bukkit.  

### remove-ghost-players  
**Data Type:** Boolean  
**Default value:** `remove-ghost-players: false`  
**Description:** When enabled, plugin will send an additional packet to remove players who leave the server from tablist for other players. People experiencing this issue confirmed it's not TAB's fault, but here's a solution anyway.  

### unlimited-nametag-prefix-suffix-mode.always-visible  
**Data Type:** Boolean  
**Default value:**  
`unlimited-nametag-prefix-suffix-mode:`  
`  always-visible: false`  
**Description:** When enabled, all armor stands of all players will always be visible despite using invisibility potion, going into vanish and similar.  

### debug  
**Data Type:** Boolean  
**Default value:** `debug: false`  
**Description:** Unlocks a few bonus console messages. They change a lot, so no promises.   

### multi-world-separator  
**Data Type:** String  
**Default value:** `multi-world-separator: "-"`  
**Description:** The character to separate multiple worlds in per-world-settings.   

### essentials-nickname-prefix  
**Data Type:** String  
**Default value:** Empty (`essentials-nickname-prefix: ""`)  
**Description:** Prefix to add to player's name into %essentialsnick% when player is nicked using essentials. Can be set to `~` for example as essentials' default.  

### rgb-support  
**Data Type:** Boolean  
**Default value:** `rgb-support: true`  
**Description:** If disabled, TAB will no longer support RGB color codes and keeps them in raw format.  