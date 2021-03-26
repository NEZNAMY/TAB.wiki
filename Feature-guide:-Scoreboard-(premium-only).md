# Content
* [About](#about)  
* [Enabling](#enabling)  
* [Creating a scoreboard](#creating-a-scoreboard)  
  * [title](#title)  
  * [lines](#lines)  
  * [display-condition](#display-condition)  
  * [if-condition-not-met](#if-condition-not-met)  
* [Using a scoreboard](#using-a-scoreboard)  
  * [default-scoreboard](#default-scoreboard)  
  * [per-world](#per-world)  
  * [announce command](#announce-command)  
  * [API](#api)
* [Additional settings](#additional-settings)  
  * [Toggling the scoreboard](#toggling-the-scoreboard)  
  * [Numbers](#numbers)  
  * [Other](#other)

# About
Scoreboard objective with SIDEBAR display slot.  

# Enabling
Open **premiumconfig.yml** and find this section  
```
scoreboard:
  enabled: false
  toggle-command: /sb
  #tab.togglescoreboard
  permission-required-to-toggle: false
  remember-toggle-choice: false
  #initially hidden until players run toggle command
  hidden-by-default: false
  #using 1-15 instead of 0s everywhere
  use-numbers: false
  static-number: 0
  disable-in-worlds: 
    - disabledworld
  #set to NONE to have no default scoreboard
  default-scoreboard: "admin"
  per-world:
    testworld: "twscoreboard"
```
To enable the feature, set
```
scoreboard:
  enabled: true
```

# Creating a scoreboard
Scoreboards can be created in `scoreboards` section.  
  
Each scoreboard defines up to 4 parameters:

## title
Title of the scoreboard.

## lines
Up to 15 lines of text. You can define more, but client won't display them.  
  
**Note:** Empty lines will be hidden. This is intentional to allow dynamic scoreboard size based on placeholder output. If you want an empty line to be displayed, set it to `" "` for example.  

## display-condition
A [condition](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Conditional-placeholders-(premium-only)) that must be met to display this scoreboard. If it isn't met for the player, the scoreboard defined in [if-condition-not-met](#if-condition-not-met) is displayed instead if it exists.  

## if-condition-not-met
Scoreboard to be displayed if [display-condition](#display-condition) is set but not met. Supports endless chaining.

# Using a scoreboard
[display-condition](#display-condition) with [if-condition-not-met](#if-condition-not-met) allow you to create scoreboard chains. A chain may consist of 1 or more scoreboards.  
  
You have up to 4 ways to start a scoreboard chain:  

## default-scoreboard
This chain is displayed by default. Current scoreboard in chain is determined by conditions. Setting it to `NONE` will result in no default scoreboard chain.  
```
scoreboard:
  default-scoreboard: "admin"
```

## per-world
Chains to be displayed if a player is in specific world. This takes priority over [default scoreboard](#default-scoreboard). If TAB is on bungeecord, this separates servers instead of worlds (still called world in the config however).  
```
scoreboard:
  per-world:
    testworld: "twscoreboard"
```

## announce command
This takes priority over both [default scoreboard](#default-scoreboard) and [per-world](#per-world). Once the announce is over, previous scoreboard is restored.  
`/tab announce scoreboard <name> <time>`  
name - name of scoreboard to be displayed  
time - amount of seconds to display the scoreboard for

## API
This takes priority over both [default scoreboard](#default-scoreboard) and [per-world](#per-world).  

Sending an existing scoreboard:  
`TABAPI.getPlayer(String name).showScoreboard(String name)`  

Sending a new scoreboard:  
`TABAPI.createScoreboard(String name, String title, List<String> lines)`  
where `name` is a name of the scoreboard which you can then use in configuration. This returns an instance of scoreboard. Send it then using  
`TABAPI.getPlayer(String name).showScoreboard(Scoreboard scoreboard)`.

# Additional settings
## Toggling the scoreboard
`toggle-command: /sb`  
Command that can be used to toggle scoreboard for the player running the command.  

`permission-required-to-toggle: false`  
 If enabled, players need `tab.togglescoreboard` permission to run toggle command.  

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
```
disable-in-worlds: 
  - disabledworld
```
List of worlds (servers on bungeecord) to disable scoreboard feature entirely in.  

`scoreboard-on`  
Message to be sent when showing scoreboard using toggle command.  

`scoreboard-off`  
Message to be sent when hiding scoreboard using toggle command.