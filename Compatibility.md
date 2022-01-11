# Content
* [Requirements](#requirements)
* [Optional Dependencies](#optional-dependencies)
* [Supported server versions](#supported-server-versions)  
* [Supported platforms](#supported-platforms)  
  * [Classic servers](#classic-servers)
  * [Modded servers](#modded-servers)
  * [Hybrid servers](#hybrid-servers)
  * [Other servers](#other-servers)
  * [Proxies](#proxies)
* [Supported java versions](#supported-java-versions)  
* [Reloading the plugin](#reloading-the-plugin)  
* [Compatibility issues with other plugins](#compatibility-issues-with-other-plugins)  

# Requirements
The only requirement to run the plugin is Java 8. TAB does not have any direct dependencies on other plugins, however it can be enhanced by other plugins. More information can be found in the section below.

# Optional dependencies
The following plugins can be installed to enhance TAB's features:
- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) - Adds a lot more placeholders from other plugins. Only available on Bukkit (and BungeeCord with the [Bukkit Bridge](https://github.com/NEZNAMY/TAB/wiki/How-to-set-up-PlaceholderAPI-support-on-bungeecord))
- [LuckPerms](https://luckperms.net) - For permission and group management.
- [Vault](https://www.spigotmc.org/resources/vault.34315/) - For permission and group management. Only available on Bukkit.
- [UltraPermissions](https://www.spigotmc.org/resources/ultra-permissions.42678/) - For permissions and group management. Only available on Bukkit and BungeeCord.
- [Essentials](https://www.spigotmc.org/resources/essentialsx.9089/) - For determining whether a player is AFK. Only available on Bukkit.
- [Lib's Disguises](https://www.spigotmc.org/resources/libs-disguises-free.81/) - For determining collisions and whether nametags should be visible for disguised players. Only available on Bukkit.
- [ViaVersion](https://www.spigotmc.org/resources/viaversion.19254/) - For determining the version that clients are running on, so features can be better supported for them.
- [ProtocolSupport](https://www.spigotmc.org/resources/protocolsupport.7201/) - Same as ViaVersion. Only available on Bukkit.
- [RedisBungee](https://www.spigotmc.org/resources/redisbungee.87700/) - For synchronising data across multiple BungeeCord proxies. Only available on BungeeCord.

# Supported server versions
The plugin supports all versions from **1.5.x** to **1.18.1**.

# Supported platforms
## Classic servers
* [Bukkit](https://getbukkit.org/) / [Spigot](https://hub.spigotmc.org/jenkins/job/BuildTools) ✔
* [Sponge](https://www.spongepowered.org/) ✖

## Modded servers
* [Fabric](https://fabricmc.net) ✖
* [Forge](https://minecraftforge.net) ✖

## Hybrid servers
* [Mohist](https://mohist.red/) ✔
* [Magma](https://magmafoundation.org/) ✔
* [Thermos](https://cyberdynecc.github.io/Thermos/index) & forks ✔

## Other servers
* [Krypton](https://kryptonmc.org) ✔

## Proxies
* [BungeeCord](https://ci.md-5.net/job/BungeeCord/) ✔
* [Velocity](https://www.velocitypowered.com/) ⚠ (most features are **missing** due to lack of API ([Belowname](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Belowname), [Nametags](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Nametags) / [Sorting](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Sorting-players-in-tablist), [Ping Spoof](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Ping-Spoof), [Scoreboard](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Scoreboard), [Spectator fix](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Spectator-fix), [Yellow number](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Yellow-number)) and the rest is unstable)  

# Supported Java versions
TAB is compiled with **Java 8** and should support all versions above it. It was tested and worked fine on **Java 17** as well.

# Reloading the plugin
TAB supports all possible ways of reloading it. This includes:  
* /tab reload ✔
* /plugman reload tab ✔ (For if you want to update the plugin while server is running. Bukkit only)
* /reload ✔ (Not recommended due to other plugins not supporting it. Bukkit only)

# Compatibility issues with other plugins
* **Glow plugins** will fail to apply glow color correctly. Check [How to make the plugin compatible with glow plugins](https://github.com/NEZNAMY/TAB/wiki/How-to-make-TAB-compatible-with-glow-plugins) for more information.
* **[Tablisknu](https://forums.skunity.com/resources/tablisknu.727/)** (skript addon) prevents TAB from working (sorting & nametags).
* **SkBee** (skript addon) sends empty scoreboard, causing TAB's to not show sometimes.
* **ViaVersion on BungeeCord** - This results in losing all advantages coming from TAB knowing client's real version. When TAB is on your backend server, there's no ViaVersion to hook into, and when on BungeeCord, ViaVersion changes the version field to match the backend server's. These new issues include, but are not limited to:
  * Nametag prefix/suffix being cut to 16 characters, even for 1.13+ clients  
  * Scoreboard lines limited to ~26 characters, even for 1.13+ clients  
  * Scoreboard lines limited to 14 characters, even for < 1.13 clients  
  * Scoreboard lines might be out of order
  * RGB colors displaying as legacy colors for 1.16+ clients 
  
  The more versions between client and server version, the more of these you will experience.  
  Solution is to install viaversion on backend servers instead of bungeecord.  
  
  
Found an (in)compatibility not mentioned above? Let us know by opening a ticket on our [Discord](https://discord.gg/EaSvdk6).