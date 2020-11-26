The main configuration file to modify the main features of the plugin.

# Content  
* [change-nametag-prefix-suffix](#change-nametag-prefix-suffix)
* [change-tablist-prefix-suffix](#change-tablist-prefix-suffix)
* [enable-header-footer](#enable-header-footer)
* [header](#header)
* [footer](#footer)
* [yellow-number-in-tablist](#yellow-number-in-tablist)
* [group-sorting-priority-list](#group-sorting-priority-list)
* Groups
* Users
* [classic-vanilla-belowname](#classic-vanilla-belowname)  
      [enabled](#classic-vanilla-belownameenabled)  
      [number](#classic-vanilla-belownamenumber)  
      [text](#classic-vanilla-belownametext)  
* [enable-collision](#enable-collision)
* [revert-collision-rule-in-worlds](#revert-collision-rule-in-worlds)
* [do-not-move-spectators](#do-not-move-spectators)
* [allow-spectator-bypass-permission](#allow-spectator-bypass-permission)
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
* [per-world-playerlist](#per-world-playerlist)  
      [enabled](#per-world-playerlistenabled)  
      [allow-bypass-permission](#per-world-playerlistallow-bypass-permission)  
      [ignore-effect-in-worlds](#per-world-playerlistignore-effect-in-worlds)  
      [shared-playerlist-world-groups](#per-world-playerlistshared-playerlist-world-groups)  
* [sort-players-by-permissions](#sort-players-by-permissions)
* [fix-pet-names](#fix-pet-names)
* [use-primary-group](#use-primary-group)
* [primary-group-finding-list](#primary-group-finding-list)
* [assign-groups-by-permissions](#assign-groups-by-permissions)

**Bukkit only:**
* [unlimited-nametag-prefix-suffix-mode](#unlimited-nametag-prefix-suffix-mode)  
      [enabled](#unlimited-nametag-prefix-suffix-modeenabled)  
      [modify-npc-names](#unlimited-nametag-prefix-suffix-modemodify-npc-names)  
      [use-marker-tag-for-1-8-x-clients](#unlimited-nametag-prefix-suffix-modeuse-marker-tag-for-1-8-x-clients)

**BungeeCord only:**
* [global-playerlist](#global-playerlist)  
      [enabled](#global-playerlistenabled)  
      [display-others-as-spectators](#global-playerlistdisplay-others-as-spectators)  
      [spy-servers](#global-playerlistspy-servers)  
      [server-groups](#global-playerlistserver-groups) 

**Hidden config options**  
These are not in config by default to not confuse people, they are only used by the person who requested them at the moment anyway. They need to be added manually into config.

List:
* [ntx-space](#ntx-space)
* [invisible-nametags](#invisible-nametags)
* [unregister-before-register](#unregister-before-register)
* [remove-ghost-players](#remove-ghost-players)
* [unlimited-nametag-prefix-suffix-mode.always-visible](#unlimited-nametag-prefix-suffix-modealways-visible)
* [debug](#debug)
* [multi-world-separator](#multi-world-separator)
* [essentials-nickname-prefix](#essentials-nickname-prefix)
* [rgb-support](#rgb-support)
* [auto-command-complete](#auto-command-complete)
***


## change-nametag-prefix-suffix
**Data Type:** Boolean  
**Description:** When enabled, will manage the prefix and suffix of players above their heads (nametag).  
**Note 1:** Nametags also handle player sorting. Disabling this option disables sorting as well. More info at [Behind the scenes: Why nametags affect sorting and glow color](https://github.com/NEZNAMY/TAB/wiki/Behind-the-scenes:-Why-nametags-affect-sorting-and-glow-color).  
**Note 2:** If [change-tablist-prefix-suffix](#change-tablist-prefix-suffix) is disabled, this feature will display prefixes in tablist as well (mojang coded the feature this way). This fact is used on <1.8 as tablist names there are limited to 16 characters total including name, but using this feature will allow up to 48.

## change-tablist-prefix-suffix
**Data Type:** Boolean  
**Description:** When enabled, will manage the prefix, name and suffix of players in tablist.  
**Note:** When disabling this feature, nametag prefix/suffix is used in tablist instead. This is a minecraft mechanic. If you don't want any prefixes in tablist, keep the feature enabled but don't set any prefixes. Disabling this option is only useful to allow other plugins to use the feature.

## enable-header-footer
**Data Type:** Boolean  
**Description:** When enabled, will manage the header and footer of the tablist.

## header
**Data Type:** ArrayList  
**Description:** Default header for everyone who doesn't have one specifically set.

## footer
**Data Type:** ArrayList  
**Description:** Default footer for everyone who doesn't have one specifically set.

## yellow-number-in-tablist
**Data Type:** String  
**Description:** The yellow number showing next to your tablist name. Using `%health%` or `%player_health%` will make it turn into hearts instead of number. Set to "" to disable the feature.  
**Note:** If you want to show the health in numbers instead of hearts, put a 0 before `%health%`/`%player_health%` without any spaces like this: `yellow-number-in-tablist: '0%health%'` and it won't show hearts but numbers  
**Note 2:** Does not show on players in spectator gamemode.

## group-sorting-priority-list
**Data Type:** ArrayList  
**Description:** The order of players in tablist based on their permission group. First group in the list is highest in tablist, last group lowest. The list is NOT case sensitive.  
**Note:** Requires [`change-nametag-prefix-suffix`](#change-nametag-prefix-suffix) enabled. Explained at [Behind the scenes: Why nametags affect sorting and glow color](https://github.com/NEZNAMY/TAB/wiki/Behind-the-scenes:-Why-nametags-affect-sorting-and-glow-color)  

## classic-vanilla-belowname
**Data Type:** Map  
**Description:** Scoreboard belowname display function. The format is "white number + space + any text". The number offers player placeholders, text doesn't (only animations).  
**Note:** When [Unlimited nametag mode](#unlimited-nametag-prefix-suffix-mode) is enabled, this feature is not visible as it is also affected by nametag visibility rule. To make it visible again run `/tab group _OTHER_ belowname %health% Health`.  

## classic-vanilla-belowname.enabled  
**Data Type:** Boolean  
**Description:** Whether should the feature be enabled or not.  
  
## classic-vanilla-belowname.number 
**Data Type:** String  
**Description:** The number displayed. Typically a placeholder returning numeric value (offers per-player placeholders) such as `%health%` or `%ping%`.  
  
## classic-vanilla-belowname.text  
**Data Type:** String  
**Description:** The text displayed. Only offers placeholders returning the same value for all players (such as animations or `%server_<something>%` from PlaceholderAPI).  

## enable-collision  
**Data Type:** Boolean  
**Description:** Whether players should push each other or not. This features is handled by scoreboard teams (nametags), so this plugin would override any others so it's configurable here.  
**Note:** Only works for 1.9+ clients on 1.9+ servers.  

## revert-collision-rule-in-worlds  
**Data Type:** ArrayList  
**Description:** List of worlds where the collision rule will be opposite than set in [enable-collision](#enable-collision).  

## do-not-move-spectators  
**Data Type:** Boolean  
**Description:** Prevents **other** players from appearing with spectator effect - moved to the bottom of tablist and having transparent name.  
**Note:** You will still see yourself as spectator if you go spectator gamemode, but others will not. If you didn't see yourself, you would be unable to move through blocks.  

## allow-spectator-bypass-permission
**Data Type:** Boolean
**Description:** If enabled, players with `tab.spectatorbypass` permission will see spectators as spectators despite [do-not-move-spectators](#do-not-move-spectators) enabled.  

## per-world-settings  
**Data Type:** Map  
**Description:** Settings in specific worlds. Supports multiple worlds to be configured at the same time using `-` such as `world1-world2`. Both of these worlds will share these settings.

## placeholders  
**Data Type:** Map  
**Description:** Configuring output of some of plugin's internal placeholders.  

## placeholders.afk-yes  
**Data Type:** String  
**Description:** Output if one of the supported AFK plugins says the player is AFK.  

## placeholders.afk-no  
**Data Type:** String  
**Description:** Output if player is not AFK.

## placeholders.date-format  
**Data Type:** String  
**Description:** Format of %date% placeholder. All options can be found at https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html.  

## placeholders.time-format  
**Data Type:** String  
**Description:** Format of %time% placeholder. All options can be found at https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html.  

## placeholders.time-offset  
**Data Type:** Double  
**Description:** Offset used for %time% placeholder in case it is not accurate for any reason (such as server being located elsewhere, your machine is not given correct time etc). The number is amount of hours to be changed. `-1` will result in time showing 1 hour less than without offset, `1` will result in 1 hour more than with no offset. Accepts decimal numbers too.  

## placeholders.remove-strings  
**Data Type:** ArrayList  
**Description:** List of strings to be removed from everywhere. This can typically be empty brackets in case you are using a placeholder which returned empty value (such as a clan, faction ..) to not have empty brackets. Don't forget this must also contain color codes from your configuration, such as when using `&8[&e%your_placeholder%&8]`, your remove-string should be `&8[&e&8]`.

## rank-aliases  
**Data Type:** Map  
**Description:** Better output of `%rank%` depending on user's permission group. If user's group is not in the list, `_OTHER_` is used. Group names are NOT case sensitive.  

## disable-features-in-worlds  
**Data Type:** Map  
**Description:** Contains 6 sections for 6 main features which can be disabled entirely in specific worlds. The lists are NOT case sensitive. Adding a keyworld `WHITELIST` into some of the lists will turn that list into a whitelist of worlds where the feature will be enabled instead of blacklist of disabled worlds.  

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
**Description:** If enabled, players will be sorted by permissions. Order is taken from [`group-sorting-priority-list`](#group-sorting-priority-list) and permission node is `tab.sort.<group>`  
**Note:** OP = all permissions, make sure you negate permissions to OP users.

## fix-pet-names
**Data Type:** Boolean  
**Description:** If enabled, makes tamed animals (cats, dogs..) no longer copy nametag options from their owner. This typically includes getting owner's name tag prefix or name being completely invisible when unlimited nametag mode is enabled.  
**Note:** Players will need to reconnect after /tab reload to see the change as making it update live would be extremely complicated and just not worth doing.  

## use-primary-group
**Data Type:** Boolean  
**Description:** If enabled, plugin will ask permission plugin for primary group only and used that one. If disabled, it will ask for all groups and pick one of them as primary based on [`primary-group-finding-list`](#primary-group-finding-list)

## primary-group-finding-list
**Data Type:** ArrayList  
**Description:** If [`use-primary-group`](#use-primary-group) is disabled, this list is used to find primary group of players based on the order groups are put into it.

## assign-groups-by-permissions
**Data Type:** Boolean  
**Description:** Makes plugin assign players into groups based on `tab.group.<group name>` permission. List of permissions to look for is taken from [`primary-group-finding-list`](#primary-group-finding-list) in the same order.  
**Note 1:** This option completely overrides [`use-primary-group`](#use-primary-group) option  

# Bukkit only options

## unlimited-nametag-prefix-suffix-mode  
**Data Type:** Map  
**Description:** Hides player's nametag and puts an invisible armor stand there instead. This allows to bypass all limits as well as add more lines of text. These armor stands are completely client sided and have no impact on TPS as server doesn't tick them.  
**Note:** You will not see your own armor stands unless you use `/tab ntpreview`.  
**Note 2:** When this feature is enabled, [belowname](#belowname) will not be visible as that feature is affected by nametag visibility rule which is set to invisible for this feature to work correctly.  
**Note 3:** Bukkit only.  

## unlimited-nametag-prefix-suffix-mode.enabled  
**Data Type:** Boolean  
**Description:** Whether the feature should be enabled or not.  

## unlimited-nametag-prefix-suffix-mode.modify-npc-names  
**Data Type:** Boolean  
**Description:** Since the feature makes nametags invisible and puts armor stands there instead, this could conflict with NPC plugins when creating NPCs with names of online players. Because nametag properties are bound to player names and not entity id/uuid, the invisibility flag also affects those NPCs. As a result, NPCs with names of online players will have no name. This option performs invisible name change to NPCs to make the names different and not be affected by the feature. However, this also prevents the NPC plugin from modifying NPC's prefix/suffix/visibility rule of all NPCs.  
`true`: NPCs of online players showing name, but NPCs cannot have any prefix/suffix/nametag visibility set by the NPC plugin.  
`false`: NPCs of online players having invisible name.  

## unlimited-nametag-prefix-suffix-mode.use-marker-tag-for-1-8-x-clients  
**Data Type:** Boolean  
**Description:** Using a feature introduced in 1.8.1 making armor stand hitbox zero so no hit redirection is required. This will obviously not work on 1.8.0 clients who will see lines 2 blocks higher than they should be. This is automatically enabled for 1.9+ clients.

# BungeeCord only options

## global-playerlist
**Data Type:** Map  
**Description:** When enabled, makes every players in all servers from the same group see each others in tablist.  
**Note:** BungeeCord only

## global-playerlist.enabled
**Data Type:** Boolean  
**Description:** Whether the feature should be enabled or not. 

## global-playerlist.display-others-as-spectators
**Data Type:** True  
**Description:** When enabled, players from other servers will be shown as spectators. 

## global-playerlist.spy-servers
**Data Type:** ArrayList  
**Description:** List of servers where players will see all players from all servers, but no one (unless they are on the same server) can see them.

## global-playerlist.server-groups
**Data Type:** Map  
**Description:** Groups of servers which will share the same playerlist. Creating a group with only 1 server will result in that server not sharing playerlist with any other server. All unlisted servers are automatically put into a hidden default group.

# Hidden config options

## ntx-space  
**Data Type:** Double  
**Default value:** `ntx-space: 0.22`  
**Description:** Distance in blocks between lines of unlimited nametag mode.  

## invisible-nametags  
**Data Type:** Boolean  
**Default value:** `invisible-nametags: false`  
**Description:** When enabled, everyone will have invisible nametag all the time.  
**Note:** Doesn't work if the Unlimited Nametag Mode is enabled, disable it if you want to use this option. It wouldn't change anything ingame anyways  

## unregister-before-register  
**Data Type:** Boolean  
**Default value:** `unregister-before-register: true`  
**Description:** Send unregister team packet before sending register packet to avoid the critical bungeecord bug kicking all players. Despite performing this action the kick sometimes happens anyway, which proves it must be a bug. This action causes errors in client (visible when enabling client console) as it's trying to unregister non-existing teams. Disabling it will result in no more client errors, but a high chance for massive kicking from bungeecord if plugin is installed on bukkit.  

## remove-ghost-players  
**Data Type:** Boolean  
**Default value:** `remove-ghost-players: false`  
**Description:** When enabled, plugin will send an additional packet to remove players who leave the server from tablist for other players. People experiencing this issue confirmed it's not TAB's fault, but here's a solution anyway.  

## unlimited-nametag-prefix-suffix-mode.always-visible  
**Data Type:** Boolean  
**Default value:**  
`unlimited-nametag-prefix-suffix-mode:`  
`  always-visible: false`  
**Description:** When enabled, all armor stands of all players will always be visible despite using invisibility potion, going into vanish and similar.  

## debug  
**Data Type:** Boolean  
**Default value:** `debug: false`  
**Description:** Unlocks a few bonus console messages. They change a lot, so no promises.   

## multi-world-separator  
**Data Type:** String  
**Default value:** `multi-world-separator: "-"`  
**Description:** The character to separate multiple worlds in per-world-settings.   

## essentials-nickname-prefix  
**Data Type:** String  
**Default value:** Empty (`essentials-nickname-prefix: ""`)  
**Description:** Prefix to add to player's name into %essentialsnick% when player is nicked using essentials. Can be set to `~` for example as essentials' default.  

## rgb-support  
**Data Type:** Boolean  
**Default value:** `rgb-support: true`  
**Description:** If disabled, TAB will no longer support RGB color codes and keeps them in raw format.  

## auto-command-complete  
**Data Type:** Boolean  
**Default value:** `auto-command-complete: true`  
**Description:** If disabled, command complete for `/tab` subcommands will be disabled.  