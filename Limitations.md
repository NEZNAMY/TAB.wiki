The part we don't like, but must accept. Knowing these in advance can help prevent headaches.  

# Content
* [Name Tags](#name-tags)  
* [Belowname](#belowname)  
* [Bossbar on <1.9](#boss-bar-on-19)  
* [Yellow number](#yellow-number)  
* [Scoreboard](#scoreboard)  
* [Aligned tabsuffix](#aligned-tabsuffix)  

## Name Tags  
* Prefix/suffix length is limited to 16 characters (including color codes) on <1.13.  
* Name cannot be effectively changed and plugin doesn't offer it.  
* Since 1.13 the name can only have one code. That is either color or magic code (such as &4 or &l), but not both.  
* Name does not support RGB codes

**Bypass (not available on bungeecord)**: enable [unlimited nametag mode](https://github.com/NEZNAMY/TAB/wiki/config.yml#unlimited-nametag-prefix-suffix-mode)  


## Belowname  
* The format is a **white number + space + text**.  
* The text is same on all players, therefore cannot be personalized (such as player's faction). Only the number can be per-player.  
* Color of the number doesn't seem to be configurable.  
* It appears on all entites of player type. **This includes player NPCs.**  
* Text length is limited to 32 characters on <1.13

**Bypass (not available on bungeecord)**: enable [unlimited nametag mode](https://github.com/NEZNAMY/TAB/wiki/config.yml#unlimited-nametag-prefix-suffix-mode) and use belowname property instead (run `/tab group _OTHER_ belowname &c%health% Health` to apply for all groups).  


## Boss bar on <1.9
* **Will not work at all if TAB is installed on bungeecord** (bungeecord is missing entity packets needed to make it work)
* Doesn't offer color and style features.  
* Has a visual bug if you set the progress to 50% or less (client sided bug).  
* Only one line can be displayed at a time.  
* You can see the fog if you don't disable particles in options.  
* May not be visible when looking at blocks


## Yellow-Number  
Only supports two types: a yellow number and hearts. Nothing else. Color cannot be changed, only the value.  
**Bypass**: Get [premium version](https://www.mc-market.org/resources/14009/) and enable [allign-tabsuffix-on-the-right](https://github.com/NEZNAMY/TAB/wiki/premiumconfig.yml#allign-tabsuffix-on-the-right). Tabsuffix will now display on the right simulating the effect.  

## Scoreboard  
* Title is limited to 32 characters (including color codes) on <1.13.  
* Line length is limited to 26 characters (including color codes) on <1.13 (64 on lines with static text).  
* Only displays up to 15 lines.  
* No, the red numbers on the right really cannot be removed from the plugin side (a client modification is needed).  

## Aligned tabsuffix
* The feature does not and will never support custom fonts and resource packs. "Force unicode font" setting in client options must be disabled as well.  