# Content
* [About](#about)
* [Configuration](#configuration)
  * [Supported replacement patterns](#supported-replacement-patterns)
    * [Pattern 1: Exact text](#pattern-1-exact-text)
    * [Pattern 2: Number intervals](#pattern-2-number-intervals)
    * [Pattern 3: else](#pattern-3-else)
  * [Supported content in values](#supported-content-in-values)
* [Using in other plugins](#using-in-other-plugins)
* [Additional info](#additional-info)
  * [Additional note 1](#additional-note-1)
* [Tips & Tricks](#tips--tricks)


# About  
Most placeholders don't have fully configurable output, making you unable to customize it as you'd like. This is especially a problem with placeholders such as vanish or afk ones that return "yes" or "no" instead of some fancy text. It is job of the plugins providing placeholders to allow control over outputs, but for plugins that don't we have a solution - now you're able to configure output of any placeholder in many ways.

# Configuration  
Open **config.yml** and find this section:  
```
placeholder-output-replacements:
  <placeholder>:
    <original output>: <new output>
```

## Supported replacement patterns

### Pattern 1: Exact text
If placeholder's output is exact to the text on left side, it will return text on the right side.  
Example:  
```
placeholder-output-replacements:
  "%tps%":
    "20": "Running at perfect 20 TPS!"
  "%essentials_vanished%":
    "yes": " &7[V]"
    "no": ""
```
**Note 1:** If you want to replace empty output, use `""` or `''` on the left side.  

**Note 2:** The text must match exactly, including color codes. To check color codes a placeholder returns use [`/tab parse <player> <placeholder>`](https://github.com/NEZNAMY/TAB/wiki/Commands-&-Permissions#tab-parse-text) and check "Without colors" part.  

### Pattern 2: Number intervals
Output will be replaced if it's numeric and belongs in configured interval.  
Example:  
```
placeholder-output-replacements:
  "%tps%":
    "15-20": "Solid"
    "5-15": "Bad"
    "0-5": "Terrible"
```
If you need support for negative values, use `~` for interval instead of `-`.  
  
**Note:** If a number is included in more than 1 interval (just like 5 and 15 from the example above), the one higher is used. In this case, 15 would give `Solid` and 5 would give `Bad`.  

### Pattern 3: else
If none of the configured outputs are used and "else" is set, that value will be used instead.  
Example:  
```
placeholder-output-replacements:
  "%tps%":
    "20": "Running at perfect 20 TPS!"
    "15-20": "Solid"
    "5-15": "Bad"
    "else": "Terrible" #0-5 in this case
```
## Supported content in values  
You can use other placeholders inside outputs, however you can't use the same one as you'd cause an infinite loop.  
To avoid this, you can use `%value%` to display original output of the placeholder.  
Example:  
```
placeholder-output-replacements:
  "%tps%":
    "20": "Running at perfect 20 TPS!"
    "15-20": "%value% (Solid)"
    "5-15": "%value% (Bad)"
    "else": "%value% (Terrible)"
```
With this example, if TPS reaches for example 17.5, the output would be `17.5 (Solid)`.  
  
# Using in other plugins
These replacements are only supported inside TAB. They won't work in other plugins.  
If you want to use these in other plugins, you'll need to [enable tab's PlaceholderAPI expansion](https://github.com/NEZNAMY/TAB/wiki/Placeholders#placeholderapi) and use `%tab_replace_<placeholder>%`. If you for example configure output for %player_health%, use `%tab_replace_player_health%`.  
  
This only works for PlaceholderAPI placeholders, not TAB's internal ones. For TAB's internal ones use `%tab_placeholder_<placeholder>`, such as for %health% use `%tab_placeholder_health%`.  

# Additional info
## Additional note 1
When using a placeholder which contains `.` (for example a permission check), the usual syntax won't work. This is caused by `.` symbol being internally used to split the config path. To get it working, simply split your placeholder at every `.`. Example using `%player_has_permission_test.permission%`:  
```
placeholder-output-replacements:
  "%player_has_permission_test":
    "permission%":
      yes: "Permission present"
      no: "No permission"
```

# Tips & Tricks
If you have TAB installed on bungeecord and don't want to see placeholder identifiers for a split second before they are loaded, you can use this feature to replace identifier itself with any (including empty) value. Example:  
```
placeholder-output-replacements:
  "%my_placeholder%":
    "%my_placeholder%": "" # This will display empty value before placeholder is loaded
```