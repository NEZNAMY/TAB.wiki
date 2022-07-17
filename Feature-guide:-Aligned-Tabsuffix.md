# Content
* [About](#about)  
* [Enabling](#enabling)  
* [Configuration](#configuration)  
* [Limitations](#limitations)  

# About
Automatically adding spaces between name and suffix for pixel-perfect tabsuffix alignment for all players.  
![](https://media.discordapp.net/attachments/737032854923640933/812839735143825448/8b70c9872b8926fee76c403a1deefad5ce39e476.png)  
![image](https://user-images.githubusercontent.com/6338394/179423327-06b6e410-8580-4c14-b267-ce2f0fb58686.png)  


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

# Limitations
This feature does not support custom fonts (such as from resource packs or enabling unicode in client settings). There is no way to detect what is client using, therefore support will never be added.  