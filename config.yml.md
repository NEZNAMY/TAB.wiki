# Configuration [IN PROGRESS]
***
The main configuration file to modify the main features of the plugin.

List of options: (note that some options are only available on BungeeCord, and some only on Spigot/Bukkit)
* [global-playerlist](#global-playerlist)
* [change-nametag-prefix-suffix](#change-nametag-prefix-suffix)
* [change-tablist-prefix-suffix](#change-tablist-prefix-suffix)
* [enable-header-footer](#enable-header-footer)
* [nametag-refresh-interval-milliseconds](#nametag-refresh-interval-milliseconds)
* [tablist-refresh-interval-milliseconds](#tablist-refresh-interval-milliseconds)
* [header-footer-refresh-interval-milliseconds](#header-footer-refresh-interval-milliseconds)
* [header](#header)
* [footer](#footer)
* [tablist-objective](#tablist-objective)
* [tablist-objective-custom-value](#tablist-objective-custom-value)
* [group-sorting-priority-list](#group-sorting-priority-list)
* Groups
* Users
* [belowname](#belowname)  
      [enabled](#belowname.enabled)  
      [refresh-interval-milliseconds](#belowname.refresh-interval-milliseconds)  
      [number](#belowname.number)  
      [text](#belowname.text)  
* [enable-collision](#enable-collision)
* [do-not-move-spectators](#do-not-move-spectators)
* [unlimited-nametag-prefix-suffix-mode](#unlimited-nametag-prefix-suffix-mode)  
      [enabled](#unlimited-nametag-prefix-suffix-mode.enabled)  
      [modify-npc-names](#unlimited-nametag-prefix-suffix-mode.modify-npc-names)  
* per-world-settings
* placeholders
* rank-aliases
* disable-features-in-worlds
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
`CUSTOM:` Displays any number or numeric placeholder defined in [`tablist-objective-custom-value`](#tablist-objective-custom-value)  
`PING`: Shows ping of players. This is equal to setting it to `CUSTOM` and custom value to %ping%.  
**Note:** This option is bukkit only, for bungeecord check [`tablist-objective-custom-value`](#tablist-objective-custom-value)

## tablist-objective-custom-value
**Data Type:** String  
**Description:** If [`tablist-objective`](#tablist-objective) is set to `CUSTOM`, this is the value that will be used. Supports placeholders.  
**Note:** On BungeeCord, this option is called `tablist-objective-value` and setting it to empty value will disable the feature.

## group-sorting-priority-list
**Data Type:** ArrayList  
**Description:** The order of players in tablist based on their permission group. First group in the list is highest in tablist, last group lowest. The list is NOT CaSe SeNsItIvE.  
**Note:** Requires [`change-nametag-prefix-suffix`](#change-nametag-prefix-suffix) enabled.  

## belowname
**Data Type:** Map  
**Description:** Scoreboard belowname display function. The format is "white number + space + any text". The numbers offers player placeholders, text doesn't (only animations).  

## belowname.enabled  
**Data Type:** Boolean  
**Description:** Whether should the feature be enabled or not.  
  
## belowname.refresh-interval-milliseconds  
**Data Type:** Integer  
**Description:** How often in milliseconds should the feature be refreshing placeholders.  
  
## belowname.number 
**Data Type:** String  
**Description:** The number displayed. Typically a placeholder returning numeric value (offers per-player placeholders) such as `%health%` or `%ping%`.  
  
## belowname.text  
**Data Type:** String  
**Description:** The text displayed. Only offers placeholders returning the same value for all players (such as animations or `%server_<something>%` from PlaceholderAPI).  

## enable-collision  
**Data Type:** Boolean  
**Description:** Whether players should push each other or not. This features is handled by scoreboard teams (nametags), so this plugin would override any others so it's configurable here.  
**Note:** Only works for 1.9+ clients on 1.9+ servers.  

## do-not-move-spectators  
**Data Type:** Boolean  
**Description:** Prevents **other** players from appearing with spectator effect - moved to the bottom of tablist and having transparent name.  
**Note:** You will still see yourself as spectator if you go spectator gamemode, but others will not. If you didn't see yourself, you would be unable to move through walls.  

## unlimited-nametag-prefix-suffix-mode  
**Data Type:** Map  
**Description:** Hides player's nametag and puts an invisible armor stand there instead. This allows to bypass all limits as well as add more lines of text. These armor stands are completely client sided and have no impact on TPS as server doesn't tick them.  
**Note:** You will not see your own armor stands unless you use `/tab ntpreview`.  

## unlimited-nametag-prefix-suffix-mode.enabled  
**Data Type:** Boolean  
**Description:** Whether the feature should be enabled or not.  

## unlimited-nametag-prefix-suffix-mode.modify-npc-names  
**Data Type:** Boolean  
**Description:** Since the feature makes nametags invisible and puts armor stands there instead, this could conflict with NPC plugins when creating NPCs with names of online players. Because nametag properties are bound to player names and not entity id/uuid, the invisibility flag also affects those NPCs. As a result, NPCs with names of online players will have no name. This option performs invisible name change to NPCs to make the names different and not be affected by the feature. However, this also prevents the NPC plugin from modifying NPC's prefix/suffix/visibility rule of all NPCs.  
`true`: NPCs of online players showing name, but NPCs cannot have any prefix/suffix/nametag visibility set by the NPC plugin.  
`false`: NPCs of online players having invisible name.