# Bukkit  
Installation on bukkit is as simple as it can be. Just drop the plugin into your plugins folder and restart/reload the server. It doesn't require any other plugins to work.  
You can also run `/plugman load tab` to load the plugin while server is running.

# BungeeCord
### Do i install the plugin on proxy or all servers instead ?
Simple question, not so simple answer. You have two basic options. We will be talking about advantages of each type. Installing the plugin on both bukkit servers and bungeecord while letting bukkit version handle features as well is a terrible idea as both will try to handle the features but only one will work correctly.

## Installing the plugin on the proxy only
This is the easier method. You just put the plugin into your plugins folder, restart and you are done with installation.  
Advantages:  
* Global config file - easier to manage and change.
* Global playerlist option



## Installing the plugin on all Bukkit servers only
This is the harder method. You'll need to copy changes into every server each time you make some.  
Advantages:  
* More features
* More permission plugins to choose from
* PlaceholderAPI support*

*PlaceholderAPI can also work on bungeecord when [bukkit bridge](https://github.com/NEZNAMY/TAB/wiki/How-to-set-up-PlaceholderAPI-support-on-bungeecord) is set up.