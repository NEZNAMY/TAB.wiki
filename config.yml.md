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

**Hidden config options**  
These are not in config by default to not confuse people, they are only used by the person who requested them at the moment anyway. They need to be added manually into config.

List:
* [unregister-before-register](#unregister-before-register)
* [remove-ghost-players](#remove-ghost-players)
* [unlimited-nametag-prefix-suffix-mode.always-visible](#unlimited-nametag-prefix-suffix-modealways-visible)
* [multi-world-separator](#multi-world-separator)
* [rgb-support](#rgb-support)
***

```
placeholders:
  date-format: "dd.MM.yyyy"          # output of %date%
  time-format: "[HH:mm:ss / h:mm a]" # output of %time%
  time-offset: 0                     # offset of %time%, in case it is not accurate for any reason (such as server being located elsewhere, your machine is not given correct time etc). The number is amount of hours to be changed. -1 will result in time showing 1 hour less than without offset, 1 will result in 1 hour more than with no offset. Accepts decimal numbers too.
  remove-strings:                    # List of strings to be removed from everywhere. This can typically be empty brackets in case you are using a placeholder which returned empty value (such as a clan, faction ..) to not have empty brackets. Don't forget this must also contain color codes from your configuration, such as when using &8[&e%your_placeholder%&8], your remove-string should be &8[&e&8].
    - "[]"
    - "< >"
```
You can get help from [this website](https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html) to edit the date and time formats.

### primary-group-finding-list
**Data Type:** ArrayList  
**Description:** If [`use-primary-group`](#use-primary-group) is disabled, this list is used to find primary group of players based on the order groups are put into it.

### assign-groups-by-permissions
**Data Type:** Boolean  
**Description:** Makes plugin assign players into groups based on `tab.group.<group name>` permission. List of permissions to look for is taken from [`primary-group-finding-list`](#primary-group-finding-list) in the same order.  
**Note 1:** This option completely overrides [`use-primary-group`](#use-primary-group) option  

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

### rgb-support  
**Data Type:** Boolean  
**Default value:** `rgb-support: true`  
**Description:** If disabled, TAB will no longer support RGB color codes and keeps them in raw format.  