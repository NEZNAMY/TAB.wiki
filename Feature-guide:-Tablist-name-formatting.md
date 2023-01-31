# Content
* [About](#about)
* [Configuration](#configuration)
  * [Introduction](#introduction)
  * [Groups and users](#groups-and-users)
  * [Per-world / per-server](#per-world--per-server)
  * [Priority system](#priority-system)
  * [Placeholder support](#placeholder-support)
  * [Additional settings](#additional-settings)
* [Aligned suffix](#aligned-suffix)
* [Tips & Tricks](#tips--tricks)
* [Additional info](#additional-info)
  * [Additional note 1 - Nametag format in tablist](#additional-note-1---nametag-format-in-tablist)
  * [Additional note 2 - Entry overlap](#additional-note-2---entry-overlap)
* [API](#api)

# About
This feature allows you to configure player name formats in the tablist.  
![image](https://user-images.githubusercontent.com/6338394/205877929-4df82c78-9773-4614-b4a3-93e1673d6046.png)
  
This feature can be configure in **config.yml** under **tablist-name-formatting** section.  

# Configuration
## Introduction
The display name is split into 3 parts for convenience:  
`tabprefix` - first part of the text, this is where prefix is usually configured  
`customtabname` - second part of the text, it will be used as player name. If customtabname is not defined at all (not just setting empty value!), player's original name will be used instead  
`tabsuffix` - last part of the text, this is where suffix is usually configured  
  
These values are then merged together and displayed in the tablist.  
![image](https://user-images.githubusercontent.com/6338394/205877510-e40f93ce-80df-46f2-84f0-c113e0e813e8.png)
  
## Groups and users
Properties can be applied in 2 ways: groups and users. Users can be defined by both username and their UUID. Values applied to users take priority over groups.  
**groups.yml**
```
admin:
  tabprefix: "&4&lAdmin &r"
```
This can also be achieved with commands, in this case `/tab group admin tabprefix "&4&lAdmin &r"`.  
  
**users.yml**
```
_NEZNAMY_:
  tabprefix: "&6&lTAB &r"

# An alternate way using UUID
237d8b55-3f97-4749-aa60-e9fe97b45062:
  tabprefix: "&6&lTAB &r"
```
This can also be achieved with commands, in this case `/tab player _NEZNAMY_ tabprefix "&4&lAdmin &r"` or `/tab playeruuid _NEZNAMY_ tabprefix "&4&lAdmin &r"`.  
  
Properties can also be set as "default" for everyone who does not have them defined. For that purpose, a group keyword `_DEFAULT_` was made.  
**groups.yml**
```
admin:
  tabprefix: "&4&lAdmin &r"
_DEFAULT_:
  tabprefix: "&7" # This will be displayed on everyone except admin
```

## Per-world / per-server
Values can also be applied per-world (and per-server on bungeecord), where they can be defined per group/user. These values take priority over global settings. Example:  
**groups.yml**  
```
per-world:
  world1:
    _DEFAULT_:
      tabprefix: "&a" # Everyone in world "world1" will have this prefix
per-server:
  server1:
    _DEFAULT_:
      tabprefix: "&a" # Everyone in server "server1" will have this prefix
```
For multiple worlds/servers to share the same settings, separate them with a`;`.  
For worlds/server starting with a specified text, use `*` after shared part.  
Example:  
```
per-world:
  world1;world2:
    _DEFAULT_:
      tabsuffix: "Shared tabsuffix in worlds world1 and world2"
  lobby-*:
    _DEFAULT_:
      tabsuffix: "Suffix in all worlds starting with lobby-"
```
  
## Priority system
Full list of priorities looks like this:  
1. value set using the [API](https://github.com/NEZNAMY/TAB/wiki/Developer-API#formatting)
2. per-world / per-server applied to username
3. per-world / per-server applied to uuid
4. value applied to username
5. value applied to uuid
6. per-world / per-server applied to player's group
7. per-world / per-server applied to group `_DEFAULT_`
8. value applied to player's group
9. value applied to group `_DEFAULT_`

This list is browsed through until the first match is found. If no match is found, empty value is used (except `customtabname`, which defaults to player's name).  
  
Values are taken independently from each other. This means you can set per-world tabprefix, but only keep one global tabsuffix for example.  
  
You can see source of a value displayed on player by using `/tab debug <player>` and checking "source" part of the value you are looking for.

## Placeholder support
All values fully support [TAB's internal placeholders](https://github.com/NEZNAMY/TAB/wiki/Placeholders#internal-placeholders) and [PlaceholderAPI placeholders](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders) including relational placeholders. Amount of placeholders is not limited and they can be used in combination with static text as well.  

## Additional settings
| Option name | Default value | Description |
| ------------- | ------------- | ------------- |
| enabled | true | Enables / Disables the feature |
| align-tabsuffix-on-the-right | false | Enables [Aligned suffix](#aligned-suffix) |
| character-width-overrides | {} | Map for overriding default character widths for aligned suffix. Should be configured using commands |
| anti-override | true | When enabled, prevents other plugins from overriding TAB. This results in slightly higher CPU usage, but will make sure the function works as expected. <br />Unlike with teams, attempts to override TAB are not logged into anti-override.log file. This is due to high amount of false positives from TAB's own features, as well as bungeecord server switch, higher CPU usage and more. Whether you need this or not depends on how properly your plugins are configured. Some of them attempt to format tablist even if you'd not expect it from such plugin. Keep this enabled to stay safe. |
| disable-in-worlds | *List* | List of worlds where the feature should be disabled. See [Disabling features in worlds / servers](https://github.com/NEZNAMY/TAB/wiki/Disabling-features-in-worlds-%7C-servers) for more info. |
| disable-in-servers | *List* | List of servers where the feature should be disabled. See [Disabling features in worlds / servers](https://github.com/NEZNAMY/TAB/wiki/Disabling-features-in-worlds-%7C-servers) for more info. |

# Aligned suffix
This option automatically adds spaces between name and suffix for pixel-perfect tabsuffix alignment for all players.
![image](https://user-images.githubusercontent.com/6338394/215758832-769c6f5b-6fe4-4607-a0d3-03c7490b6d62.png)  
  
All you need to do now is configure tabsuffix the same way you did before.  
If you want to have some suffix but not have it aligned, use `customtabname` for that. Just don't forget to include player name placeholder as well. Example:  
```
_DEFAULT_:
  customtabname: "%player% suffix right after name"
  tabsuffix: "this suffix will be aligned"
```
  
This feature does not support custom fonts (such as from resource packs or enabling unicode in client settings). There is no way to detect what is client using, therefore support will never be added. An exception to this would be a custom resource pack enforced by the server, in which case you can manually configure character widths using `/tab width` command when I finally document it.  

# Tips & Tricks
If you want TAB to only take prefixes/suffixes from permission plugin, delete all groups from **groups.yml** and only keep this:  
```
_DEFAULT_:
  tabprefix: "%vault-prefix%"
  tabsuffix: "%vault-suffix%"
```
This uses vault hook to get values from permission plugin. If you're using LuckPerms, you can use `%luckperms-prefix%` and `%luckperms-suffix%` instead and you don't need vault (for more info about these placeholders see [Placeholders](https://github.com/NEZNAMY/TAB/wiki/Placeholders) page).  

# Additional info
## Additional note 1 - Nametag format in tablist
When disabling this feature, nametag prefix/suffix will be displayed in tablist instead. This is a minecraft mechanic. If you don't want any prefixes in tablist, keep the feature enabled but don't set any prefixes. Disabling this option is only useful to allow other plugins to use the feature.

## Additional note 2 - Entry overlap
When having enough online players for 3-4 columns and their name formats are too long, they might overlap. This is caused by attempting to display text wider than the monitor can handle.  
There isn't really any ideal solution for this. One option is to decrease GUI scale in client options to make text smaller. Another option is to make tablist entries shorter, such as avoiding using bold text (&l) or using short aliases for ranks instead of their full names (such as `A` instead of `Admin`).

# API
*To get started with the API, see [Developer API](https://github.com/NEZNAMY/TAB/wiki/Developer-API) page.*  
  
To access this feature, you'll need to obtain `TablistFormatManager` instance. Get it using `TabAPI.getInstance().getTablistFormatManager()`. If this feature is disabled, the method will return `null`.  
  
To get the values for the respective formatting, use the following:
* For prefixes, use `TablistFormatManager#getCustomPrefix(TabPlayer)` to get the current custom prefix, or `TablistFormatManager#getOriginalPrefix(TabPlayer)` to get the original prefix.
* For names, use `TablistFormatManager#getCustomName(TabPlayer)` to get the current custom name, or `TablistFormatManager#getOriginalName(TabPlayer)` to get the original name.
* For suffixes, use `TablistFormatManager#getCustomSuffix(TabPlayer)` to get the current custom suffix, or `TablistFormatManager#getOriginalSuffix(TabPlayer)` to get the original suffix.
  
To set the values for the respective formatting, use the following:
* For prefixes, use `TablistFormatManager#setPrefix(TabPlayer, String)`.
* For names, use `TablistFormatManager#setName(TabPlayer, String)`.
* For suffixes, use `TablistFormatManager#setSuffix(TabPlayer, String)`.

To reset the values for the respective formatting back to their original values, use the following:
* For prefixes, use `TablistFormatManager#resetPrefix(TabPlayer)`.
* For names, use `TablistFormatManager#resetName(TabPlayer)`.
* For suffixes, use `TablistFormatManager#resetSuffix(TabPlayer)`.