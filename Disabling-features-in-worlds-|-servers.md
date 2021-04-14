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
  unlimited-nametags:
    - disabledworld
```
`header-footer` - List of worlds where [header/footer](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Header-&-Footer) feature will be disabled.  
`tablist-names` - List of worlds where tablist prefix/suffix feature will be disabled.  
`nametag` - List of worlds where nametags (**and sorting**) will be disabled. This also disables [unlimited nametag mode](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-nametag-mode) if enabled.  
`yellow-number` - List of worlds where [yellow number](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Yellow-number) feature will be disabled.  
`bossbar` - List of worlds where [bossbar](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Bossbar) will be disabled.  
`belowname` - List of worlds where [belowname](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Belowname) will be disabled.  
`unlimited-nametags` - List of worlds where [unlimited nametag mode](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-nametag-mode) will be disabled and classic nametags be displayed instead.  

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
`header-footer` - List of servers where [header/footer](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Header-&-Footer) feature will be disabled.  
`tablist-names` - List of servers where tablist prefix/suffix feature will be disabled.  
`nametag` - List of servers where nametags (**and sorting**) will be disabled.  
`yellow-number` - List of servers where [yellow number](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Yellow-number) feature will be disabled.  
`bossbar` - List of servers where [bossbar](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Bossbar) will be disabled.  
`belowname` - List of servers where [belowname](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Belowname) will be disabled.  
  
# Configuration for scoreboard
As you may have noticed, the section above does not contain scoreboard disabling. Instead, it is in **premiumconfig.yml**. You can find this section:  
```
scoreboard:
  disable-in-worlds: 
    - disabledworld
```
Here you can list all disabled worlds. [Enabling instead of disabling](#enabling-instead-of-disabling) works here too.  
**Note:** On bungeecord, this separates servers instead of worlds, but the option is called the same to keep same configuration on both bukkit and bungeecord for those who love to copypaste configs from bukkit to bungee thinking the configs are identical and then complain things don't work. This one will work.  
# Enabling instead of disabling  
If you want a feature disabled in all worlds/servers except listed ones, this can be done by adding a `WHITELIST` keyword to specified list, for example  
```
disable-features-in-worlds:
  header-footer:
    - WHITELIST
    - enabledworld
```
Now header/footer will only be enabled in `enabledworld` and disabled everywhere else.