# Bukkit/Spigot/Paper
Installation on Bukkit/Spigot/Paper is as simple as it can be. Just put the plugin into plugins folder and restart the server. You can also run `/plugman load tab` to load the plugin while server is running.  

# Krypton
Installation on Krypton is exactly the same as on Bukkit. Just put the plugin in to your plugins folder and restart the server.

If you're confused about what the hell this "Krypton" thing is, see [here](https://kryptonmc.org).

# BungeeCord
On BungeeCord, you have 2 options: **either** install TAB on the proxy server (BungeeCord), **or** all of your backend servers. As the backend server installation is explained above, we're going to focus on proxy installation here.

## Proxy installation
Put the plugin into plugins folder of the proxy server and restart it.  
**Recommended**: Install [TAB-BukkitBridge](https://www.spigotmc.org/resources/83966/) on your backend servers for PlaceholderAPI support and more.  

Advantages compared to installing on all backend servers instead:  
* Can use the [Global player list](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Global-playerlist) 
* Can use RGB colors for 1.16 clients even if backend servers are < 1.16
* Avoids a BungeeCord bug that kicks all players with message "Team already exists in this scoreboard"  
* Ability to limit what servers see the header/footer (explained further at [Behind the scenes: Why you can still see visuals on a BungeeCord sub-server where TAB isn't installed](https://github.com/NEZNAMY/TAB/wiki/Behind-the-scenes:--Why-you-can-still-see-visuals-on-a-bungeecord-subserver-where-TAB-isn't-installed))
  
Disadvantages compared to installing on all backend servers instead:  
* No [per-world player list](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Per-world-playerlist) (can be achieved by installing the plugin on all backend servers and disabling all features except the per-world player list)
* No per-world settings
* No unlimited nametag mode (see [#143](https://github.com/NEZNAMY/TAB/issues/143))

# Upgrading from the free to the premium version
Delete the free JAR and upload the premium one instead. You don't need to reset your configuration files, as all new features are in a new [premiumconfig.yml](https://github.com/NEZNAMY/TAB/wiki/premiumconfig.yml) file, which will automatically appear when the plugin is first ran.