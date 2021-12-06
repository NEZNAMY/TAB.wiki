# Content
* [About](#about)  
* [Enabling](#enabling)  
* [Configuration](#configuration)  
* [Additional info](#additional-info)  
* [Limitations](#limitations)  

# About
Automatically adding spaces between name and suffix for pixel-perfect tabsuffix alignment for all players.  
![](https://media.discordapp.net/attachments/737032854923640933/812839735143825448/8b70c9872b8926fee76c403a1deefad5ce39e476.png)  

# Enabling
To enable this feature, open **config.yml** and set  
```
tablist-name-formatting:
  enabled: true
  align-tabsuffix-on-the-right: true
```

# Configuration
Now, tabsuffix of players should be perfectly aligned, just like with [Yellow number](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Yellow-number), but with no limits. It is recommended to disable it (`yellow-number-in-tablist: enabled: false`) (unless you want both which doesn't make sense since you can put it all into tabsuffix).  
The only thing left is to configure some tabsuffix. If you want to have some suffix but not have it aligned, configure it as a part of `customtabname` (don't forget a name placeholder such as %player% so you don't lose player names).  
  
# Additional info
This feature does not support relational placeholders. This means that they are not replaced and their raw format is used to calculate width. This is not a problem with placeholders that return output of the same **visible** length (ignoring colors) for all players (such as those from factions %rel_factionsuuid_relation_color%), but will result in text not being aligned if using placeholders with output of different **visible** length (ignoring colors). This is simply because text widths are calculated globally, not for each player's view. Support can be added, but it's complicated, so it's not currently supported. If you want to check the progress on this topic, check [issue #347](https://github.com/NEZNAMY/TAB/issues/347)

# Limitations
This feature does not support custom fonts (such as from resource packs or enabling unicode in client settings). There is no way to detect what is client using, therefore support will never be added.  