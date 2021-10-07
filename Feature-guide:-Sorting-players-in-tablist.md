# Content
* [Enabling](#enabling)
* [Sorting by primary group](#sorting-by-primary-group)
  * [Step 1 - Enabling sorting by groups](#step-1---enabling-sorting-by-groups)
  * [Step 2 - Configuring primary groups](#step-2---configuring-primary-groups)
  * [Step 3 - Configure sorting list](#step-3---configure-sorting-list)
* [Sorting by permission nodes](#sorting-by-permission-nodes)
  * [Step 1 - Enabling sorting by permissions](#step-1---enabling-sorting-by-permissions)
  * [Step 2 - Filling sorting list with entries](#step-2---filling-sorting-list-with-entries)
  * [Step 3 - Giving sorting permission](#step-3---giving-sorting-permission)
* [Additional sorting types with premium version](#additional-sorting-types-with-premium-version)
  * [Sorting types](#sorting-types)
  * [Configuration](#configuration)
  * [Additional info](#additional-info)

# Enabling  
To enable sorting, you must set  
`change-nametag-prefix-suffix: true`.  
Why this is required is explained at [Behind the scenes: Why nametags affect sorting and glow color](https://github.com/NEZNAMY/TAB/wiki/Behind-the-scenes:-Why-nametags-affect-sorting-and-glow-color)  
To **verify** you enabled sorting, run `/tab debug`. It will say `Sorting type:` followed by anything except `DISABLED`.  
  
# Sorting by primary group
This is the default and recommended method. Players will be sorted by their primary group configured.  
  
## Step 1 - Enabling sorting by groups
To make sure you're using this method, keep `sort-players-by-permissions: false` in config.yml. This is false by default, just saying in case you randomly enabled it not knowing what it does or went for sorting by permissions and then changed your mind.  
**Verify** sorting type using `/tab debug`. It will say `Sorting system: Groups`.  

## Step 2 - Configuring primary groups
Put your players into groups in your permission plugin. All ways to do it can be found at [How to assign players into groups](https://github.com/NEZNAMY/TAB/wiki/How-to-assign-players-into-groups).  
**Verify** player group using `/tab debug <player>`. It should say `Primary permission group:` followed by group you configured.  
  
## Step 3 - Configure sorting list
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
**Verify** sorting value of a player using `/tab debug <player>`. It should say `Player's primary group is #X in sorting list`, where X is position in the list.  
  
# Sorting by permission nodes
This is not recommended as many low quality servers give OP to every staff and don't know how to negate permissions, making this option not working correctly. If you think you can pull it off and sorting by primary group is not an option, you can try this.  
This method is however handy when trying to sort specific players without assigning them into a group, just giving a permission.  

## Step 1 - Enabling sorting by permissions
Set `sort-players-by-permissions: true` in config.yml.  
**Verify** using `/tab debug`. It should say `Sorting type: Permissions`.  

## Step 2 - Filling sorting list with entries
Now configure [group-sorting-priority-list](https://github.com/NEZNAMY/TAB/wiki/config.yml#group-sorting-priority-list) by putting all possible permissions there. These can be group names, numbers, anything you want.  
  
Example 1:
```
group-sorting-priority-list:
  - "owner"
  - "admin"
  - "default"
```
Example 2:
```
group-sorting-priority-list:
  - "1"
  - "2"
  - "3"
```
  
## Step 3 - Giving sorting permission
Give players `tab.sort.<permission>` permission to players or groups. For actual permission see your sorting list above.  
In the first example, use `tab.sort.owner`, `tab.sort.admin` and `tab.sort.default`.  
In the second example, use `tab.sort.1`, `tab.sort.2` and `tab.sort.3`.  
If your players have more than one permission, the one higher in sorting list will be used. This might be unwanted if you give OP to all your staff members. In that case, you need to negate permissions for higher groups.  
**Verify** sorting value of a player using `/tab debug <player>`. It should say `Highest sorting permission: tab.sort.X (#Y in sorting list)`, where X is highest permission and Y is position in the list.  

# Additional sorting types with premium version
With premium version you are able to combine multiple sorting elements, allowing you to sort players by multiple criteria with specified priorities. Plugin offers following sorting elements:  
  
## Sorting types
`GROUPS` - equal to [Sorting by primary group](#sorting-by-primary-group)  
  
`GROUP_PERMISSIONS` - [Sorting by permission nodes](#sorting-by-permission-nodes)  
  
`PLACEHOLDER` - sorting by predefined placeholder values defined in `placeholder-order` config option. Higher position in list means being sorted higher.   
  
`PLACEHOLDER_A_TO_Z` - sorting alphabetically by sorting placeholder. Every character used in placeholder has it's ID, which is used. That means it properly supports non-alphanumeric characters as well.  
  
`PLACEHOLDER_Z_TO_A` - sorting alphabetically by sorting placeholder from Z to A. This only reverts letters, other character are unaffected.  
  
`PLACEHOLDER_LOW_TO_HIGH` - sorting by value of a numeric placeholder from lowest to highest. This requires a placeholder that returns a number.  
  
`PLACEHOLDER_HIGH_TO_LOW` - sorting by value of a numeric placeholder from highest to lowest. This requires a placeholder that returns a number.  

## Configuration
Defining sorting type can be done in **premiumconfig.yml** using  
```
sorting-type: <TYPE>
sorting-placeholder: "%placeholder%"
```

Sorting type is the type from above. You can use more types at once with one sorting type being primary and another one secondary. This can be achieved by putting both types into sorting type and separating with `_THEN_`, for example `GROUPS_THEN_PLACEHOLDER_A_TO_Z`. In this example players will be sorted by groups, those with same group by placeholder.  
  
Sorting placeholder is placeholder to sort by if using a sorting type that uses placeholder. This value supports multiple placeholders, but it may not work correctly after (see below). If not using a sorting type that uses placeholder, this value is unused.  
  
Since sorting placeholder is a shared option for all sorting types, you are currently limited to only being able to use up to 2 sorting types (since you are unable to use 2 different sorting types with a different placeholder for each). This will be possible in a future version of TAB.
  
## Additional info
By installing premium version this is immediately active and config option `sort-players-by-permissions` is no longer used. Therefore, if you enabled sorting by permissions, it will automatically disable (since default sorting type is `GROUPS`). To get it back, set sorting type to `GROUP_PERMISSIONS`.  
  
All sorting elements and player names must together build a team name up to 16 characters long. Because of that, cuts in placeholder outputs may be required. TAB is already using the shortest possible values for `GROUPS`, `GROUP_PERMISSIONS` and `PLACEHOLDER` - values are internally replaced with numbers 1-9 (01-99 if 10+ results are defined etc) to avoid this limit as much as possible, however the rest is completely up to user. When trying to sort by a custom placeholder that returns multiple independent values or just using multiple sorting types, this might result in second placeholder being entirely cut off. To avoid this, cut the placeholders yourself, for example only taking first 4 charactes from each one. If possible, use sorting by `PLACEHOLDER` with predefined values which will avoid this issue.  
  
Defining per-world sorting type is not supported, however this can be achieved with [Conditional placeholders](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Conditional-placeholders-(premium-only)). Simply check for %world% and return one placeholder if it matches, another one if not.