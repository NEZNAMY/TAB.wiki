# Content
* [About](#about)
* [Condition types](#condition-types)
  * [Number comparations](#number-comparations)
  * [Text operations](#text-operations)
  * [Permission](#permission)
* [Multiple condition requirements](#multiple-condition-requirements)
* [Condition output](#condition-output)
* [Configuration](#configuration)
* [Usage](#usage)
* [Short format](#short-format)
* [Refresh interval](#refresh-interval)
* [Tips & Tricks](#tips--tricks)

# About
Conditions / conditional placeholders allow you to create output which depends on output of other placeholders or permission requirement.  
They have 2 main uses in the plugin:
* Display condition which must be met to be able to see something (bossbar, scoreboard, layout)
* Conditional placeholders which return defined outputs in both cases if condition passes or fails

# Condition types
## Number comparations
`>=`: greater than or equal to  
Example: `%ping%>=100` will pass if the player's ping is greater than or equal to `100`.
  
`>`: greater than   
Example: `%ping%>100` will pass if the player's ping is greater than `100`.  
  
`<=`: less than or equal to  
Example: `%ping%<=100` will pass if the player's ping is less than or equal to `100`.  
  
`<`: less than  
Example: `%ping%<100` will pass if the player's ping is less than `100`.  

## Text operations
`=`: equal to (must match exactly)  
Example: `%world%=world` will pass if player is in world `world`.  

`!=`: not equal to (opposite of the above)  
Example: `%world%!=world` will pass if player is in any world except `world`.  

`<-`: contains (left side for full text, right side text to contain)  
Example: `%world%<-lobby-` will pass if player is in any world that contains `lobby-` (such as `lobby-1` etc).  

`|-`: starts with (left side for full text, right side text to start with)  
Example: `%world%|-lobby-` will pass if player is in any world that starts with `lobby-` (such as `lobby-1` etc).  

`-|`: ends with (left side for full text, right side text to end with)  
Example: `%world%-|nether` will pass if player is in any world that ends with `nether` (such as `world_nether` etc).  

## Permission
`permission:<value>`: permission requirement  
Example: `permission:my.permission` will pass if player has `my.permission` permission.  

# Multiple condition requirements
Each condition has a `conditions` parameter, which a list of conditions. If you define more than 1 condition, you must specify the condition type.  
This value can be found under `type` field. Types are:
* `AND` - all sub-conditions must be met for the final condition to pass
* `OR` - at least one sub-condition must be met for the final condition to pass
If you only defined one subcondition, you don't need to define type at all, since it's not used for anything.

# Condition output
If using condition as a placeholder, you can specify output in both cases using `yes` and `no` values. `yes` is used when condition passes, `no` if not. If using condition only as a view requirement, you can leave these values empty / not specify them at all.

# Configuration
Open **config.yml** and find this section:
```
conditions:
  health:
    conditions:
    - '%health%<21'
    - '%health%>15'
    type: AND
    yes: Healthy!
    no: Damaged!
```
`health` is name of our condition in this case.  
`conditions` is a list of subconditions that must be met for this condition to pass.  
`type` defines whether all subconditions must be met or at least one.  
`yes` & `no` define output in both cases.  

# Usage
You have 2 ways to use conditions.  
  
One way is to use `%condition:<name>%`, which will output text defined in `yes` or `no` depending on if condition passes or not.  
  
Another way is to use condition's name in places where a condition is accepted. This includes display conditions for bossbar, scoreboard and layout, for example:  
```
scoreboards:
  MyScoreboard:
    display-condition: MyCondition
```
In these cases yes/no texts are unused, therefore, they do not need to be defined.  
  
# Short format
If trying to use a condition on place where it's available (bossbar display condition, scoreboard display condition) where you don't need the yes/no values, you can use a short format instead.  

This can be use by simply creating all subconditions and separating them with `;` for `AND` condition type. `OR` is currently not supported.  

Example:  
  
Before:  
```
scoreboards:
  myScoreboard:
    display-condition: myCondition
.
.
.
conditions:
  myCondition:
    conditions:
      - "%my_placeholder%=something"
      - "%money%>1000"
    type: AND
```
  
After:  
```
scoreboards:
  myScoreboard:
    display-condition: "%my_placeholder%=something;%player_ping%>1000"
```

# Refresh interval
Conditions are just placeholders afterall, and, as such, they must be refreshed priodically. Refresh intervals of conditions are not directly configurable. They are based on placeholders used inside (subconditions, yes/no values).  
Permission checks count as 1000ms.  
If the condition only contains event-based placeholder(s) (placeholders that refresh when an event is triggered instead of periodically, such as %world% and %server%), refresh interval is set to 500ms (in a future version placeholders will directly update on nested placeholder update and removing this refresh entirely).  
To configure refresh intervals of placeholders, check out the [Optimization guide](https://github.com/NEZNAMY/TAB/wiki/Optimizing-the-plugin#2---placeholder-refresh-intervals).

# Tips & Tricks
If you are comparing exact placeholder output using `=` operator, don't forget it must match placeholder's output exactly. If you are using [Placeholder output replacements](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Placeholder-output-replacements), condition must contain the altered output.  
To see the exact output of a placeholder including color codes, use `/tab parse <player> <placeholder>`.