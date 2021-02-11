# Enabling  
To enable sorting, you must set  
`change-nametag-prefix-suffix: true`.  
Why this is required is explained at [Behind the scenes: Why nametags affect sorting and glow color](https://github.com/NEZNAMY/TAB/wiki/Behind-the-scenes:-Why-nametags-affect-sorting-and-glow-color)  
In free version you have 2 ways how to configure sorting.  
  
# Sorting by primary group
This is the default and recommended method.  
  
To make it work correctly, you must correctly set primary permission groups for your players. All ways to do it can be found at [How to assign players into groups](https://github.com/NEZNAMY/TAB/wiki/How-to-assign-players-into-groups). When you're done, verify player group using `/tab debug <player>`.  
  
To make sure you're using this method, keep `sort-players-by-permissions: false` in config.yml. This is false by default, just saying in case you randomly enabled it not knowing what it does or went for sorting by permissions and then changed your mind.  
You can verify sorting type using /tab debug (/btab debug on bungeecord). You should see a message saying `Sorting system: Groups`.  

Final step is to configure [group-sorting-priority-list](https://github.com/NEZNAMY/TAB/wiki/config.yml#group-sorting-priority-list). Put all your groups into the list in the order you want them in tablist. To have multiple groups with the same priority separate them with a space in the same line.  
Example:  
```
group-sorting-priority-list:
  - owner
  - admin
  - mod builder
  - default
```
In this example `owner` will be highest, `admin` below owner, then `mod` together with `builder` and `default` lowest. Group names are not case sensitive. There is no limit of groups to be used in the list.  
  
# Sorting by permission nodes
This is not recommended as many low quality servers give OP to every staff and don't know how to negate permissions, making this option not working correctly. If you think you can pull it off and sorting by primary group is not an option, you can try this.  

To begin, set [`sort-players-by-permissions: true`](https://github.com/NEZNAMY/TAB/wiki/config.yml#sort-players-by-permissions) in config.yml.  
  
Now configure [group-sorting-priority-list](https://github.com/NEZNAMY/TAB/wiki/config.yml#group-sorting-priority-list) by putting all possible permissions there. These can be group names, numbers, anything really.  
  
Finally, give players `tab.sort.<permission>` permission. If your players have more than one permission, the one of group higher in sorting list will be used. This might be unwanted if you give OP to all your staff members. In that case, you need to negate permissions for higher groups.  
  
Example 1:
```
group-sorting-priority-list:
  - "owner"
  - "admin"
  - "default"
```
Give owner permission `tab.sort.owner`, admins `tab.sort.admin` and players `tab.sort.default`.  

Example 2:
```
group-sorting-priority-list:
  - "1"
  - "2"
  - "3"
```
Give those with highest priority permission `tab.sort.1`, next `tab.sort.2` and last `tab.sort.3`.  
  
**Note:** This method can be used if you want multiple groups with the same sorting priority. Simply give them all the same sorting permission.