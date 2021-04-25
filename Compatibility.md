# Content
* [Requirements](#requirements)
* [Supported server versions](#supported-server-versions)  
* [Supported platforms](#supported-platforms)  
  * [Classic servers](#classic-servers)  
  * [Modded servers](#modded-servers)  
  * [Proxies](#proxies)  
* [Supported java versions](#supported-java-versions)  
* [Reloading the plugin](#reloading-the-plugin)  
* [Compatibility issues with other plugins](#compatibility-issues-with-other-plugins)  

# Requirements
The only requirement to run the plugin is Java 8 and higher. It requires no other plugins to run.

# Supported server versions
The plugin supports all versions from _**1.7.x to 1.16.x**_.  
It **will** require an update for 1.17 support once it's out. No need to spam me when the time comes, I know it.  

# Supported platforms
## Classic servers
* [Bukkit](https://getbukkit.org/) / [Spigot](https://hub.spigotmc.org/jenkins/job/BuildTools) ✔  
* [Sponge](https://www.spongepowered.org/) ✖  

## Modded servers
* [Mohist](https://mohist.red/) ✔  
* [Magma](https://magmafoundation.org/) ✔  
* [Thermos](https://cyberdynecc.github.io/Thermos/index) & forks ✔  

## Proxies
* [BungeeCord](https://ci.md-5.net/job/BungeeCord/) ✔  
* [Velocity](https://www.velocitypowered.com/) ✖

# Supported java versions
TAB is compiled with Java 8 and should support all versions above it.  

# Reloading the plugin
TAB supports all possible ways of reloading it. This includes:  
* /tab reload ✔
* /plugman reload tab ✔ (good if you want to update the plugin while server is running)
* /reload ✔ (not recommended due to other plugins not supporting it)

# Compatibility issues with other plugins
* **Glow plugins** will fail to apply glow color correctly. Check [How to make plugin compatible with glow plugins](https://github.com/NEZNAMY/TAB/wiki/How-to-make-TAB-compatible-with-glow-plugins) for more info.
* **Nickname plugins** will fail to modify player's name in nametag and tablist. Check [How to make plugin compatible with nick plugins](https://github.com/NEZNAMY/TAB/wiki/How-to-make-TAB-compatible-with-nick-plugins) for more info.
* **[Nameplates](https://www.spigotmc.org/resources/nameplates-»-completely-unique-customization-mechanic.84797/)** prevents TAB from applying tablist prefix/suffix to players.  
* **[Tablisknu](https://forums.skunity.com/resources/tablisknu.727/)** (skript addon) prevents TAB from working (sorting & nametags).
* **per-world-playerlist** might conflict with other plugins hiding players, looking forward to fix this in the future
* **ViaVersion on bungee** - This results in losing all advantages coming from TAB knowing client's real version. When TAB is on bukkit there's no VV to hook into and when on bungee, viaversion changes version field to match the specific server's. These new issues include, but are not limited to:
  * nametag prefix/suffix being cut to 16 characters even for 1.13+ clients  
  * scoreboard lines limited to ~26 characters even for 1.13+ clients  
  * scoreboard lines limited to 14 characters for <1.13 clients  
  * RGB colors displaying as legacy colors for 1.16 clients  
  
  The more versions between client and server version, the more of these you will experience.  
  Solution is to install viaversion on backend servers instead of bungeecord.  
  
  
Found and (in)compatibility not mentioned above? Let me know.