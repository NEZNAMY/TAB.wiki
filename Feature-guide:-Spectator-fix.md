# Before              After
![](https://images-ext-1.discordapp.net/external/8-aEZhllVn5jd7GA9Ma5HP9fumHbx-RRrZdFkRgPhEA/https/image.prntscr.com/image/dOkiRv9XT6CTpQ_bWv9fAw.png) ![](https://images-ext-2.discordapp.net/external/Le9TYu2xM2UzMdXdpHuqrMwzjUfE-h4RHwu_UVfVDDs/https/image.prntscr.com/image/LO8nK9KeRpipXfuZFajwWA.png)

# About
With the introduction of spectator gamemode in 1.8, players having it automatically appear on the bottom of tablist with transparent name and missing [Yellow number](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Yellow-number). This feature cancels gamemode change packets to spectator gamemode, cancelling this minecraft feature.

# Enabling
To enable this feature, open **config.yml** and set  
`do-not-move-spectators: true`.  
  

# Configuration
`allow-spectator-bypass-permission: false`  
When enabled, players with `tab.spectatorbypass` permission will see spectators the usual way despite this feature being enabled.  
  
# Additional notes
**Note 1:** When enabling this feature, it will not immediately take effect. Those who were in spectator gamemode will still appear that way until they change gamemode to something else and then back to spectator. Same with disabling the feature.  
  
**Note 2:** Receiving information about going spectator gamemode allows players to clip through walls. Cancelling this on self would result in inability to go through walls. To avoid this, the information will be cancelled for every player except the one going spectator gamemode. Therefore, if you change gamemode to spectator, you will still see yourself on the bottom, but no one else will (unless bypass permission is enabled and someone has it).