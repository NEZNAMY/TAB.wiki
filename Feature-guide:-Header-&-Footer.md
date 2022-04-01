# Content
* [About](#about)
* [Enabling](#enabling)
* [Configuration](#configuration)
  * [Global settings](#global-settings)
  * [Per-world / per-server](#per-world--per-server)
  * [Per-group / per-player](#per-group--per-player)
* [Disabling in worlds / servers](#disabling-in-worlds--servers)

# About
Minecraft feature **introduced in 1.8** showing text above and below playerlist. It cannot be displayed on 1.7 clients in any way.  
  
![](https://images-ext-2.discordapp.net/external/Jm9G7_fX8Rq4KU-Syj57W2a_leel380bZ4lmd6c0vBs/https/image.prntscr.com/image/qvuAdtgZTDeZ4IeABi8I3g.png) 

# Enabling
To enable this feature, open **config.yml** and set  
```
header-footer:
  enabled: true
```

# Configuration  

## Global settings  
The example above is using this configuration:  
```
header-footer:
  header:
  - "This is the first line of header"
  - "2nd line of header"
  footer:
  - "This is the first line of footer"
  - "2nd line of footer"
```
It is the default header/footer for everyone, unless overridden in some way.
  
## Per-world / per-server
```
header-footer:
  per-world:
    <your world>:
      header:
        - "Header in specified world"
      footer:
        - "Footer in specified world"
  per-server:
    <your server>:
      header:
        - "Header in specified server"
      footer:
        - "Footer in specified server"
```

For multiple worlds/servers to share the same settings, separate them with a`;`.  
For worlds/server starting with a specified text, use `*` after shared part.  
Example:  
```
per-world:
  world1;world2:
    header:
      - "Shared header in worlds world1 and world2"
  lobby-*:
    header:
      - "Header in all worlds starting with lobby-"
```
  
**Note**: To make per-world work on BungeeCord, install the [TAB-Bridge](https://www.mc-market.org/resources/21641) plugin on your backend servers.

## Per-group / per-player
**groups.yml**
```
MyGroup:
  header:
    - "This is a header for MyGroup group"
  footer:
    - "This is a footer for MyGroup group"
per-world:
  MyWorld:
    TestGroup:
      header:
        - "Header for group TestGroup in world MyWorld"
```
Same for users, which can be configured in **users.yml**.

# Disabling in worlds / servers
```
header-footer:
  disable-in-worlds:
    - disabledworld
  disable-in-servers:
    - disabledserver
```
To disable the feature in all worlds except listed ones, add `WHITELIST` keyword to the list, which will make it a list of enabled worlds / servers instead. Example:  
```
header-footer:
  disable-in-worlds:
    - WHITELIST
    - enabledworld
```
**Note**: Disabling in servers is BungeeCord only. To make disabling in worlds work on BungeeCord, install [TAB-Bridge](https://www.mc-market.org/resources/21641) plugin on backend servers.

# Examples
## Custom header/footer by Technofied#2823, verified buyer on [Discord](https://discord.gg/EaSvdk6).
![](https://i.imgur.com/eht3diF.png)
<br>Make sure to have [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) and all the required expansions installed.
```
  header:
    - '&8&l&m      &r &#00C6FF&lD&#00C0FF&le&#00B9FF&lm&#00B3FF&lo&#00ACFF&lc&#00A6FF&lr&#009FFF&la&#0099FF&lc&#0092FF&ly&#008CFF&lC&#0085FF&lr&#007FFF&la&#0078FF&lf&#0072FF&lt&8&l&m       &r'
    - '#bdc3c7      There are #00c6ff%server_online% #bdc3c7players online    '
    - '        &8&l&m                         &r        '
  footer:
    - '        &8&l&m                         &r        '
    - '    #bdc3c7Ping: #00c6ff%player_ping%ms &f| #bdc3c7Balance: #00c6ff$%vault_eco_balance_formatted% &f| #bdc3c7TPS: #00c6ff%server_tps_1%  '
    - '&8&l&m      
```