# Content
* [About](#about)
* [Configuration](#configuration)
  * [Global settings](#global-settings)
  * [Per-world / per-server](#per-world--per-server)
  * [Per-group / per-player](#per-group--per-player)
* [Additional info](#additional-info)
  * [Additional note 1 - Not resetting on server switch](#additional-note-1---not-resetting-on-server-switch)
* [API](#api)
* [Examples](#examples)
  * [Example 1](#example-1)
  * [Example 2](#example-2)
  * [Example 3](#example-3)
  * [Example 4](#example-4)
  * [Example 5](#example-5)

# About
Minecraft feature **introduced in 1.8** showing text above and below playerlist. It cannot be displayed on 1.7 clients in any way.  
  
![](https://images-ext-2.discordapp.net/external/Jm9G7_fX8Rq4KU-Syj57W2a_leel380bZ4lmd6c0vBs/https/image.prntscr.com/image/qvuAdtgZTDeZ4IeABi8I3g.png) 

# Configuration  
| Option name | Default value | Description |
| ------------- | ------------- | ------------- |
| enabled | true | Enables / Disables the feature |
| disable-in-worlds | *List* | List of worlds where the feature should be disabled. See [Disabling features in worlds / servers](https://github.com/NEZNAMY/TAB/wiki/Disabling-features-in-worlds-%7C-servers) for more info. |
| disable-in-servers | *List* | List of servers where the feature should be disabled. See [Disabling features in worlds / servers](https://github.com/NEZNAMY/TAB/wiki/Disabling-features-in-worlds-%7C-servers) for more info. |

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

# Additional info
## Additional note 1 - Not resetting on server switch
When under a BungeeCord network and having TAB installed on backend server and switching to another server, the header/footer will not reset. This is because BungeeCord makes it look like a world switch to the client. To avoid this, you have 2 options:  
* Install TAB on BungeeCord and [disable header/footer on the server](https://github.com/NEZNAMY/TAB/wiki/Disabling-features-in-worlds-%7C-servers).
* Install another plugin that sends some, or even empty header/footer on join.

# API
*To get started with the API, see [Developer API](https://github.com/NEZNAMY/TAB/wiki/Developer-API) page.*  
  
To access this feature, you'll need to obtain `HeaderFooterManager` instance. Get it using `TabAPI.getInstance().getHeaderFooterManager()`. If this feature is disabled, the method will return `null`.  
  
To set the header and/or footer for a player, use the following:
* For just the header, use `HeaderFooterManager#setHeader(TabPlayer, String)`.
* For just the footer, use `HeaderFooterManager#setFooter(TabPlayer, String)`.
* For both the header and the footer, use `HeaderFooterManager#setHeaderAndFooter(TabPlayer, String, String)`.

To reset the header and/or footer for a player back to their original values, use the following:
* For just the header, use `HeaderFooterManager#resetHeader(TabPlayer, String)`.
* For just the footer, use `HeaderFooterManager#resetFooter(TabPlayer, String)`.
* For both the header and the footer, use `HeaderFooterManager#resetHeaderAndFooter(TabPlayer, String, String)`.

# Examples
## Example 1
Configuration by Technofied#2823.  
![](https://i.imgur.com/UKDsFfh.png)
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
## Example 2 
Configuration by LilSadPanda#9989.  
Make sure to download [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) and all required expansions and put the custom animation in your animations.yml. This also requires UTF-8 encoding of the config.yml.
<br>Staff version:
<br>![](https://i.imgur.com/syN5J6P.gif)
```
  header:
    - "&r"
    - "┈  &#ff5a4f&lA&#ff5f4a&lf&#ff6445&lr&#ff6a3f&li&#ff6f3a&lC&#ff7435&lr&#ff7a2f&la&#ff7f2a&lf&#ff8425&lt&#ff8a1f&lN&#ff8f1a&le&#ff9415&lt&#ff9a0f&lw&#ff9f0a&lo&#ffa405&lr&#ffaa00&lk&r  ┈"
    - "&r&lSkyBlock"
    - "&r"
    - "%animation:gradient%"
  footer:
    - "%animation:gradient%"
    - "&r"
    - "&r%player_ping%ms &7| &7Server TPS: &r%tps%"
    - "&r%pinger_players_play.africraft.net:25565% &7| &7%server_online% players in this Server."
    - "&7Used memory:&f %memory-used% MB &7/&f %memory-max% MB"
    - "&7Time: &f%localtime_time_HH:mm:ss%"
    - ""
    - "&3&lJoin Our Discord!"
    - "&7Discord.link/AfriCraft"
```
Player version:<br>
![](https://i.imgur.com/eQBcqnc.gif)
```
  header:
    - "&r"
    - "┈  &#ff5a4f&lA&#ff5f4a&lf&#ff6445&lr&#ff6a3f&li&#ff6f3a&lC&#ff7435&lr&#ff7a2f&la&#ff7f2a&lf&#ff8425&lt&#ff8a1f&lN&#ff8f1a&le&#ff9415&lt&#ff9a0f&lw&#ff9f0a&lo&#ffa405&lr&#ffaa00&lk&r  ┈"
    - "&r&lSkyBlock"
    - "&r"
    - "%animation:gradient%"
  footer:
    - "%animation:gradient%"
    - "&r"
    - "&r%player_ping%ms &7| &7Server TPS: &r%tps%"
    - "&r%pinger_players_play.africraft.net:25565% &7| &7%server_online% players in this Server."
    - "&7Time: &f%localtime_time_HH:mm:ss%"
    - ""
    - "&3&lJoin Our Discord!"
    - "&7Discord.link/AfriCraft"
    - ""
```
```
gradient:
  change-interval: 50
  texts:
  - '┈ &#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&r ┈'
  - '┈ &#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&r ┈'
  - '┈ &#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&r ┈'
  - '┈ &#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&r ┈'
  - '┈ &#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&r ┈'
  - '┈ &#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&r ┈'
  - '┈ &#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&r ┈'
  - '┈ &#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&r ┈'
  - '┈ &#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&r ┈'
  - '┈ &#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&r ┈'
  - '┈ &#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&r ┈'
  - '┈ &#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&r ┈'
  - '┈ &#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&r ┈'
  - '┈ &#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&r ┈'
  - '┈ &#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&r ┈'
  - '┈ &#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&r ┈'
  - '┈ &#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&r ┈'
  - '┈ &#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&r ┈'
  - '┈ &#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&r ┈'
  - '┈ &#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&r ┈'
  - '┈ &#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&r ┈'
  - '┈ &#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&r ┈'
  - '┈ &#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&r ┈'
  - '┈ &#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&r ┈'
  - '┈ &#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&r ┈'
  - '┈ &#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&r ┈'
  - '┈ &#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&r ┈'
  - '┈ &#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&r ┈'
  - '┈ &#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&r ┈'
  - '┈ &#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&r ┈'
  - '┈ &#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&r ┈'
  - '┈ &#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&r ┈'
  - '┈ &#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&r ┈'
  - '┈ &#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&r ┈'
  - '┈ &#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&r ┈'
  - '┈ &#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&r ┈'
  - '┈ &#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&r ┈'
  - '┈ &#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&r ┈'
  - '┈ &#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&r ┈'
  - '┈ &#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&r ┈'
  - '┈ &#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&r ┈'
  - '┈ &#ff5c4d&m&l━&#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&r ┈'
  - '┈ &#ff5851&m&l━&#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&r ┈'
  - '┈ &#ff5554&m&l━&#ff5851&m&l━&#ff5c4d&m&l━&#ff6049&m&l━&#ff6445&m&l━&#ff6841&m&l━&#ff6c3d&m&l━&#ff7039&m&l━&#ff7336&m&l━&#ff7732&m&l━&#ff7b2e&m&l━&#ff7f2a&m&l━&#ff8326&m&l━&#ff8722&m&l━&#ff8b1e&m&l━&#ff8e1b&m&l━&#ff9217&m&l━&#ff9613&m&l━&#ff9a0f&m&l━&#ff9e0b&m&l━&#ffa207&m&l━&#ffa603&m&l━&#ffa902&m&l━&#ffa603&m&l━&#ffa207&m&l━&#ff9e0b&m&l━&#ff9a0f&m&l━&#ff9613&m&l━&#ff9217&m&l━&#ff8e1b&m&l━&#ff8b1e&m&l━&#ff8722&m&l━&#ff8326&m&l━&#ff7f2a&m&l━&#ff7b2e&m&l━&#ff7732&m&l━&#ff7336&m&l━&#ff7039&m&l━&#ff6c3d&m&l━&#ff6841&m&l━&#ff6445&m&l━&#ff6049&m&l━&#ff5c4d&m&l━&#ff5851&m&l━&r ┈'
```
## Example 3
Configuration by GalaxyVN#9985.  
Requires UTF-8 encoding and [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/).  
![](https://i.imgur.com/kGU7rOm.png)
```
  header:
    - '&6&l☁ &#e68a00S&#e58305K&#e47d0aY&#e3760fB&#e16f14L&#e06819O&#df621eC&#de5b23K &6&l☁'
    - ''
  footer:
    - ''
    - '#8a9899Welcome advanture, follow the'
    - '#8a9899guides and remember to report to'
    - '#8a9899the staff #5c6663if your find a bug.'
    - ''
    - '&2%online%&8/&2%server_max_players% ☻ &7┃ &b%localtime_time_hh:mm aa% ⌚'
    - ''
```

## Example 4
Configuration by PrinceMorii#6905 based on iterum#7588 design.  
Requires [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) and the specific expansions.  
![](https://i.imgur.com/kT4IR4b.png)
```
  header:
    - "&r&#00ECFFFruitLoop"
    - ""
    - "&#FE016E&m                     &r&#FE016E< &#A5E519&nServer Info&r &#FE016E>&r&#FE016E&m                     &r"
    - ""
    - "&#FFDB74Online:&r %online%/%server_online_maxplayers% &7&l|&r &#FFDB74Version:&r %player-version%"
    - ""
    - '&#00ABFF/Buy &7&l|&r &#00ABFF/Discord &7&l|&r &#00ABFF/Vote &7&l|&r'
    - ""
  footer:
    - ""
    - "&#FE016E&m                    &r&#FE016E< &#A5E519&nPlayer Info&r &#FE016E>&r&#FE016E&m                     &r"
    - ""
    - "&#FFDB74Hours Played:&r %statistic_hours_played%hs &7&l|&r #FFDB74Money: &r%vault_eco_balance_formatted% &7&l|&r #FFDB74Ping: &r %ping% "
    - ""
```

## Example 5
Configuration by Shinto#0355.  
Complete custom header/footer design with its own animation. Works on older versions without RGB as well. <br>
![](https://i.imgur.com/iHDVaS1.png)
```
  header:
    - ""
    - "&7❖ &6&lSynixel&7&lCraft &7❖"
    - ""
    - "&8&l| %animation:Synixel% &8&l|"
    - "&8&l| &7Rank: &e%vault-prefix% &8&l| &7TPS: &e%ping% &8&l|"
    - "&8&l| &7Version: &e1.8&7-&e1.16 &8&l|"
    - ""
    - "&8(&7❖&8)&7&m               &8(&7❖&8)&7&m               &8(&7❖&8)&7&m               &8(&7❖&8)&7&m               &8(&7❖&8)"
    - ""
  footer:
    - ""
    - "&8(&7❖&8)&7&m               &8(&7❖&8)&7&m               &8(&7❖&8)&7&m               &8(&7❖&8)&7&m               &8(&7❖&8)"
    - ""
    - "&8(&7❖&8)&7&m          &8(&7❖&8)&7&m          &8(&7❖&8)"
    - "&8&l| &estore.synixelcraft.tk &8&l|"
    - "&8&l| &eplay.synixelcraft.tk &8&l|"
    - "&8(&7❖&8)&7&m          &8(&7❖&8)&7&m          &8(&7❖&8)"
    - ""
```
```
Synixel:
  change-interval: 100
  texts:
  - "&c▁&4▂▃▄▅▆▇"
  - "&4▂&c▁&4▂▃▄▅▆"
  - "&4▃▂&c▁&4▂▃▄▅"
  - "&4▄▃▂&c▁&4▂▃▄"
  - "&4▅▄▃▂&c▁&4▂▃"
  - "&4▆▅▄▃▂&c▁&4▂"
  - "&4▇▆▅▄▃▂&c▁"
  - "&6▇▆▅▄▃▂&e▁"
  - "&6▆▅▄▃▂&e▁&6▂"
  - "&6▅▄▃▂&e▁&6▂▃"
  - "&6▄▃▂&e▁&6▂▃▄"
  - "&6▃▂&e▁&6▂▃▄▅"
  - "&6▂&e▁&6▂▃▄▅▆"
  - "&e▁&6▂▃▄▅▆▇"    
  - "&a▁&2▂▃▄▅▆▇"
  - "&2▂&a▁&2▂▃▄▅▆"
  - "&2▃▂&a▁&2▂▃▄▅"
  - "&2▄▃▂&a▁&2▂▃▄"
  - "&2▅▄▃▂&a▁&2▂▃"
  - "&2▆▅▄▃▂&a▁&2▂"
  - "&2▇▆▅▄▃▂&a▁"    
  - "&9▇▆▅▄▃▂&b▁"
  - "&9▆▅▄▃▂&b▁&9▂"
  - "&9▅▄▃▂&b▁&9▂▃"
  - "&9▄▃▂&b▁&9▂▃▄"
  - "&9▃▂&b▁&9▂▃▄▅"
  - "&9▂&b▁&9▂▃▄▅▆"
  - "&b▁&9▂▃▄▅▆▇"      
  - "&d▁&5▂▃▄▅▆▇"
  - "&5▂&d▁&5▂▃▄▅▆"
  - "&5▃▂&d▁&5▂▃▄▅"
  - "&5▄▃▂&d▁&5▂▃▄"
  - "&5▅▄▃▂&d▁&5▂▃"
  - "&5▆▅▄▃▂&d▁&5▂"
  - "&5▇▆▅▄▃▂&d▁"    
  - "&8▇▆▅▄▃▂&7▁"
  - "&8▆▅▄▃▂&7▁&8▂"
  - "&8▅▄▃▂&7▁&8▂▃"
  - "&8▄▃▂&7▁&8▂▃▄"
  - "&8▃▂&7▁&8▂▃▄▅"
  - "&8▂&7▁&8▂▃▄▅▆"
  - "&7▁&8▂▃▄▅▆▇"
```
