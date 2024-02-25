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
  * [Additional note 5 - Visible armor stands in spectator gamemode](#additional-note-5---visible-armor-stands-in-spectator-gamemode)
  * [Additional note 6 - Position bug on Camels](#additional-note-6---position-bug-on-camels)
  * [Additional note 7 - Client-sided visual bugs](#additional-note-7---client-sided-visual-bugs)
* [API](#api)

# About
Minecraft's name tags have a lot of [limitations](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Nametags#limitations). This feature makes the nametag invisible and places invisible armor stands there instead (if you're wondering why not area effect clouds or text display, [here's why](https://www.youtube.com/watch?v=NaFw6lTt67Y)), bypassing all limits and allowing more lines as well.  
These are teleported every time players move, making it nearly impossible to notice. They are fully packet based (meaning they don't exist server side and will not stay in the map if anything goes wrong) and are processed asynchronously (has NO impact on your TPS).  
The alternate solution - riding the player - is not implemented. Regardless of potentially unsatisfactory experience, the current method (teleporting) took years to perfect and it is expected to take no less for another completely different mode. It would also result in many compatibility issues with player riding plugins and similar.    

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
_DEFAULT_:
  abovename: "Default abovename for everyone"
```

## Additional settings
| Option name | Default value | Description |
| ------------- | ------------- | ------------- |
| enabled | false | Enables / Disables the feature. Keep in mind this is an upgrade for nametag feature, so `scoreboard-teams` must be enabled as well. |
| disable-on-boats | true | Due to an internal player location updating issue, player's visible location and server-side location do not match, causing armor stands to be out of sync when riding boats. Enabling this option will disable the feature for players riding boats to avoid this. |
| disable-condition | %world%=disabledworld | A [condition](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Conditional-placeholders) that must be met for disabling the feature for players and revert back to vanilla tags. Set to empty for not disabling the feature ever. |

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
[Video showcase](https://www.youtube.com/watch?v=_yAH2qyhhQw).  
Without TAB (or without unlimited nametags) this desync issue is still present, however, nametags are rendered by the client above the character, so you don't notice it.  

## Additional note 4 - Hiding empty lines
When a line is effectively empty, it is not displayed at all. This means if a line is not configured at all, it is hidden. If a line contains a placeholder and that placeholder returned empty value and there's nothing else in the line (or only color codes), the line will also be hidden and shown again if placeholder changes value.
  
## Additional note 5 - Visible armor stands in spectator gamemode
When in spectator gamemode, the client renders invisible entities and makes them transparent. Since this feature uses armor stands, you'll see armor stands above everyone. It is not possible for the plugin to modify client code.

## Additional note 6 - Position bug on Camels
When riding a Camel (added in 1.20), player position on Bukkit-based servers is wrong and flickering, making armor stands flicker as well. This is a server-sided bug ([more info](https://gist.github.com/NEZNAMY/33c296f113fb9bf712c8710af0c91c6b)) and there is no reasonable way to avoid this on TAB's end. We will need to wait for a fix.  
A workaround is to disable the feature for players on camels using `disable-condition: "%vehicle%<-Camel"` (won't work on BungeeCord though, as the internal placeholder is not available there, you'll need to look for a PlaceholderAPI one).  

## Additional note 7 - Client-sided visual bugs
### [1.8 - 1.10.2] Flickering on sneaking
When sneaking, armor stands will appear in wrong location for a single frame.  
https://github.com/NEZNAMY/TAB/assets/6338394/534f7054-6919-46ea-a125-f025f0607dde  
  
### [1.14.x] Missing sneaking flag
On these versions, sneaking flag of armor stands is completely ignored by the client. For that reason, when player is sneaking, armor stands will be hidden entirely.  
  
# API
*To get started with the API, see [Developer API](https://github.com/NEZNAMY/TAB/wiki/Developer-API) page.*  
  
To access this feature, you'll need to obtain `UnlimitedNametagManager` instance. Get it using `TabAPI.getInstance().getNameTagManager()`. If scoreboard teams feature is disabled, the method will return `null`.  
If unlimited nametag mode is disabled, the returned object will **not** be an instance of `UnlimitedNametagManager`.  
You can merge both checks using  
```
if (TabAPI.getInstance().getNameTagManager() instanceof UnlimitedNametagManager) {
    UnlimitedNametagManager unm = (UnlimitedNametagManager) TabAPI.getInstance().getNameTagManager();
    //do stuff
}
```
Just like with prefix and suffix, you have now access to the name itself:  
* `UnlimitedNametagManager#setName(TabPlayer, String)` (using `null` value will reset it back to original)
* `UnlimitedNametagManager#getCustomName(TabPlayer)`
* `UnlimitedNametagManager#getOriginalName(TabPlayer)`
  
You can do this for any defined line. Find out which lines are defined using `UnlimitedNametagManager#getDefinedLines()` and then you can use  
* `UnlimitedNametagManager#setLine(TabPlayer, String line, String value)` (using `null` value will reset it back to original)
* `UnlimitedNametagManager#getCustomLine(TabPlayer, String line)`
* `UnlimitedNametagManager#getOriginalLine(TabPlayer, String line)`
  
You can disable this feature for specific players using
* `UnlimitedNametagManager#disableArmorStands(TabPlayer)` for disabling
* `UnlimitedNametagManager#enableArmorStands(TabPlayer)` for enabling back
* `UnlimitedNametagManager#hasDisabledArmorStands(TabPlayer)` for checking if player has disabled armor stands or not