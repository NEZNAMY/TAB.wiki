# About
This is collection if minecraft issues/bugs you may experience when using TAB, which are not TAB bugs and cannot be fixed with a plugin.  

# 1.? - 1.19.2 - NPCs in tablist
Citizens NPCs will appear in tablist for a short period of time each time you get near them. This is not caused by TAB and cannot be avoided on older versions. This is because player entities must be in tablist to be properly spawned in game, as it contains information such as player name and skin. You will get this issue with any NPC plugin and even without TAB installed. More info at [Citizens FAQ](https://wiki.citizensnpcs.co/Frequently_Asked_Questions#Why_are_NPCs_showing_up_in_the_tablist.3F).  
They may also be permanently in the tablist instead of just flashing in, depending on configuration of your NPC plugin.  
Please note that while this limit was removed in 1.19.3, NPC plugins must correctly take advantage of it.  

# 1.5.x - 1.12.x - Unwanted space
You may see unwanted space at the end of a line of text even if you didn't configure any. This is a client sided bug. To avoid it, add &r after ending bold segment (for example prefix &4&lAdmin**&r** &6).

# 1.14.x - Sneaking armor stands
Sneaking nametag effect on armor stands does not display correctly. If [Unlimited nametag mode](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-nametag-mode) is enabled, it will despawn armor stands completely when someone sneaks instead of failing to apply sneak effect.

# 1.15.x - Strikethrough and underline
Using &m (strikethrough) and &n (underline) does not work in header and last line of scoreboard.