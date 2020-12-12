# Bukkit
Open **config.yml** and find this section:  
```
disable-features-in-worlds:
  header-footer:
    - disabledworld
  tablist-names:
    - disabledworld
  nametag:
    - disabledworld
  yellow-number:
    - disabledworld
  bossbar:
    - disabledworld
  belowname:
    - disabledworld
```
`header-footer` - List of worlds where [header/footer](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Header-&-Footer) feature will be disabled.  
`tablist-names` - List of worlds where tablist prefix/suffix feature will be disabled.  
`nametag` - List of worlds where nametags (**and sorting**) will be disabled.  
`yellow-number` - List of worlds where [yellow number](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Yellow-number) feature will be disabled.  
`bossbar` - List of worlds where [bossbar](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Bossbar) will be disabled.  
`belowname` - List of worlds where [belowname](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Belowname) will be disabled.  
  
When entering a disabled world, disabled features will be unloaded except `tablist-names` due to an issue i'm working on.  

# Bungee
Open **config.yml** and find this section:  
```
disable-features-in-servers:
  header-footer:
    - disabledserver
  tablist-names:
    - disabledserver
  nametag:
    - disabledserver
  yellow-number:
    - disabledserver
  bossbar:
    - disabledserver
  belowname:
    - disabledserver
```
`header-footer` - List of server where [header/footer](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Header-&-Footer) feature will be disabled.  
`tablist-names` - List of server where tablist prefix/suffix feature will be disabled.  
`nametag` - List of server where nametags (**and sorting**) will be disabled.  
`yellow-number` - List of server where [yellow number](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Yellow-number) feature will be disabled.  
`bossbar` - List of server where [bossbar](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Bossbar) will be disabled.  
`belowname` - List of server where [belowname](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Belowname) will be disabled.  
  
When entering a disabled server, disabled features will be unloaded except `tablist-names` due to an issue i'm working on.  
  
# Enabling instead of disabling  
If you want a feature disabled in all worlds/servers except listed ones, this can be done by adding a `WHITELIST` keyword to specified list, for example  
```
disable-features-in-worlds:
  header-footer:
    - WHITELIST
    - enabledworld
```
Now header/footer will only be enabled in `enabledworld` and disabled everywhere else.