# About
This is a collection of random information about the plugin not bound to any specific feature or function.

# Content
* [Bedrock compatibility](#bedrock-compatibility)
* [Updating the plugin](#updating-the-plugin)
* [Vanish detection](#vanish-detection)

# Bedrock compatibility
It is job of plugin allowing bedrock clients to connect (probably Geyser) to correctly translate all packets. If you are experiencing an issue on bedrock but not java, it is not an issue in TAB code.  
  
Currently, TAB does check for bedrock clients only for 1 function:  
* Displaying scoreboard numbers as 1-15 instead of all 0 even if it's set to all 0, because lines would not be ordered correctly.  
  
For TAB to properly detect player as a bedrock player, floodgate and TAB must be installed on the same server instance.

# Updating the plugin
Updating the plugin is always as simple as replacing old jar with the new one.  

If any changes to configuration are made (changed / removed / added), TAB will automatically convert your existing configuration files to the latest format (most notably 2.9.2 -> 3.0.0, but any other changes as well).  

Downgrading is completely unsupported, as old plugin version cannot know what the future config format is / will be. There is no reason for downgrading anyway.  

# Vanish detection
Although TAB does not manage player vanishing in any way, it checks for vanish status for features to be properly compatible. At the moment, vanishing detection is used for:  
* %vanished% placeholder (used for internal functionality, but can be used to display vanish statuc if one wants to)
* %online%, %serveronline% and %worldonline% will not count vanished players
* [Aligned tabsuffix](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Aligned-Tabsuffix) uses it to make sure it doesn't add extra spaces due to vanished players people cannot see (unless player can see vanished players, see below)
* [Global playerlist](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Global-playerlist) takes over the tablist, causing vanish plugins to fail to remove player from tablist, vanish check will make TAB remove vanished players
* Vanished players do not appear in [Layout](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Layout) (unless configured to show them)
  
Permission `tab.seevanished` allows players to:  
* See vanished players in [Global playerlist](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Global-playerlist).
* Makes [Aligned tabsuffix](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Aligned-Tabsuffix) count for vanished players when applying spaces for alignment.  
  
At the moment, it does **not** allow players to see vanished players in [Layout](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Layout).  
  
For a player to be detected, at least one condition must be met:  
* When TAB is installed on BungeeCord, PremiumVanish is installed as well and PV says player is vanished, player is considered vanished.
* Player has to have `vanished` metadata flag set to `true`. Most, if not all vanish plugins do this, including, but not limited to CMI, Essentials, SuperVanish, PremiumVanish and probably more. If TAB is installed on BungeeCord, [Bridge](https://builtbybit.com/resources/21641) must be installed on backend servers to forward vanish status to the proxy.