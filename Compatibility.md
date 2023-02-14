# Content
* [Requirements](#requirements)
* [Supported server versions](#supported-server-versions)  
* [Supported platforms](#supported-platforms)  
  * [Classic servers](#classic-servers)
  * [Modded servers](#modded-servers)
  * [Hybrid servers](#hybrid-servers)
  * [Proxies](#proxies)
* [Supported java versions](#supported-java-versions)  
* [Compatibility issues](#compatibility-issues)  

# Requirements
TAB does not depend on any other plugins.

# Supported server versions
The plugin supports all versions from **1.5** to **1.19.3**.

# Supported platforms
## Classic servers
* [Bukkit](https://getbukkit.org/) / [Spigot](https://hub.spigotmc.org/jenkins/job/BuildTools) ✔
* [Sponge](https://www.spongepowered.org/) ❌ (will be added in next version - check githubu issues for a build for sponge 8)

## Modded servers
* [Fabric](https://fabricmc.net) ❌
* [Forge](https://minecraftforge.net) ❌

## Hybrid servers
* [Thermos](https://cyberdynecc.github.io/Thermos/index) ✔
* [Mohist](https://mohistmc.com/) ✔
* [Magma](https://magmafoundation.org/) ✔
* [CatServer](https://catmc.org/) ✔

*Please note that these take a long time to update to new MC versions and release builds that do not support plugins, so those are obviously not supported. Read their release notes to confirm plugin support.*  

## Proxies
* [BungeeCord](https://ci.md-5.net/job/BungeeCord/) ✔
* [Velocity](https://www.velocitypowered.com/) ❌ [(here's why)](https://gist.github.com/NEZNAMY/21c1aabe57a0a462ee175386c510fdf8)  

# Supported Java versions
TAB is compiled with **Java 8** and should support all versions above it, since Java is backwards compatible.   Plugin was tested and worked fine on **Java 17** as well and should support any and all future versions.

# Compatibility issues
* **Glow plugins** will fail to apply glow color correctly. Check [How to make the plugin compatible with glow plugins](https://github.com/NEZNAMY/TAB/wiki/How-to-make-TAB-compatible-with-glow-plugins) for more information.
* **[Tablisknu](https://forums.skunity.com/resources/tablisknu.727/)** (skript addon) prevents TAB from assigning teams (sorting & nametags).
* **SkBee** (skript addon) sends empty scoreboard, causing TAB's to not show sometimes.
* **Waterfall**'s `disable_tab_list_rewrite: true` will cause tablist to use offline UUIDs while TAB expects online uuids, causing various problems. Checking for this option is not an option either, because tablist rewrite might still be enabled despite being disabled (don't ask how, I have no idea). Set the option to `false` to avoid issues.
* **ViaVersion on BungeeCord** acts like a client-sided protocol hack, making it impossible for TAB to know player's real version and causing issues related to it. These new issues include, but are not limited to:
  * Nametag prefix/suffix being cut to 16 characters, even for 1.13+ clients  
  * Scoreboard lines limited to ~26 characters, even for 1.13+ clients  
  * Scoreboard lines limited to 14 characters, even for < 1.13 clients  
  * Scoreboard lines might be out of order
  * RGB colors displaying as legacy colors for 1.16+ clients 
  * Layout being out of order for 1.19.3+ clients
  
  The more versions between client and server version, the more of these you will experience.  
  Solution is to install viaversion on backend servers instead of bungeecord.  
* **Custom clients / resource packs** - Unofficially modified minecraft clients often tend to break things. Just Lunar client has 3 bugs that can be reproduced with TAB. Resource packs may also contain modifications you are not aware of, making things not look the way you want them to. If you are experiencing any visual issue and are using a custom client or resource pack, try it with clean vanilla client. If it works there, it's an issue with the client / resource pack and TAB cannot do anything about it.  
* **Random Spigot/BungeeCord forks** - All safe patches for improving security & performance are present in well-known public opensource projects, such as Paper, Purpur or Waterfall. Using a random overpriced closed-source (and probably obfuscated) fork from BuiltByBit may not be safe, since they likely include unsafe patches that may break compatibility with plugins in an attempt to fix things that are not broken. Before spending your entire budget on such fork, reconsider it first. Paper (and its forks) is a performance-oriented fork used by 2/3 of all MC servers worldwide, while the rest is still stuck on Spigot. It is highly unlikely your needs are so specific you need every single "improvement" anyone can come up with. If you need a feature, Purpur is a feature-oriented fork. Together with plugins you should achieve what you are looking for.