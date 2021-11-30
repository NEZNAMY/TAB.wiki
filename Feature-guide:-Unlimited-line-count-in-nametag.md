TODO update to 3.0.0.  
# Compatibility
This feature will only work if TAB is installed in bukkit because you need to enable [unlimited-nametag-prefix-suffix-mode](https://github.com/NEZNAMY/TAB/wiki/config.yml#unlimited-nametag-prefix-suffix-mode) which is only available for bukkit.
# Defining new lines
Open **premiumconfig.yml** and find this section:
```
unlimited-nametag-mode-dynamic-lines:
  - abovename
  - nametag
  - belowname
  - another

unlimited-nametag-mode-static-lines:
  myCustomLine: 0.66
```

### Dynamic lines
Lines with dynamic height based on presence of other lines. Starting at 0, adding 0.22 blocks for every visible non-empty line to build lines. To add more, simply add your own lines with any name you want into the list in position where you want it to be compared to other lines.  
**Note:** `nametag` keyword represents the original line - combination of tagprefix + customtagname + tagsuffix

### Static lines
Lines with fixed height. Higher number = higher position. 0 is equal to height of the first dynamic line, 1 would be 1 block higher. Accepts decimal values. To add more, simply define more with their fixed height.

# Using new lines
Just like abovename/belowname, you can use these lines in config, for example:
```
Groups:
  test:
    belowname: "belowname line"
    another: "line of text under belowname"
    myCustomLine: "my line with fixed height"
```