
This guide will explain how to solve the incompatibility with glow plugins.

# Content
* [Reason for compatibility issue](#reason-for-compatibility-issue)
* [Solution](#Solution)
* [Examples of compatible plugins](#examples-of-compatible-plugins)
* [Additional info](#Additional-info)

## Reason for compatibility issue
Glow plugins use the player's name tag prefix in order to control the glow color.  
The reason why it's not working by default is that TAB prevents any changes to the player's nametag from other plugins to make sure it works correctly.  
This means that when the glow plugin edits the player's prefix it doesn't get applied, which causes the glow color to be last color of player's prefix configured in TAB and not color set by the glow plugin.  

## Solution
The solution to get around this issue is to use the glow plugin's placeholder (if it has any).  
This placeholder has to be at the end of the player's `tagprefix` as it has to be the last color in the prefix.  
**NOTE: For Minecraft version 1.9 - 1.12 the prefix can't be longer than 14 characters due to [16 character limit](https://github.com/NEZNAMY/TAB/wiki/Limitations#name-tags) total (glow placeholder adds 2 characters - `&` and the color code)**

**Example:**
This example uses the placeholder of the [eGlow](https://www.spigotmc.org/resources/63295/) plugin  
NOTE: newer version of eGlow use TAB's API to set this value so it's no longer required to set the placeholder for eGlow.

**groups.yml**  
```
_DEFAULT_:
  tagprefix: '%vault-prefix%%eglow_glowcolor%'
```

## Examples of compatible plugins
- [eGlow](https://www.spigotmc.org/resources/63295/) (%eglow_glowcolor%) (Free)
- [CMI](https://www.spigotmc.org/resources/3742/) (%cmi_user_glow_code%) (Paid)
- ... more ?

## Additional info
- Glow plugins don't work on version lower than 1.9.4 as it wasn't implemented on earlier versions.