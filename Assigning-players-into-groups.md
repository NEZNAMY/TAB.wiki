# Assigning players into groups

You have 3 ways to assign your players into groups:  
* [Method 1: Primary permission group](https://github.com/NEZNAMY/TAB/wiki/Assigning-players-into-groups#method-1-primary-permission-group)  
* [Method 2: Choosing from group list](https://github.com/NEZNAMY/TAB/wiki/Assigning-players-into-groups#method-2-choosing-from-group-list)  
* [Method 3: Permission nodes](https://github.com/NEZNAMY/TAB/wiki/Assigning-players-into-groups#method-3-permission-nodes)
  
_Note: If you do not have a permission plugin and have no intentions of getting one, please assign meta data to your users directly using `User:` section in [config.yml](https://github.com/NEZNAMY/TAB/wiki/config.yml) or using [commands](https://github.com/NEZNAMY/TAB/wiki/Commands-&-Permissions)._

## Method 1: Primary permission group
This is the easiest method, because you don't have to do any work. TAB did it for you. Isn't that nice?
1. Make sure your permission plugin is installed correctly.
2. Make sure you only have **1** permission plugin installed.
3. Run `/tab debug` to see, if you permission plugin is picked up correctly. You should see: `Found permission system: <YourPermissionPlugin>` and `Primary permission group: <YourGroup>`. If not, configure your permission plugin correctly.

## Method 2: Choosing from group list
If you don't know how to configure your permission plugin to show primary group correctly in case players are in more than one or just can't do it because something else would break, you have another option:
1. Go to [advancedconfig.yml](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml) and disable [use-primary-group](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#use-primary-group) by setting it to `use-primary-group: false`
2. Add the groups from your permission plugin to the [primary-group-finding-list](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#primary-group-finding-list). Out of player's groups the highest one in this list will be chosen as primary.  
3. Save the file and reload the plugin. Check with `/tab debug` if everything's correct.  

_Note: This does nothing for sorting, just puts you in the right group._

## Method 3: Permission nodes
None of the above worked or do you simply prefer permission nodes ? No problem !
1. Open up [advancedconfig.yml](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml) and set [`assign-groups-by-permissions:`](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#assign-groups-by-permissions) to `true`.
2. Give permission `tab.group.<group name>` with your permission plugin to the user.
3. Put all possible groups into [primary-group-finding-list](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#primary-group-finding-list). This is needed because:  
#1 - there's no way to get list of permissions of a player, only checking for a permission. The list will be used for list of permissions to check for.  
#2 - if a player has permission for more than one group, the list will be used to pick the correct one (the one higher in the list).