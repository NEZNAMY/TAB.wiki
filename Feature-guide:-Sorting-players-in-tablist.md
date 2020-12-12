# Enabling  
To enable sorting, you must set  
`change-nametag-prefix-suffix: true`.  
Why this is required is explained at [Behind the scenes: Why nametags affect sorting and glow color](https://github.com/NEZNAMY/TAB/wiki/Behind-the-scenes:-Why-nametags-affect-sorting-and-glow-color)  
  
# Sorting by primary group
This is the default and recommended method.  
  
To make it work correctly, you must correctly set primary permission groups for your players. All ways to do it can be found at [How to assign players into groups](https://github.com/NEZNAMY/TAB/wiki/How-to-assign-players-into-groups). When you're done, verify player group using `/tab debug <player>`.  
  
To make sure you're using this method, make sure you have `sort-players-by-permissions: false` in config.yml.  
You can verify sorting type using /tab debug (/btab debug on bungeecord). You should see a message saying `Sorting system: Groups`.  

Final step is to configure [group-sorting-priority-list](https://github.com/NEZNAMY/TAB/wiki/config.yml#group-sorting-priority-list). Put all your groups into the list in the order you want them in tablist.  