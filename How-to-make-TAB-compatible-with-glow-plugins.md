
This guide will explain how to solve the incompatibility with glow plugins.

* [- Explanation](--Explanation)
* [- Solution](--Solution)
* [- Compatible plugins](--Compatible-plugins)
* [- Additional info](--Additional-info)

## Explanation
Glow plugins use the player's prefix in order to control the glow color.  
The reason why it's not working by default is that TAB prevents any changes to the player's scoreboard.  
This means that when the glow plugin edits the player's prefix it doesn't get applied.  
Which causes the glow color to be incorrect and use the last available color found in the player's prefix.

## Solution
The solution to get around this issue is to use the glow plugin's placeholder (if it has any).  
This placeholder has to be at the end of the player's `tagprefix` as it has to be the last color in the prefix.  
**NOTE: For Minecraft version 1.9.4-1.12.2 the placeholder has to be the 13th or 14th character**

**Example:**
This example uses the placeholder of the [eGlow](https://www.spigotmc.org/resources/63295/) plugin
```
Groups:
  _OTHER_:
    tagprefix: '%vault-prefix%%eglow_glowcolor%'
```

## Compatible plugins
- [eGlow](https://www.spigotmc.org/resources/63295/) (%eglow_glowcolor%) (Free)
- [CMI](https://www.spigotmc.org/resources/3742/) (%cmi_user_glow_code%) (Paid)
- ...

## Additional info
- Glow plugin's don't work on version lower than 1.9.4 as it wasn't implemented on earlier versions.