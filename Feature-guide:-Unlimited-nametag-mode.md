# Content
* [About](#about)  
* [Enabling](#enabling)  
* [Configuration](#configuration)  
  * [Adding more lines](#adding-more-lines)  
    * [Adding even more lines](#adding-even-more-lines)  
  * [Additional settings](#additional-settings)  
* [Additional info](#additional-info)  

# About
Minecraft's name tags have a lot of limitations, which are listed at [Limitations](https://github.com/NEZNAMY/TAB/wiki/Limitations#name-tags) page. This feature makes the nametag invisible and places invisible armor stands there instead, bypassing all limits and allowing more lines as well. These are teleported every time players move, making it nearly impossible to notice. They are fully packet based (meaning they don't exist server side) and are processed asynchronously (has NO impact on your TPS).  

# Enabling
Bukkit only - this option is not available on bungeecord.  

Open config.yml and find this section  
```
unlimited-nametag-prefix-suffix-mode:
  enabled: false
  modify-npc-names: false
  use-marker-tag-for-1-8-x-clients: false
  disable-on-boats: true
  space-between-lines: 0.22
```
To enable the feature, set
```
unlimited-nametag-prefix-suffix-mode:
  enabled: true
```
To make this work, you must have the original nametag function enabled as well. This can be done by setting  
```
change-nametag-prefix-suffix: true
```
in config.yml.

# Configuration
By default, only 1 line of text is displayed, which represents the original nametag (combination of tagprefix + customtagname + tagsuffix).  

## Adding more lines
To add more lines, you can configure `belowname` and `abovename` properties for your groups. Example:  
```
Groups:
  owner:
    abovename: "The best one"
```
  
To affect all groups that do not define that property, use `_OTHER_` group keyword instead. Example:  
```
Groups:
  _OTHER_:
    belowname: "&cHealth: %health%"
```
### Adding even more lines
If you want more than 3 lines, check out [Unlimited line count in nametag](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-line-count-in-nametag-(premium-only)).  

## Additional settings
`  modify-npc-names: false`  
When enabled, performs invisible name modification to NPCs from plugins to prevent those from taking nametag properties from online players with the same name (prefix, suffix, nametag visibility), causing these to have invisible name due to this feature making nametags invisible so it can display armor stands instead.  
  
`  use-marker-tag-for-1-8-x-clients: false`  
Taking advantage of a feature introduced in 1.8.1 allowing armor stands to have zero hitbox, making the risk of hitting an armor stand instead of player none. The problem is that all 1.8.x versions have the same protocol version, so it's not possible to know if a player is using 1.8.0 because their killaura wasn't updated for later versions. This is automatically enabled for 1.9+ clients.  
When this is enabled, 1.8.0 players will see armor stands 2 blocks higher than they're supposed to.  
When this is disabled, accidental hits of armor stands are redirected to armor stand owner, which should be impossible to notice, but some killaura-oriented servers complained they were able to notice.  
  
`  disable-on-boats: true`  
Due to an internal player location updating issue, player's visible location and server-side location do not match, causing armor stands to be out of sync when riding boats. Enabling this option will disable the feature for players riding boats to avoid this.  
  
`  space-between-lines: 0.22`  
Distance in blocks between lines. I found this value to be the most optimal.  

# Additional info
**#1** This feature makes nametag invisible so it can display armor stands instead. Visibility rule also applies to [Vanilla belowname](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Belowname), making it not display. In that case, you can just disable it as you won't see it anyway. To restore the visual, run `/tab group _OTHER_ belowname %health% Health`.  
  
**#2** As a result of armor stands being spawned on top of you for everyone, using unofficial minecraft modifications won't allow you to see your own armor stands with F5 like with vanilla nametags. If you want to see those, run `/tab ntpreview` (the command is a toggle).