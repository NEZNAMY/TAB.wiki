# Content
* [Requirements](#requirements)
* [Supported server software and versions](#supported-server-software-and-versions)  
* [Supported features per platform](#supported-features-per-platform)  
* [Supported java versions](#supported-java-versions)  
* [Compatibility issues](#compatibility-issues)  

# Requirements
TAB does not depend on any other plugins.

# Supported server software and versions
<table>
    <thead>
        <tr>
            <th>Software type</th>
            <th>Software name</th>
            <th>Supported versions</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=3>Vanilla</td>
            <td rowspan=1><a href="https://getbukkit.org/">Bukkit</a> & forks</td>
            <td>✔ (1.5 - 1.19.4)</td>
        </tr>
        <tr>
            <td rowspan=1><a href="https://www.spongepowered.org/">Sponge</a></td>
            <td>✔ (1.9 - 1.16.5)*</td>
        </tr>
        <tr>
            <td rowspan=1><a href="https://kryptonmc.org/">Krypton</a></td>
            <td>✔ (only latest)**</td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td rowspan=2>Modded</td>
            <td rowspan=1><a href="https://fabricmc.net">Fabric</a></td>
            <td>❌ (will be added in 4.0.0)</td>
        </tr>
        <tr>
            <td rowspan=1><a href="https://minecraftforge.net">Forge</a></td>
            <td>❌</td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td rowspan=4>Hybrid</td>
            <td rowspan=1><a href="https://cyberdynecc.github.io/Thermos/index">Thermos</a> & forks</td>
            <td>✔ (1.7.10)</td>
        </tr>
        <tr>
            <td rowspan=2><a href="https://mohistmc.com/">Mohist</a> / <a href="https://magmafoundation.org/">Magma</a> / <a href="https://catmc.org/">CatServer</a></td>
            <td>1.12.2 ✔</td>
        </tr>
        <tr>
            <td>1.16.5 ✔</td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td rowspan=2>Proxies</td>
            <td rowspan=1><a href="https://ci.md-5.net/job/BungeeCord/">BungeeCord</a> & forks</td>
            <td>✔ (only latest)**</td>
        </tr>
        <tr>
            <td rowspan=1><a href="https://www.velocitypowered.com/">Velocity</a></td>
            <td>❌ (not ready for production)</a></td>
        </tr>
    </tbody>
</table>
*Due to a bug in Sponge 7, it cannot coexist in the same jar with classes compiled with Java higher than 8, which is required by some other platforms. To get the plugin to run on Sponge 7, you will need to do one of the following:  
  
* Compile the plugin yourself and use the jar from `sponge7/build/libs`, which only contains sponge support instead of the universal jar from `jar/build/libs`.
* Unzip the plugin jar, go to `me/neznamy/tab/platforms/` and delete everything except `sponge7`.
  
  
**Latest does not mean the plugin only supports one version or build, but is made to support the latest. If an update with breaking changes is released, plugin is updated for it and will no longer work on older versions before the break.  
  
# Supported features per platform
| Feature \ Platform | Bukkit / Hybrid | Sponge 7 | Sponge 8 | BungeeCord | Velocity | Krypton |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| [Belowname](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Belowname) | ✔ | ✔ | ✔ | ✔ | ✔ (via [Bridge](https://builtbybit.com/resources/tab-bridge.21641/)) | ✔ |
| [BossBar](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Bossbar) | ✔ | ✔ | ✔ | ✔ (1.9+) | ✔ (1.9+) | ✔ |
| [Global Playerlist](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Global-playerlist) | ❌ | ❌ | ❌ | ✔ | ✔ | ❌ |
| [Header/Footer](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Header-&-Footer) | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| [Layout](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Layout) | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| [Nametags](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Nametags) & [Sorting](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Sorting-players-in-tablist) | ✔ |  ❗ | ✔ | ✔ |  ❗ (via [Bridge](https://builtbybit.com/resources/tab-bridge.21641/)) | ✔ |
| [Per world playerlist](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Per-world-playerlist) | ✔ | ❌ | ❌ | ❌ | ❌ | ❌ |
| [Pet name fix](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Pet-name-fix) | ✔ | ❌ | ✔ | ✔ (via [Bridge](https://builtbybit.com/resources/tab-bridge.21641/)) | ✔ (via [Bridge](https://builtbybit.com/resources/tab-bridge.21641/)) | ❌ |
| [Ping Spoof](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Ping-Spoof) | ✔ | ❌ | ✔ | ✔ | ❌ | ✔ |
| [Scoreboard](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Scoreboard) | ✔ | ✔ | ✔ | ✔ | ✔ (via [Bridge](https://builtbybit.com/resources/tab-bridge.21641/)) | ✔ |
| [Spectator fix](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Spectator-fix) | ✔ | ❌ | ✔ | ✔ | ❌ | ✔ |
| [Tablist names](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Tablist-name-formatting) | ✔ |  ❗ | ✔ | ✔ |  ❗ | ✔ |
| [Yellow Number](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Yellow-number) | ✔ | ✔ | ✔ | ✔ | ✔ (via [Bridge](https://builtbybit.com/resources/tab-bridge.21641/)) | ✔ |
| [Unlimited Nametags](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-nametag-mode) | ✔ | ❌ | ✔ | ✔ (via [Bridge](https://builtbybit.com/resources/tab-bridge.21641/)) | ✔ (via [Bridge](https://builtbybit.com/resources/tab-bridge.21641/)) | ✔ |
  
✔ = Fully functional  
 ❗ = Anti-override missing  
❌ = Completely missing  
  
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