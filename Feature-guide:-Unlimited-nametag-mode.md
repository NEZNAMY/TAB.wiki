# Content
* [About](#about)  
* [Configuration](#configuration)  
  * [Defining lines](#defining-lines)  
    * [Dynamic lines](#dynamic-lines)  
    * [Static lines](#static-lines)
  * [Using lines](#using-lines)
  * [Additional settings](#additional-settings)  
* [Additional info](#additional-info)  
  * [Additional note 1 - Belowname incompatibility](#additional-note-1---belowname-incompatibility)
  * [Additional note 2 - F5 view](#additional-note-2---f5-view)
  * [Additional note 3 - Position desync](#additional-note-3---position-desync)
  * [Additional note 4 - Hiding empty lines](#additional-note-4---hiding-empty-lines)
* [API](#api)

# About
Minecraft's name tags have a lot of limitations, which are listed at [Limitations](https://github.com/NEZNAMY/TAB/wiki/Limitations#name-tags) page. This feature makes the nametag invisible and places invisible armor stands there instead (if you're wondering why not area effect clouds, [here's why](https://www.youtube.com/watch?v=6Gxm-bTE8L4)), bypassing all limits and allowing more lines as well. These are teleported every time players move, making it nearly impossible to notice. They are fully packet based (meaning they don't exist server side and will not stay in the map if anything goes wrong) and are processed asynchronously (has NO impact on your TPS).  

![image](https://user-images.githubusercontent.com/6338394/179712783-95d6cf50-d95f-406f-ba01-08d2e284e425.png)

This feature can be configured in **config.yml** under **unlimited-nametag-mode** section.  
  
If you have TAB installed on BungeeCord, you will need to install [TAB-Bridge](https://www.mc-market.org/resources/21641) on all backend servers to make it work.

# Configuration
## Defining lines
### Dynamic lines
Lines with dynamic height based on presence of other lines. Starting at usual height of nametag, adding 0.26 blocks for every visible non-empty line to build lines. To add more, simply add your own lines with any name you want into the list in position where you want it to be compared to other lines.  
Default configuration
```    
dynamic-lines:
      - abovename
      - nametag
      - belowname
      - another
```
**Note:** `nametag` keyword represents the original line - combination of tagprefix + customtagname + tagsuffix  
With the default configuration, `abovename` line will be on top and `another` on the bottom (with the same height as vanilla nametag). If `another` is not used, `belowname` will be on the bottom instead (if configured) and so on.

### Static lines
Lines with fixed height. Higher number = higher position. 0 is equal to height of vanilla nametag, 1 would be 1 block higher. Accepts decimal values. To add more, simply define more with their fixed height.  
Default configuration
```
    static-lines:
      myCustomLine: 0.66
```

## Using lines
You can use these lines in configuration like the tagprefix, tagsuffix and other properties, for example:
**groups.yml**
```yml
test:
  belowname: "belowname line"
  another: "line of text under belowname"
  myCustomLine: "my line with fixed height"
```

## Additional settings
| Option name | Default value | Description |
| ------------- | ------------- | ------------- |
| enabled | false | Enables / Disables the feature. Keep in mind this is an upgrade for nametag feature, so `scoreboard-teams` must be enabled as well. |
| use-marker-tag-for-1-8-x-clients | false | Taking advantage of a feature introduced in 1.8.1 allowing armor stands to have zero hitbox, making the risk of hitting an armor stand instead of player none. The problem is that all 1.8.x versions have the same protocol version, so it's not possible to know if a player is using 1.8.0 because their killaura wasn't updated for later versions. This is automatically enabled for 1.9+ clients. When this is enabled, 1.8.0 players will see armor stands 2 blocks higher than they're supposed to. When this is disabled, accidental hits of armor stands are redirected to armor stand owner, which should be impossible to notice, but some killaura-oriented servers complained they were able to notice. |
| disable-on-boats | true | Due to an internal player location updating issue, player's visible location and server-side location do not match, causing armor stands to be out of sync when riding boats. Enabling this option will disable the feature for players riding boats to avoid this. |
| disable-in-worlds | *List* | List of worlds where the feature should be disabled. See [Disabling features in worlds / servers](https://github.com/NEZNAMY/TAB/wiki/Disabling-features-in-worlds-%7C-servers) for more info. |
| disable-in-servers | *List* | List of servers where the feature should be disabled. See [Disabling features in worlds / servers](https://github.com/NEZNAMY/TAB/wiki/Disabling-features-in-worlds-%7C-servers) for more info. |

# Additional info
## Additional note 1 - Belowname incompatibility
This feature makes nametag invisible so it can display armor stands instead. Visibility rule also applies to [Vanilla belowname](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Belowname), making it not display. You can just disable it as you won't see it anyway. To restore the visual, run `/tab group _DEFAULT_ belowname %health% Health`.  
**Tip:** If you want to show hearts like in the tablist instead of a number, download the HealthBar expansion for PlaceholderAPI and use `%healthbar_default%` in the command instead.  
  
## Additional note 2 - F5 view
As a result of armor stands being spawned on top of you for everyone, using unofficial minecraft modifications won't allow you to see your own armor stands with F5 like with vanilla nametags. If you want to see them, run `/tab nametag preview` (the command is a toggle).  
When using a modified client, you may end up with double nametags. One of them is the vanilla one and second is using armor stands. Modified clients usually don't respect visibility rule and make nametag visible despite TAB setting it to be invisible.  
**Note:** Armor stand movement will be delayed. This is caused by ping and missing movement animation of self when moving. The delay is not visible when looking at other players (since other players animate along with armor stands).

## Additional note 3 - Position desync
When flying (and sprinting?) into view distance of another player, position of the flying player will appear in the wrong location. This is a minecraft bug that has been present for years and is still present. Armor stands, however, appear on player's real location. As a result, armor stands will not be synced with player's position for other players. Easy way to confirm this is to crouch down until you hit the ground. You will magically teleport to the correct location for other players.

## Additional note 4 - Hiding empty lines
When a line is effectively empty, it is not displayed at all. This means if a line is not configured at all, it is hidden. If a line contains a placeholder and that placeholder returned empty value and there's nothing else in the line (or only color codes), the line will also be hidden and shown again if placeholder changes value.

# API
*To get started with the API, see [Developer API](https://github.com/NEZNAMY/TAB/wiki/Developer-API) page.*  
  
To access this feature, you'll need to obtain `UnlimitedNametagManager` instance. Get it using `TabAPI.getInstance().getTeamManager()`. If scoreboard teams feature is disabled, the method will return `null`.  
If unlimited nametag mode is disabled, the returned object will **not** be an instance of `UnlimitedNametagManager`.  
You can merge both checks using  
```
if (TabAPI.getInstance().getTeamManager() instanceof UnlimitedNametagManager) {
    UnlimitedNametagManager unm = (UnlimitedNametagManager) TabAPI.getInstance().getTeamManager();
    //do stuff
}
```
Just like with prefix and suffix, you have now access to the name itself:  
* `UnlimitedNametagManager#setName(TabPlayer, String)`
* `UnlimitedNametagManager#resetName(TabPlayer)`
* `UnlimitedNametagManager#getCustomName(TabPlayer)`
* `UnlimitedNametagManager#getOriginalName(TabPlayer)`
  
You can do this for any defined line. Find out which lines are defined using `UnlimitedNametagManager#getDefinedLines()` and then you can use  
* `UnlimitedNametagManager#setLine(TabPlayer, String line, String value)`
* `UnlimitedNametagManager#resetLine(TabPlayer, String line)`
* `UnlimitedNametagManager#getCustomLine(TabPlayer, String line)`
* `UnlimitedNametagManager#getOriginalLine(TabPlayer, String line)`
  
You can disable this feature for specific players using
* `UnlimitedNametagManager#disableArmorStands(TabPlayer)` for disabling
* `UnlimitedNametagManager#enableArmorStands(TabPlayer)` for enabling back
* `UnlimitedNametagManager#hasDisabledArmorStands(TabPlayer)` for checking if player has disabled armor stands or not