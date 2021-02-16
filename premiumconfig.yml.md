Additional configuration file you get when using [premium version of the plugin](https://www.mc-market.org/resources/14009/). 
  
# Content  
* [sorting-type](#sorting-type)
* [sorting-placeholder](#sorting-placeholder)
* [case-sentitive-sorting](#case-sentitive-sorting)
* [unlimited-nametag-mode-dynamic-lines](#unlimited-nametag-mode-dynamic-lines)
* [unlimited-nametag-mode-static-lines](#unlimited-nametag-mode-static-lines)
* [scoreboard](#scoreboard)  
* [placeholder-output-replacements](#placeholder-output-replacements)  
* [align-tabsuffix-on-the-right](#align-tabsuffix-on-the-right)  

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
**Description:** If enabled, sorting will be case sensitive A-Z a-z, when disabled, Aa-Zz. This option is automatically enabled in free version.  

## unlimited-nametag-mode-dynamic-lines  
Explained at [Unlimited line count in nametag (**premium only**)](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-line-count-in-nametag-(premium-only))

## unlimited-nametag-mode-static-lines  
Explained at [Unlimited line count in nametag (**premium only**)](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-line-count-in-nametag-(premium-only))

## scoreboard  
Explained at [Feature guide: Scoreboard (premium only)](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Scoreboard-(premium-only))

## placeholder-output-replacements  
Explained at [Feature guide: Placeholder output replacements](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Placeholder-output-replacements-(premium-only))

## align-tabsuffix-on-the-right  
Explained at [Feature guide: Aligned tabsuffix](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Aligned-Tabsuffix-(premium-only))