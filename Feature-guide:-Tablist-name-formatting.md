# Content
* [Enabling](#enabling)
* [Configuration](#configuration)
  * [Introduction](#introduction)
  * [Groups and users](#groups-and-users)
  * [Per-world / per-server](#per-world--per-server)
  * [Priority system](#priority-system)
  * [Placeholder support](#placeholder-support)
* [Tips & Tricks](#tips--tricks)
* [Additional info](#additional-info)

# Enabling
To enable the feature, set
```
change-tablist-prefix-suffix: true
```
in **config.yml**.

# Configuration
## Introduction
The display name is split into 3 parts for convenience:  
`tabprefix` - first part of the text, this is where prefix is usually configured  
`customtabname` - second part of the text, it will be used as player name. If customtabname is not defined at all (not just setting empty value!), player's original name will be used instead  
`tabsuffix` - last part of the text, this is where suffix is usually configured  
  
## Groups and users
Properties can be applied in 2 ways: groups and users. Users can be defined by both username and their UUID. Values applied to users take priority over groups.  
```
Groups:
  admin:
    tabprefix: "&4&lAdmin &r"
```
This can also be achieved with commands, in this case `/tab group admin tabprefix "&4&lAdmin &r"`.  
  
```
Users:
  _NEZNAMY_:
    tabprefix: "&6&lTAB &r"

  # An alternate way using UUID
  237d8b55-3f97-4749-aa60-e9fe97b45062:
    tabprefix: "&6&lTAB &r"
```
This can also be achieved with commands, in this case `/tab player _NEZNAMY_tabprefix "&4&lAdmin &r"` or `/tab playeruuid _NEZNAMY_tabprefix "&4&lAdmin &r"`.  
  
Properties can also be set as "default" for everyone who does not have them defined. For that purpose, a group keyword `_OTHER_` was made.  
```
Groups:
  admin:
    tabprefix: "&4&lAdmin &r"
  _OTHER_:
    tabprefix: "&7" # This will be displayed on everyone except admin
```

## Per-world / per-server
Values can also be applied per-world (per-server on bungeecord), where they can be defined per group/user. These values take priority over global settings. Example:  
```
per-world-settings:
  world1:
    Groups:
      _OTHER_:
        tabprefix: "&a" # Everyone in world "world1" will have this prefix
```
  
## Priority system
Full list of priorities looks like this:  
1. per-world / per-server applied to username
2. per-world / per-server applied to uuid
3. value applied to username
4. value applied to uuid
5. per-world / per-server applied to player's group
6. per-world / per-server applied to group `_OTHER_`
7. value applied to player's group
8. value applied to group `_OTHER_`

This list is browsed through until the first match is found. If no match is found, empty value is used (except `customtabname`, which defaults to player's name).  
Values are taken independently from each other. This means you can set per-world tabprefix, but only keep one global tabsuffix for example.  

## Placeholder support
All values fully support [TAB's internal placeholders](https://github.com/NEZNAMY/TAB/wiki/Placeholders#internal-placeholders) and [PlaceholderAPI placeholders](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders) including relational placeholders. Amount of placeholders is not limited and they can be used in combination with static text as well.  

# Tips & Tricks
If you want TAB to only take prefixes/suffixes from permission plugin, delete all groups and only keep this:  
```
Groups:
  _OTHER_:
    tabprefix: "%vault-prefix%"
    tabsuffix: "%vault-suffix%"
```
This uses vault hook to get values from permission plugin. If you're using LuckPerms, you can use `%luckperms-prefix%` and `%luckperms-suffix%` instead and you don't need vault (for more info about these placeholders see [Placeholders](https://github.com/NEZNAMY/TAB/wiki/Placeholders) page).  

# Additional info
When disabling this feature, nametag prefix/suffix will be displayed in tablist instead. This is a minecraft mechanic. If you don't want any prefixes in tablist, keep the feature enabled but don't set any prefixes. Disabling this option is only useful to allow other plugins to use the feature.