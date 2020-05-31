**Installed the plugin on bungeecord but realized that PlaceholderAPI doesn't have a jar for bungeecord ? We offer a solution.**  

# Content
* [Setting up support](#setting-up-support)
* [Verifying that you configured it correctly](#verifying-that-you-configured-it-correctly)

# Setting up support
1. Install TAB on bungeecord and **all of your bukkit servers**.
2. Install PlaceholderAPI on all bukkit servers.
3. For every bukkit server:  
Go to [advancedconfig.yml](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml) and set [`bukkit-bridge-mode`](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#bukkit-bridge-mode) to `true`. Reload the plugin using /tab reload.  

# Verifying that you configured it correctly
1. Run `/tab`. You should see a message saying "Bukkit bridge mode activated".
2. Put some PlaceholderAPI placeholder into header or footer (don't forget to install expansions) and check if it works.