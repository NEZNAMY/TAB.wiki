![](https://images-ext-1.discordapp.net/external/YlGPCRDJVeZZI0TPWmVBKyHszxSkjatmclyqUThvTz8/https/image.prntscr.com/image/jcETUzVQQYqectQ2aI4iqQ.png)

## Configuration
Open **config.yml** and find this section:
```
classic-vanilla-belowname:
  enabled: true
  number: "%health%"
  text: "Health"
```
This feature automatically appears on all player entities when enabled. **Therefore, it is not possible to only display it on some players or not display it on NPCs**.  
The line is formatted as **white number + space + text**, where the text must be same on all players. Therefore, it doesn't support placeholders with player-specific output such as a faction. Only the number can be per-player.

## Additional Info
The feature is affected by nametag visibility rule. This means that when nametag is set to invisible, belowname will be invisible as well. This is important to know, especially when enabling [unlimited nametag mode](https://github.com/NEZNAMY/TAB/wiki/config.yml#unlimited-nametag-prefix-suffix-mode) which makes nametags invisible so it can display armor stands instead. To make it visible again, configure belowname property for your groups again (for example by running `/tab group _OTHER_ belowname <text>`).  

As you can see, options are very limited. All of these limits can be bypassed by enabling [unlimited nametag mode](https://github.com/NEZNAMY/TAB/wiki/config.yml#unlimited-nametag-prefix-suffix-mode) and configuring belowname property for your groups (for example by running `/tab group _OTHER_ belowname <text>`).  