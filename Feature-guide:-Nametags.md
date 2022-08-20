# Content
* [About](#about)
* [Enabling](#enabling)
* [Configuration](#configuration)
  * [Groups and users](#groups-and-users)
  * [Per-world / per-server](#per-world--per-server)
  * [Priority system](#priority-system)
  * [Placeholder support](#placeholder-support)
  * [Additional settings](#additional-settings)
* [Disabling in worlds / servers](#disabling-in-worlds--servers)
* [Tips & Tricks](#tips--tricks)
* [Limitations](#limitations)
* [Additional info](#additional-info)
  * [Additional note 1 - Nametag format in tablist](#additional-note-1---nametag-format-in-tablist)
  * [Additional note 2 - NPC (in)compatibility](#additional-note-2---npc-incompatibility)
  * [Additional note 3 - Prefix/suffix on pets](#additional-note-3---prefixsuffix-on-pets)
  * [Additional note 4 - Changing name itself](#additional-note-4---changing-name-itself)
  * [Additional note 5 - F1 view](#additional-note-5---f1-view)

# About
Nametags are controlled by a feature called scoreboard teams. They offer 6 properties:  
* Team name - used for sorting players in tablist, see [Sorting guide](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Sorting-players-in-tablist) for more info
* Prefix - prefix displayed in nametag, it will be referred to as `tagprefix`  
* Suffix - suffix displayed in nametag, it will be referred to as `tagsuffix`  
* Nametag visibility rule
* Collision rule
* Team color (1.13+) - used to set name and glow color (check out [How to make TAB compatible with glow plugins](https://github.com/NEZNAMY/TAB/wiki/How-to-make-TAB-compatible-with-glow-plugins))
  
When enabling this feature, TAB will control all of these. It is not possible to take values from 2 different teams (plugins). Compatibility with other plugins can be achieved with placeholders. If you want sorting but not nametags, just don't configure any prefix/suffix. If you want another plugin to handle teams, configure sorting in that plugin.  
  
This feature can be configured in **config.yml** under **scoreboard-teams** section.  

# Configuration
## Groups and users
Properties can be applied in 2 ways: groups and users. Users can be defined by both username and their UUID. Values applied to users take priority over groups.  

**groups.yml**  
```
admin:
  tagprefix: "&4&lAdmin &r"
```

This can also be achieved with commands, in this case `/tab group admin tabprefix "&4&lAdmin &r"`.  
  
**users.yml**  
```
_NEZNAMY_:
  tagprefix: "&6&lTAB &r"

# An alternate way using UUID
237d8b55-3f97-4749-aa60-e9fe97b45062:
  tagprefix: "&6&lTAB &r"
```
This can also be achieved with commands, in this case `/tab player _NEZNAMY_ tabprefix "&4&lAdmin &r"` or `/tab playeruuid _NEZNAMY_ tabprefix "&4&lAdmin &r"`.  
  
Properties can also be set as "default" for everyone who does not have them defined. For that purpose, a group keyword `_DEFAULT_` was made.  
**groups.yml**  
```
admin:
  tagprefix: "&4&lAdmin &r"
_DEFAULT_:
  tagprefix: "&7" # This will be displayed on everyone except admin
```

## Per-world / per-server
Values can also be applied per-world (and per-server on bungeecord), where they can be defined per group/user. These values take priority over global settings. Example:  
**groups.yml**  
```
per-world:
  world1:
    _DEFAULT_:
      tagprefix: "&a" # Everyone in world "world1" will have this prefix
per-server:
  server1:
    _DEFAULT_:
      tagprefix: "&a" # Everyone in server "server1" will have this prefix
```

For multiple worlds/servers to share the same settings, separate them with a`;`.  
For worlds/server starting with a specified text, use `*` after shared part.  
Example:  
```
per-world:
  world1;world2:
    _DEFAULT_:
      tagsuffix: "Shared tabsuffix in worlds world1 and world2"
  lobby-*:
    _DEFAULT_:
      tagsuffix: "Suffix in all worlds starting with lobby-"
```
  
## Priority system
Full list of priorities looks like this:  
1. value set using the [API](https://github.com/NEZNAMY/TAB/wiki/Developer-API#changing-prefix-and-suffix)
2. per-world / per-server applied to username
3. per-world / per-server applied to uuid
4. value applied to username
5. value applied to uuid
6. per-world / per-server applied to player's group
7. per-world / per-server applied to group `_DEFAULT_`
8. value applied to player's group
9. value applied to group `_DEFAULT_`

This list is browsed through until the first match is found. If no match is found, empty value is used.  

Values are taken independently from each other. This means you can set per-world tagprefix, but only keep one global tagsuffix for example.  
  
You can see source of a value displayed on player by using `/tab debug <player>` and checking "source" part of the value you are looking for.  

## Placeholder support
All values fully support [TAB's internal placeholders](https://github.com/NEZNAMY/TAB/wiki/Placeholders#internal-placeholders) and [PlaceholderAPI placeholders](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders) including relational placeholders. Amount of placeholders is not limited and they can be used in combination with static text as well.  

## Additional settings
| Option name | Default value | Description |
| ------------- | ------------- | ------------- |
| enabled | true | Enables / Disables the feature |
| enable-collision | true | Controls collision rule. Setting value to false disables collision. |
| invisible-nametags | false| When enabled, everyone will have invisible nametag all the time. |
| anti-override | true | While enabled, prevents other plugins from assigning online players into teams and making TAB not work correctly. They should be configured to not use teams, however many users fail to disable features in other plugins that they don't want, making this option required. Some plugins don't even say they use teams to achieve their goals. Did you know even Paper uses teams? |
| disable-in-worlds | *List* | List of worlds where the feature should be disabled. See [Disabling features in worlds / servers](https://github.com/NEZNAMY/TAB/wiki/Disabling-features-in-worlds-%7C-servers) for more info. |
| disable-in-servers | *List* | List of servers where the feature should be disabled. See [Disabling features in worlds / servers](https://github.com/NEZNAMY/TAB/wiki/Disabling-features-in-worlds-%7C-servers) for more info. |

## Disabling in worlds / servers
```
scoreboard-teams:
  disable-in-worlds:
    - disabledworld
  disable-in-servers:
    - disabledserver
```
To disable the feature in all worlds except listed ones, add `WHITELIST` keyword to the list, which will make it a list of enabled worlds / servers instead. Example:  
```
scoreboard-teams:
  disable-in-worlds:
    - WHITELIST
    - enabledworld
```
**Note**: Disabling in servers is BungeeCord only. To make disabling in worlds work on BungeeCord, install [TAB-Bridge](https://www.mc-market.org/resources/21641) plugin on backend servers.

# Tips & Tricks
If you want TAB to only take prefixes/suffixes from permission plugin, delete all groups from **grous.yml** and only keep this:  
```
_DEFAULT_:
  tagprefix: "%vault-prefix%"
  tagsuffix: "%vault-suffix%"
```
This uses vault hook to get values from permission plugin. If you're using LuckPerms, you can use `%luckperms-prefix%` and `%luckperms-suffix%` instead and you don't need vault (for more info about these placeholders see [Placeholders](https://github.com/NEZNAMY/TAB/wiki/Placeholders) page).  


# Limitations
* Prefix/suffix length is limited to 16 characters (including color codes) on <1.13.  
* Name cannot be effectively changed and plugin doesn't offer it.  
* Since 1.13 the name can only have one code. That is either color or magic code (such as &4 or &l), but not both.  
* Name does not support RGB codes

**Bypass**: Enable [unlimited nametag mode](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-nametag-mode)  

# Additional info
## Additional note 1 - Nametag format in tablist
When [Tablist name formatting](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Tablist-name-formatting) is disabled, nametag prefix/suffix will be displayed in tablist instead. This is a minecraft mechanic. If you don't want any prefixes in tablist, keep the feature enabled but don't set any prefixes. Disabling it is only useful to allow other plugins to use the feature.

## Additional note 2 - NPC (in)compatibility
Teams are bound to player names, not uuids or entity ids. Because of that, they will affect all player entities with that name. This includes NPCs with same names as online players and prefixes/suffixes will be displayed on those as well. To avoid it, make their names not match any online player and use holograms to display them instead (Citizens has an option for this).

## Additional note 3 - Prefix/suffix on pets
Since 1.9 teams affect tamed animals as well, displaying prefix/suffix on them as well. If you want to avoid it, check out [Pet name fix](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Pet-name-fix).

## Additional note 4 - Changing name itself
Teams do not allow to change the nametag name itself. Changing name is a complicated process which is slightly out of scope of the plugin as well, this is what nick plugins are about. On top of that, it's a pain requiring a ton of different packets which change their structure every version and with how many versions TAB supports it doesn't sound like fun doing. This effect can however be achieved by making vanilla nametag invisible and using armor stands instead. If you're interested in this, check out [Unlimited nametag mode](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-nametag-mode).

## Additional note 5 - F1 view
Using teams causes player nametags to remain visible when using F1 view. This cannot be avoided by the plugin in any way. The only possible solution would be to modify the client.