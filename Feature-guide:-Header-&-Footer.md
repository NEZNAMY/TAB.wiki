![](https://images-ext-2.discordapp.net/external/Jm9G7_fX8Rq4KU-Syj57W2a_leel380bZ4lmd6c0vBs/https/image.prntscr.com/image/qvuAdtgZTDeZ4IeABi8I3g.png)

# About
Minecraft feature **introduced in 1.8** showing text above and below playerlist. It cannot be displayed on 1.7 clients in any way.  

# Enabling
The feature can be enabled in **config.yml**:  
`enable-header-footer: true`  
Enabling this option enables the feature.  

# Configuring  
The example above is using this configuration:  
```
header:
- "This is the first line of header"
- "2nd line of header"
footer:
- "This is the first line of footer"
- "2nd line of footer"
```

It is the default header/footer for everyone, unless overridden in some way.  
You can configure per-user, per-group and per-world (and combination of those) header/footer.  
  
An example of per-group header and footer could look like this:  
```
Groups:
  example:
    header:
      - "This is a header for example group"
    footer:
      - "This is a footer for example group"
```

### Priority system
Since you may not want the same header and footer for everyone on your server, you can configure some per group, player or world.  
List of all possible ways you can use as well as their priority order can be seen on the following example:  
```
header:
  - "Header with priority 6"
footer:
  - "Global footer for everyone"
Groups:
  Admin:
    header:
      - "Header with priority 5"
Users:
  _NEZNAMY_:
    tagprefix: '&6&lTAB&f &a'
  Test:
    header:
      - "Header with priority 2"

per-world-settings:
  world:
    Users:
      Test:
        header:
          - "Header with priority 1"
    Groups:
      Admin:
        header:
          - "Header with priority 3"
    header:
      - "Header with priority 4"
```
Where priority 1 is highest and 6 lowest.  
Note that these properties (header and footer) are taken independently from each other. That means you can use per-world header for example, but keep the same footer everywhere without needing to copypaste footer everywhere with the same content as default footer has. This is intentional to avoid unnecessary duplicated lines of config for better readability, maintainability and a shorter file.  
In the example above everyone will have the same footer, but header will depend on world, group or username.  

# Differences when TAB is installed on bungeecord
When TAB is on bungeecord, you are able to configure per-server-settings instead of per-world. Everything else is same, just name of the config option and it's separation (per server instead of world). It is (currently) not possible to configure per world on bungeecord.