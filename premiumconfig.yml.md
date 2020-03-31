# Premium Configuration [IN PROGRESS]  

Additional configuration file you get when using [premium version of the plugin](https://www.mc-market.org/resources/14009/). 
  
List of options:  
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
* scoreboards
      <scoreboard name>
            display-condition
            if-condition-not-met
            
            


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