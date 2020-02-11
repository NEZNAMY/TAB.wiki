# Config WIP
***
The main configuration file to modify the main features of the plugin.

List of options: (note that some options are only available on BungeeCord, and some only on Spigot/Bukkit)
* [global-playerlist](https://github.com/NEZNAMY/TAB/wiki/WIP-config.yml#global-playerlist)
* [change-nametag-prefix-suffix](https://github.com/NEZNAMY/TAB/wiki/WIP-config.yml/#change-nametag-prefix-suffix)
* change-tablist-prefix-suffix
* enable-header-footer
* header
* footer
* tablist-objective
* tablist-objective-custom-value or tablist-objective-value
* group-sorting-priority-list
* Groups
* Users:
* belowname
* enable-collision
* do-not-move-spectators
* unlimited-nametag-prefix-suffix-mode
* per-server-settings
* placeholders
* server-aliases
* rank-aliases
* disable-features-in-servers
***
## global-playerlist
**data type:** Boolean  
**Description:** When enabled, makes everyone see players from all servers in tablist.  
**Note:** BungeeCord only

## change-nametag-prefix-suffix
**data type:** Boolean  
**Description:** When enabled, will manage the nametag, prefix and suffix of players above their heads.

## change-tablist-prefix-suffix
**data type:** Boolean  
**Description:** When enabled, will manage the nametag, prefix and suffix of players in tablist.

## enable-header-footer
**data type:** Boolean  
**Description:** When enabled, will manage the header and footer of the tablist.

## nametag-refresh-interval-milliseconds
**data type:** Integer  
**Description:** Refresh interval of the nametags in milliseconds.  
**Note:** PlaceholderAPI is supported only if placeholder returns a value (no commas nor color codes like &r)

## tablist-refresh-interval-milliseconds
**data type:** Integer  
**Description:** Refresh interval of the tablist names in milliseconds.  
**Note:** PlaceholderAPI is supported only if placeholder returns a value (no commas nor color codes like &r)

## header-footer-refresh-interval-milliseconds
**data type:** Integer  
**Description:** Refresh interval of the header and the footer in milliseconds.  
**Note:** PlaceholderAPI is supported only if placeholder returns a value (no commas nor color codes like &r)

## header
**data type:** ArrayList  
**Description:** Format of the default header.

## footer
**data type:** ArrayList  
**Description:** Format of the default footer.

## tablist-objective
**data type:** Enum Constant  
**Description:** The yellow number showing next to your tablist nametag.
**Note:** Bukkit only, for BungeeCord you can still use the option below

## tablist-objective-custom-value or tablist-objective-value
**data type:** Integer  
**Description:** If CUSTOM is chose as tablist-objective or if you are on BungeeCord, you can set a custom value here.  
**Note:** PlaceholderAPI is supported only if placeholder returns a value (no commas nor color codes like &r)