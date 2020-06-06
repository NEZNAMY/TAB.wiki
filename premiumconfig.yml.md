Additional configuration file you get when using [premium version of the plugin](https://www.mc-market.org/resources/14009/). 
  
# Content  
* [sorting-type](#sorting-type)
* [sorting-placeholder](#sorting-placeholder)
* [case-sentitive-sorting](#case-sentitive-sorting)
* [unlimited-nametag-mode-dynamic-lines](#unlimited-nametag-mode-dynamic-lines)
* [unlimited-nametag-mode-static-lines](#unlimited-nametag-mode-static-lines)
* [scoreboard](#scoreboard)  
      [enabled](#scoreboardenabled)  
      [toggle-command](#scoreboardtoggle-command)  
      [remember-toggle-choice](#scoreboardremember-toggle-choice)  
      [use-numbers](#scoreboarduse-numbers)  
      [disable-in-worlds](#scoreboarddisable-in-worlds)  
      [default-scoreboard](#scoreboarddefault-scoreboard)  
      [refresh-interval-milliseconds](#scoreboardrefresh-interval-milliseconds)  
      [per-world](#scoreboardper-world)  
* [scoreboards](#scoreboards)  
      [`<scoreboard name>`](#scoreboardsscoreboard-name)  
            [display-condition](#scoreboardsscoreboard-namedisplay-condition)  
            [if-condition-not-met](#scoreboardsscoreboard-nameif-condition-not-met)  
            [title](#scoreboardsscoreboard-nametitle)  
            [lines](#scoreboardsscoreboard-namelines)  
* [scoreboard-on](#scoreboard-on)  
* [scoreboard-off](#scoreboard-off)  
* [placeholder-output-replacements](#placeholder-output-replacements)  
      [`<placeholder in quotes>`](#placeholder-output-replacementsplaceholder-in-quotes)  
* [allign-tabsuffix-on-the-right](#allign-tabsuffix-on-the-right)  

## sorting-type
**Data Type: Enum Constant**  
**Description:** Way to sort players.  
**Enum Constants:**  
`GROUPS`: The classic option using [group-sorting-priority-list](https://github.com/NEZNAMY/TAB/wiki/config.yml#group-sorting-priority-list)  
`GROUP_PERMISSIONS`: Sorting by groups, but players need `tab.sort.<group>` permission to be considered in that group.  
`TABPREFIX_A_TO_Z`: Sorting players alphabetically by their `tabprefix`.  
`PLACEHOLDER_LOW_TO_HIGH`: Sorting by a numeric placeholder from lowest to highest (from 0 to 2147483647).  
`PLACEHOLDER_HIGH_TO_LOW`: Sorting by a numeric placeholder from highest to lowest (from 2147483647 to 0).  
`PLACEHOLDER_A_TO_Z`: Sorting alphabetically by a placeholder from A to Z.  
`GROUPS_THEN_PLACEHOLDER_LOW_TO_HIGH`: Primary sorting by groups, players with the same group will be sorted by a numeric placeholder from lowest to highest.  
`GROUPS_THEN_PLACEHOLDER_HIGH_TO_LOW`: Primary sorting by groups, players with the same group will be sorted by a numeric placeholder from highest to lowest.  
`GROUPS_THEN_PLACEHOLDER_A_TO_Z`: Primary sorting by groups, players with the same group will be sorted by a placeholder from A to Z.  
`GROUP_PERMISSIONS_THEN_PLACEHOLDER_LOW_TO_HIGH`: combination of `GROUP_PERMISSIONS` and `PLACEHOLDER_LOW_TO_HIGH`  
`GROUP_PERMISSIONS_THEN_PLACEHOLDER_HIGH_TO_LOW`: combination of `GROUP_PERMISSIONS` and `PLACEHOLDER_HIGH_TO_LOW`  
`GROUP_PERMISSIONS_THEN_PLACEHOLDER_A_TO_Z`: combination of `GROUP_PERMISSIONS` and `PLACEHOLDER_A_TO_Z`  

## sorting-placeholder  
**Data Type:** String  
**Description:** Placeholder to sort players by, defined by [sorting-type](#sorting-type).  

## case-sentitive-sorting  
**Data Type:** Boolean  
**Description:** If enabled, sorting will be case sensitive A-Z a-z, when disabled, Aa-Zz.  

## unlimited-nametag-mode-dynamic-lines  
**Data Type:** ArrayList  
**Description:** List of configurable nametag lines in the order they will appear in game. After defining them here you can use them in config just like abovename/belowname. Height is automatically calculated based on which lines are present.  
**Note:** `nametag` keyword is the classic line, combination of tagprefix + customtagname + tagsuffix.  

## unlimited-nametag-mode-static-lines  
**Data Type:** Map  
**Description:** List of configurable nametag lines with defined height offset in blocks. After defining them here you can use them in config just like abovename/belowname. Dynamic system is starting at 0, incrementing by 0.22 per line. Using negative values will result in lines being inside the player.  

## scoreboard  
**Data Type:** Map  
**Description:** The sidebar scoreboard feature (display slot = 1, in Bukkit API DisplaySlot.SIDEBAR).  
**Limitations:** 32 characters title and 30 characters line limit on <1.13. Maximum 15 lines (client won't display more).  

## scoreboard.enabled  
**Data Type:** Boolean  
**Description:** Whether the scoreboard feature should be enabled or not.  

## scoreboard.toggle-command  
**Data Type:** String  
**Description:** Command to toggle scoreboard on/off for the user executing the command.  

## scoreboard.remember-toggle-choice  
**Data Type:** Boolean  
**Description:** If enabled, toggle choice will be saved into a file and scoreboard not displaying after joining anymore when scoreboard is disabled until user runs [Toggle Command](#scoreboardtoggle-command) again.  

## scoreboard.use-numbers  
**Data Type:** Boolean  
**Description:** If enabled, scoreboard will have numbers on the right (1-x, up to 15) instead of 0s everywhere.  

## scoreboard.disable-in-worlds  
**Data Type:** ArrayList  
**Description:** List of worlds where scoreboard feature will be disabled entirely.  

## scoreboard.default-scoreboard  
**Data Type:** String  
**Description:** Default scoreboard in all worlds. Set to `NONE` to have no default scoreboard (only [per-world ones](#scoreboardper-world)).  

## scoreboard.refresh-interval-milliseconds  
**Data Type:** Integer  
**Description:** How often in milliseconds should placeholders on the scoreboard be checked for refresh.  

## scoreboard.per-world  
**Data Type:** Map  
**Description:** Map<World name, Scoreboard in that world>. Default scoreboards for specified worlds. If a world is not specified, [default scoreboard](#scoreboarddefault-scoreboard) is used.  

## scoreboards  
**Data Type:** Map  
**Description:** List of your defined scoreboards.  

## scoreboards.`<scoreboard name>`  
**Data Type:** Map  
**Description:** Definition of a scoreboard with any name (names cannot duplicate).  

## scoreboards.`<scoreboard name>`.display-condition  
**Data Type:** String  
**Description:** If present, it's a condition or several conditions that all need to be met to display this scoreboard. If at least one condition is not met, scoreboard defined in [if condition not met](#scoreboardsscoreboard-nameif-condition-not-met) will be attempted to be displayed instead. That one is also checked for conditions, allowing unlimited chaining of scoreboards using conditions. Separate multiple conditions using `;`.  
Currently supported conditions:
* Permission:  
* * Format: `permission:<some.permission>`  
* * Example: `permission:tab.admin`  
* Exact value of a placeholder:  
* * Format: `%placeholder%=<value>`  
* * Example: `%vault-prefix%=&4&lADMIN`  
* Placeholder value math operations `<` and `>`  
* * Format: `%placeholder%<operator><numeric value>`  
* * Example: `%health%>10`  

## scoreboards.`<scoreboard name>`.if-condition-not-met  
**Data Type:** String  
**Description:** If [display-condition](#scoreboardsscoreboard-namedisplay-condition) is used and player doesn't meet at least one of the conditions, scoreboard with this name will be attempted to be displayed by checking conditions for it.  

## scoreboards.`<scoreboard name>`.title  
**Data Type:** String  
**Description:** Title of the scoreboard.  

## scoreboards.`<scoreboard name>`.lines  
**Data Type:** ArrayList  
**Description:** Up to 15 lines of text to be displayed on the scoreboard (client won't display more).  
**Note:** Using "" as text results in that line not being displayed at all. This is intentional to allow dynamic scoreboard size based on placeholder output. For empty lines use " " for example.  

## scoreboard-on  
**Data Type:** String  
**Description:** Message to be sent to player when showing the scoreboard using [scoreboard toggle command](#scoreboardtoggle-command).  

## scoreboard-off  
**Data Type:** String  
**Description:** Message to be sent to player when hiding the scoreboard using [scoreboard toggle command](#scoreboardtoggle-command).  

## placeholder-output-replacements  
**Data Type:** Map  
**Description:** Changing placeholder output if it's equal to something set. Useful for PlaceholderAPI placeholders that only return "Yes" or "No".  

## placeholder-output-replacements.`<placeholder in quotes>`  
**Data Type:** Map  
**Description:** The placeholder with %% as well, must be quotes due to yaml syntax rules. Left side is exact value, right side is what should it be replaced by. If an output is not defined in the list, it will stay unchanged.  
**PlaceholderAPI and inbuilt placeholders are supported**  
**Note:** Some placeholder outputs may contain already parsed color codes. If this is the case, you need to use `§` as color instead of `&`. To find out, use [/tab parse <placeholder>](https://github.com/NEZNAMY/TAB/wiki/Commands-&-Permissions#tab-parse-text) command. If "original output" is colored, it means you need `§`. Check "decolorized output" to see all the color codes used in the placeholder (as it may contain color codes which you can't notice, such as ending with &r for example).  
**Hint:** If you want to replace empty output, use "". For example:  
```yml
placeholder-output-replacements:
  "%your_placeholder%":
    "": "None"
```
**Hint 2:** You can use `"else"` to make for all unspecified outputs.
**Hint 3:** You can also use %value% wherever you want to display the checked value (especially useful when you use the `"else"` output). For example:
```yml
placeholder-output-replacements:
  "%your_placeholder%":
    "hello": "Hello !"
    "": "Hey %nick% I'm empty!"
    "else": "I'm not empty and not equal to hello =) I am: %value%"
```
## allign-tabsuffix-on-the-right  
**Data Type:** Boolean  
**Description:** If enabled, makes tabsuffix aligned on the right by adding pixel-perfect spaces to make it look like [tablist-objective](https://github.com/NEZNAMY/TAB/wiki/config.yml#tablist-objective) supports any text. You better disable that feature now or it may look strange. If you still want some suffix but not aligned, put it into `customtabname` (don't forget to keep some %nick% placeholder so you don't delete player names).  