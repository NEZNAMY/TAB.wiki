# Content
* [About](#about)
* [Enabling](#enabling)
* [Configuration](#configuration)
  * [Defining bossbars](#defining-bossbars)
    * [style](#style)
    * [color](#color)
    * [progress](#progress)
    * [text](#text)
  * [Using bossbars](#using-bossbars)
    * [Permanent bossbars](#permanent-bossbars)
    * [Per-world / per-server bossbars](#per-world--per-server-bossbars)
    * [Announce command](#announce-command)
    * API
  * [Additional settings](#additional-settings)
* [Limitations on <1.9](#limitations-on-19)
* [1.8 vs 1.9 bossbar](#18-vs-19-bossbar)
  * [Background](#background)
  * [Execution by plugins](#execution-by-plugins)
  * [Execution by TAB](#execution-by-tab)

# About
![](https://images-ext-2.discordapp.net/external/0H5v5gcK12jm-O_kljlx-iYdJ1Q3wBsY_Dch7Jr_aAk/https/image.prntscr.com/image/x4VewIuiRwO-XLGTvDxfWw.png)  
Bars with text on top of the screen originally designed to display health of ender dragon & wither, but plugins found another use for it. In 1.9 mojang added a packet dedicated to displaying text without requiring an entity.  

# Enabling  
To enable this feature, open **bossbar.yml** and set  
`bossbar-enabled: true`.  
  
# Configuration
## Defining bossbars
```
bars:
  MyBossbar:
    style: "PROGRESS"
    color: "%animation:barcolors%"
    progress: "100"
    text: "&fWebsite: &bwww.domain.com"
```
Every bossbar line has 4 properties:  

### style
Type of bossbar division. Only visible on 1.9+ clients.  
You can choose from 5 styles: **PROGRESS**, **NOTCHED_6**, **NOTCHED_10**, **NOTCHED_12** and **NOTCHED_20**  
![](https://images-ext-1.discordapp.net/external/yMuJNksnulOd_ZtI3yGw6CaQhon-ewVHsqaMzT8RcGk/https/image.prntscr.com/image/FzWSvsalTW6YVRPPK3oa9g.png)  
These were defined by mojang, no other options are available. Other plugins using bukkit API to send bossbars may be using different names, but it's the same afterall.  
  
  
### color
Color of bossbar. Only visible on 1.9+ clients. Old clients will see it purple.  
You can choose from 7 colors: **BLUE**, **GREEN**, **PINK**, **PURPLE**, **RED**, **WHITE** and **YELLOW**  
![](https://images-ext-2.discordapp.net/external/MwNGvtNT0vspb_xiGUyx_WQNayvSmb8h0Sk4W7Vxfoc/https/image.prntscr.com/image/fM7kq5XIRCiTN5n-ffpNyA.png)  
These were defined by mojang, no other options are available.  
  
  
### progress
A number from 0 to 100. Accepts decimals. Using values higher than 100 will result in visual glitch.  
![](https://images-ext-2.discordapp.net/external/CI5DARupj7NJwudPkm385idBe-phaZ3DMKwgYCvd78s/https/image.prntscr.com/image/2qWvKABwSAWWEWSsFm8oYw.png)  
If you want to show the progress of a placeholder's value based on a maximum value, you can use the [Math Expansion](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders#math) from PlaceholderAPI and use a placeholder like this one: `%math_{placeholder_current_value}/{placeholder_max_value}*100%` or simply `%math_{placeholder_current_value}/<max_value>*100%` if you have a fixed max value.  
Note: Replace the placeholders within the {} by what they should be and keep the {} instead of the %%, for the <max_value> you have to remove the <> and replace it by the max amount that you want, for example `%math_{player_health}/20*100%`.
  
  
### text
Text of the bossbar.  

**All 4 properties support placeholders. This includes animations, which can be used to create changing text using a slow animation for example.**

In the next example, the bossbar text will switch between the four texts we added in our animation:
**animations.yml**
``` 
animations:
  bossbarText:
    change-interval: 10000
    texts:
      - "&avote.domain.com"
      - "&a&nvote.domain.com"
      - "&5vote.domain.com"
      - "&5&nvote.domain.com"
``` 
**bossbar.yml**
```
bars:
  MyBossbar:
    style: "PROGRESS"
    color: "BLUE"
    progress: "100"
    text: "%animation:bossbarText%"
``` 

You can also use some level progress placeholder in bossbar progress to make it look even better.   

## Using bossbars
There are 3 ways to display a bossbar  

### Permanent bossbars
```
default-bars:
  - MyBossbar
  - MyBossbar2
```
These bars are visible all the time if their display condition is met.  
If you don't want any permanently visible bossbars, set it to `default-bars: []`.  

### Per-world / per-server bossbars
```
per-world:
  testworld: 
    - "testbar1"
    - "testbar2"
```
Where `testworld` is a name of world where the bossbars should be visible and `testbar1` with `testbar2` are bossbars visible only in that world.  
  
**Note:** per-world works as per server on bungeecord. Simply put names of servers into per-world category. This is due to universal file so I don't need to create another one just for bungeecord with a single word changed.  

### Announce command
`/tab announce bar <name> <time>`  
`name` is name of bossbar defined in bossbar.yml, `time` is length of display time in seconds.  

When using a bossbar announcement, you have a new placeholder available: `%countdown%` that shows remaining time of the announce in seconds.  

## Additional settings
`bossbar-toggle-command: /bossbar`  
A command to toggle bossbar visibility for player running the command.  

`permission-required-to-toggle: false`  
If enabled, `tab.togglebar` permission is required to perform `bossbar-toggle-command`.

`remember-toggle-choice: false`  
If enabled, disabling bossbar using `bossbar-toggle-command` is remembered between reloads and restarts.  

# Limitations on <1.9
* **Will not display at all if TAB is installed on bungeecord** (bungeecord is missing entity packets needed to make it work)
* Doesn't offer color and style features.  
* Has a visual bug if you set the progress to 50% or less (client sided bug).  
* Only one line can be displayed at a time.  
* You can see the fog if you don't disable particles in options.  
* Text length is limited to 64 characters on <1.7  
* May not be visible when looking at blocks  
  
# 1.8 vs 1.9 bossbar
The way of displaying information in bossbar is completely different on 1.8 and 1.9+. Here you can find out why.  

## Background
Server owners have always been looking for ways to display information. Another way they discovered is by spawning a fake ender dragon / wither, making it invisible, giving it custom name and teleporting it near player. This way, however, has several flaws explained on [Limitations page](https://github.com/NEZNAMY/TAB/wiki/Limitations#boss-bar-on-19). As of 1.9, mojang decided to add a packet purely for displaying text without requiring an entity. They also added options to set color and style of the bossbar.  

## Execution by plugins
With introduction of 1.9 bossbar which is much easier to use, plugins have switched over to that method. However, this feature cannot be used for <1.9 clients as the feature did not exist back then. For this reason you can see some bossbar plugins saying "supports 1.9 and higher" as they don't want to mess with entities.

## Execution by TAB
TAB will attempt to display 1.9 bossbar whenever possible, entity otherwise. 1.9+ clients will always see 1.9 bossbar (even on a 1.8 server thanks to viaversion api). <1.9 clients will see an invisible entity. On bungeecord, however, <1.9 clients won't see anything as bungeecord did not implement entity packets required to make it work.