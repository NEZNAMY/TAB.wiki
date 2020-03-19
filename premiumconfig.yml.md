# Premium Configuration [IN PROGRESS]  

Additional configuration file you get when using [premium version of the plugin](https://www.mc-market.org/resources/14009/). 
  
List of options:  
* [sorting-type](#sorting-type)
* [sorting-placeholder](#sorting-placeholder)
* [case-sentitive-sorting](#case-sentitive-sorting)
* [unlimited-nametag-mode-dynamic-lines](#unlimited-nametag-mode-dynamic-lines)
* [unlimited-nametag-mode-static-lines](#unlimited-nametag-mode-static-lines)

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