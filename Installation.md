# Bukkit  
Installation on bukkit is as simple as it can be. Just put the plugin into plugins folder and restart the server. You can also run `/plugman load tab` to load the plugin while server is running.  

# BungeeCord
On bungeecord you have 2 options: install it either on proxy or all backend servers. Backend server installation is explained above, let's focus on proxy installation here.  

## Proxy installation
Put the plugin into plugins folder of the proxy server and restart it.  
**Recommended**: Install [TAB-BukkitBridge](https://www.spigotmc.org/resources/83966/) on your backend servers for PlaceholderAPI support and more.  

Advantages compared to installing on all backend servers instead:  
* [Global playerlist](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Global-playerlist) feature  
* Ability to use RGB codes for 1.16 clients even if backend servers are <1.16  
* Avoid bungeecord bug kicking all players with message "Team already exists in this scoreboard"  
* Not seeing header/footer on servers where you don't want it displayed (explained further at [Behind the scenes: Why you can still see header/footer on a bungeecord subserver where TAB isn't installed](https://github.com/NEZNAMY/TAB/wiki/Behind-the-scenes:--Why-you-can-still-see-header%7Cfooter-on-a-bungeecord-subserver-where-TAB-isn't-installed))
  
Disadvantages compared to installing on all backend servers instead:  
* No [per world playerlist](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Per-world-playerlist)(can be achieved by installing the plugin on all backend servers and disabling all features except per world playerlist)  
* No per world settings  
* No unlimited nametag mode ([#143](https://github.com/NEZNAMY/TAB/issues))  

# Upgrading from free to premium version
Delete free jar and upload the premium one instead. You don't need to reset your configuration files as all new features are in a new [premiumconfig.yml](https://github.com/NEZNAMY/TAB/wiki/premiumconfig.yml) file, which will automatically be generated.