# Bukkit/Spigot
Installation on Bukkit/Spigot/Paper is as simple as it can be. Just put the plugin into plugins folder and restart the server.  
Dynamic (re)loads at runtime such as `/plugman load tab` to load the plugin are fully supported. However, plugins hooking into TAB may break when you use plugman to reload it.

# BungeeCord
On BungeeCord, you have 2 options: **either** install TAB on the proxy server (BungeeCord), **or** all of your backend servers. As the backend server installation is explained above, we're going to focus on proxy installation here.  
  
**Warning! DO NOT install the plugin on both proxy and backend! Features will conflict!**

## Proxy installation
Put the plugin into plugins folder of the proxy server and restart it.  
  
**Recommended**: Install [TAB-Bridge](https://www.mc-market.org/resources/21641) on your backend servers for PlaceholderAPI support and more.  
  
**Note**: With BungeeCord installation use **/btab** command instead of **/tab**.  
  
Advantages of proxy installation compared to installing on all backend servers instead:  
* Can use the [Global player list](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Global-playerlist) 
* Can use RGB colors for 1.16 clients even if backend servers are <1.16
* Ability to limit what servers see the header/footer and bossbar (explained further at [Behind the scenes: Why you can still see visuals on a BungeeCord sub-server where TAB isn't installed](https://github.com/NEZNAMY/TAB/wiki/Behind-the-scenes:--Why-you-can-still-see-visuals-on-a-bungeecord-subserver-where-TAB-isn't-installed))
* Configuration files in a single place for easier editing / no need to use MySQL for syncing data
  
Disadvantages compared to installing on all backend servers instead:  
* No [per-world player list](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Per-world-playerlist) (can be achieved by installing the plugin on backend servers and disabling all features except the per-world player list)

# Updating the plugin
Updating the plugin is always as simple as replacing old jar with the new one.  

You do not need to reset your configuration files or make any manual changes to them. If any changes to configuration are made (changed / removed / added), TAB will automatically convert your existing configuration files to the latest format (most notably 2.9.2 -> 3.0.0, but any other changes as well).  

Downgrading is completely unsupported, as old plugin version cannot know what the future config format is / will be. There is no reason for downgrading anyway.  