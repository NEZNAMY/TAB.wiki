# Content
* [About](#about)  
* [Enabling](#enabling)  
* [Creating a scoreboard](#creating-a-scoreboard)  
  * [title](#title)  
  * [lines](#lines)  
  * [display-condition](#display-condition)  
* [Chaining scoreboards](#chaining-scoreboards)
* [Announce command](#announce-command)  
* [Additional settings](#additional-settings)  
  * [Toggling the scoreboard](#toggling-the-scoreboard)  
  * [Numbers](#numbers)  
  * [Other](#other)
* [Disabling in worlds / servers](#disabling-in-worlds--servers)
* [Limitations](#limitations)
* [Examples](#examples)
  * [Example 1 - per-world scoreboards](#example-1---per-world-scoreboards)

# About
Scoreboard objective with SIDEBAR display slot.  

# Enabling
Open **config.yml** and find this section  
```
scoreboard:
  enabled: false
  toggle-command: /sb
  remember-toggle-choice: false
  hidden-by-default: false
  use-numbers: false
  static-number: 0
  delay-on-join-milliseconds: 0
  respect-other-plugins: true
  disable-in-worlds: 
    - disabledworld
```
To enable the feature, set
```
scoreboard:
  enabled: true
```

# Creating a scoreboard
Scoreboards can be created in `scoreboards` section. You can define as many scoreboards as you want. Each scoreboard can have a condition requirement, which must be met to display the scoreboard. If it's not met, the next defined scoreboard is checked and so on. If the last defined scoreboard has a condition requirement which isn't met, player won't see anything.
  
Each scoreboard defines up to 3 parameters:

## title
Title of the scoreboard.

## lines
Up to 15 lines of text. You can define more, but client won't display them.  
  
**Note:** Empty lines will be hidden. This is intentional to allow dynamic scoreboard size based on placeholder output. If you want an empty line to be displayed, set it to `" "` for example.  

## display-condition
A [condition](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Conditional-placeholders) that must be met to display this scoreboard. If it isn't met for the player, the next scoreboard's condition is checked.  

# Chaining scoreboards
When defining more than 1 scoreboard in config, the plugin will display the correct scoreboard based on conditions. Condition for each scoreboard is checked until the first match - either condition is met or not set. In other words, plugin goes through all defined scoreboards, starting with the scoreboard on top. If the scoreboard's condition is met or not set, it is displayed. If not, next defined scoreboard is checked and so on. If no suitable scoreboard is found (the last one has a condition requirement which wasn't met), none is displayed. See example from default config:  
```
  scoreboards:
    admin:
      # Only players with tab.scoreboard.admin can see this scoreboard, others will see scoreboard1
      display-condition: "permission:tab.scoreboard.admin"
      title: "Admin scoreboard"
      lines:
        - "%animation:MyAnimation1%"
        - "&6Online:"
        - "* &eOnline&7: &f%online%&7/&4%maxplayers%"
        - "* &eCurrent World&7: &f%worldonline%"
        - "* &eStaff&7: &f%staffonline%"
        - " "
        - "&6Server Info:"
        - "* &bTPS&7: %tps%"
        - "* &bUptime&7: &f%server_uptime%"
        - "* &bMemory&7: &f%memory-used%&7/&4%memory-max%"
        - "%animation:MyAnimation1%"
    scoreboard1:
      title: "Default"
      lines:
        - "%animation:MyAnimation1%"
        - "&6My Stats:"
        - "* &eKills&7: &f%statistic_player_kills%"
        - "* &eDeaths&7: &f%statistic_deaths%"
        - "* &eHealth&7: &f%health%"
        - " "
        - "&6Personal Info:"
        - "* &bRank&7: &f%group%"
        - "* &bPing&7: &f%ping%&7ms"
        - "* &bWorld&7: &f%world%"
        - "%animation:MyAnimation1%"
```
Scoreboard "admin" is checked first. If condition is not met, another scoreboard is checked and displayed in order they are defined in config.  

# Announce command
This takes priority over current scoreboard. Once the announce is over, previous scoreboard is restored.  
`/tab announce scoreboard <name> <time>`  
name - name of scoreboard to be displayed  
time - amount of seconds to display the scoreboard for

# Additional settings
## Toggling the scoreboard
`toggle-command: /sb`  
Command that can be used to toggle scoreboard for the player running the command. Players need `tab.scoreboard.toggle` permission to use it.  
**Note:** This command will not appear in command auto-complete, because it's not a real registered command. Registered commands must be defined in plugin jar directly and cannot be dynamic. If you want to solve this, you can try getting a dummy private plugin made which registers that command.  

`remember-toggle-choice: false`  
When enabled, toggling decision is saved into a file to remember it even after reloads/restarts/reconnects.  

`hidden-by-default: false`  
If enabled, scoreboard will automatically be hidden on join until toggle command is used to show it.  

## Numbers
`use-numbers: false`  
If enabled, numbers 1-15 will be used in the scoreboard. If disabled, `static-number` is shown everywhere.  

`static-number: 0`  
If use-numbers is disabled, this is number to be in all lines.  

## Other
`delay-on-join-milliseconds: 0`  
Delay in milliseconds to send scoreboard after joining.

`respect-other-plugins: true`  
When enabled, TAB will hide it's scoreboard if another plugin sent one and send it back once the other plugin's scoreboard is hidden.  

# Disabling in worlds / servers
```
scoreboard:
  disable-in-worlds:
    - disabledworld
  disable-in-servers:
    - disabledserver
```
To disable the feature in all worlds except listed ones, add `WHITELIST` keyword to the list, which will make it a list of enabled worlds / servers instead. Example:  
```
scoreboard:
  disable-in-worlds:
    - WHITELIST
    - enabledworld
```
**Note**: Disabling in servers is BungeeCord only. To make disabling in worlds work on BungeeCord, install [TAB-Bridge](https://www.mc-market.org/resources/21641) plugin on backend servers.

# Limitations
* Title is limited to 32 characters (including color codes) on <1.13.  
* Line length is limited to 26 characters (including color codes) on <1.13 (64 on lines with static text).  
* Only displays up to 15 lines.  
* No, the red numbers on the right really cannot be removed from the plugin side (a client modification is needed).  

# Examples
## Example 1 - per-world scoreboards
We will be using a condition of "equals" (=) type and check for output of `%world%` placeholder. If condition is met, player is in that worlds and scoreboard is displayed. If not, checking for next scoreboard's condition. If none of the conditions are met, display default scoreboard.  
```
scoreboard:
  scoreboards:
    # start
    scoreboard1:
      display-condition: "%world%=world1"
      title: 'Scoreboard 1'
      lines:
      - 'You are in world world1'
    # first condition didn't pass, try next
    scoreboard2:
      display-condition: "%world%=world2"
      title: 'Scoreboard 2'
      lines:
      - 'You are in world world2'
    # first two conditions didn't pass, try next
    scoreboard3:
      display-condition: "%world%=world3"
      title: 'Scoreboard 3'
      lines:
      - 'You are in world world3'
    # none of the conditions above passed, display default scoreboard
    default:
      title: 'Default scoreboard'
      lines:
      - 'You are not in any of the worlds listed above'
```

## McMMO Scoreboard by Wisdom#1500
Adds various skill-levels with icons to your sideboard. You can also add this to your [header/footer](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Header-&-Footer) of course.
Requires [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/). <br>
![](https://i.imgur.com/6TwM8X8.png)
```
- "&c⚔ %mcmmo_level_swords% &f| &6⤜► %mcmmo_level_archery% &f| &e⛏ %mcmmo_level_mining% &f| &a❀ %mcmmo_level_herbalism% &f| &b/! %mcmmo_level_fishing% &f| &9⇮ %mcmmo_level_woodcutting% &f| &5Ɑ– %mcmmo_level_excavation%"
```