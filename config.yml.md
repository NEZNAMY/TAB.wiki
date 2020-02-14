# Config
***
The main configuration file to modify the main features of the plugin.

List of options: (note that some options are only available on BungeeCord, and some only on Spigot/Bukkit)
* [global-playerlist](https://github.com/NEZNAMY/TAB/wiki/config.yml#global-playerlist)
* [change-nametag-prefix-suffix](https://github.com/NEZNAMY/TAB/wiki/config.yml/#change-nametag-prefix-suffix)
* [change-tablist-prefix-suffix](https://github.com/NEZNAMY/TAB/wiki/config.yml#change-tablist-prefix-suffix)
* [enable-header-footer](https://github.com/NEZNAMY/TAB/wiki/config.yml#enable-header-footer)
* [header](https://github.com/NEZNAMY/TAB/wiki/config.yml#header)
* [footer](https://github.com/NEZNAMY/TAB/wiki/config.yml#footer)
* [tablist-objective](https://github.com/NEZNAMY/TAB/wiki/config.yml#tablist-objective)
* [tablist-objective-custom-value](https://github.com/NEZNAMY/TAB/wiki/config.yml#tablist-objective-custom-value)
* [group-sorting-priority-list](https://github.com/NEZNAMY/TAB/wiki/config.yml#group-sorting-priority-list)
* Groups
* Users:
* [belowname](https://github.com/NEZNAMY/TAB/wiki/config.yml#belowname)
* [enable-collision](https://github.com/NEZNAMY/TAB/wiki/config.yml#enable-collision)
* do-not-move-spectators
* unlimited-nametag-prefix-suffix-mode
* per-server-settings
* placeholders
* server-aliases
* rank-aliases
* disable-features-in-servers
***
## global-playerlist
**Data Type:** Boolean  
**Description:** When enabled, makes everyone see players from all servers in tablist.  
**Note:** BungeeCord only

## change-nametag-prefix-suffix
**Data Type:** Boolean  
**Description:** When enabled, will manage the prefix and suffix of players above their heads (nametag).  
**Note:** Nametags also handle player sorting. Disabling this option disables sorting as well.

## change-tablist-prefix-suffix
**Data Type:** Boolean  
**Description:** When enabled, will manage the prefix, name and suffix of players in tablist.

## enable-header-footer
**Data Type:** Boolean  
**Description:** When enabled, will manage the header and footer of the tablist.

## nametag-refresh-interval-milliseconds
**Data Type:** Integer  
**Description:** Refresh interval of the nametags in milliseconds.  

## tablist-refresh-interval-milliseconds
**Data Type:** Integer  
**Description:** Refresh interval of the tablist names in milliseconds.  

## header-footer-refresh-interval-milliseconds
**Data Type:** Integer  
**Description:** Refresh interval of the header and the footer in milliseconds.  

## header
**Data Type:** ArrayList  
**Description:** Default header for everyone who doesn't have one specifically set.

## footer
**Data Type:** ArrayList  
**Description:** Default footer for everyone who doesn't have one specifically set.

## tablist-objective
**Data Type:** Enum Constant  
**Constants:** `PING`, `NONE`, `CUSTOM`, `HEARTS`  
**Description:** The yellow number showing next to your tablist name.  
`NONE`: Disables the feature entirely.  
`HEARTS:` Displays player hearts (with values equal to their health) instead of yellow number.  
`CUSTOM:` Displays any number or numeric placeholder defined in [`tablist-objective-custom-value`](https://github.com/NEZNAMY/TAB/wiki/config.yml#tablist-objective-custom-value)  
`PING`: Shows ping of players. This is equal to setting it to `CUSTOM` and custom value to %ping%.  
**Note:** This option is bukkit only, for bungeecord check [`tablist-objective-custom-value`](https://github.com/NEZNAMY/TAB/wiki/config.yml#tablist-objective-custom-value)

## tablist-objective-custom-value
**Data Type:** String  
**Description:** If [`tablist-objective`](https://github.com/NEZNAMY/TAB/wiki/config.yml#tablist-objective) is set to `CUSTOM`, this is the value that will be used. Supports placeholders.  
**Note:** On BungeeCord, this option is called `tablist-objective-value` and setting it to empty value will disable the feature.

## group-sorting-priority-list
**Data Type:** ArrayList  
**Description:** The order of players in tablist based on their permission group. First group in the list is highest in tablist, last group lowest. The list is NOT CaSe SeNsItIvE.  
**Note:** Requires [`change-nametag-prefix-suffix`](https://github.com/NEZNAMY/TAB/wiki/config.yml/#change-nametag-prefix-suffix) enabled.  

## belowname
**Data Type:** Map  
**Description:** Scoreboard belowname display function. The format is "white number + space + any text". The numbers offers player placeholders, text doesn't (only animations).  
**Sub Options:**  
    **enabled:**  
        **Data Type:** Boolean  
        **Description:** Whether should the feature be enabled or not.  
    **refresh-interval-ticks:**  
        **Data Type:** Integer  
        **Description:** How often in ticks should the feature be refreshing placeholders  
        **Note:** On BungeeCord, this option is called `refresh-interval-milliseconds` and counts milliseconds  
    **number:**  
        **Data Type:** String  
        **Description:** The number displayed. Typically a placeholder returning numeric value (offers per-player placeholders) such as `%health%` or `%ping%`.  
    **text:**  
        **Data Type:** String  
        **Description:** The text displayed. Only offers placeholders returning the same value for all players (such as animations or `%server_<something>%` from PlaceholderAPI).  
## enable-collision  
**Data Type:** Boolean  
**Description:** Whether players should push each other or not. This features is handled by scoreboard teams (nametags), so this plugin would override any others so it's configurable here.  
**Note:** Only works for 1.9+ clients on 1.9+ servers. 