# Assigning players into groups

You have 3 ways to assign your players into groups:  
* [Method 1: Primary permission group](https://github.com/NEZNAMY/TAB/wiki/Assigning-players-into-groups#method-1-primary-permission-group)  
* [Method 2: Choosing from group list](https://github.com/NEZNAMY/TAB/wiki/Assigning-players-into-groups#method-2-choosing-from-group-list)  
* Method 3: Permission nodes
  
_Note: If you do not have a permission plugin and have no intentions of getting one, please assign meta data to your users directly using `User:` section in [config.yml](https://github.com/NEZNAMY/TAB/wiki/config.yml) or using [commands](https://github.com/NEZNAMY/TAB/wiki/Commands-&-Permissions)._

## Method 1: Primary permission group
This is the easiest method, because you don't have to do any work. TAB did it for you. Isn't that nice?
1. Make sure your permission plugin is installed correctly.
2. Make sure you only have **1** permission plugin installed.
3. Run `/tab debug` to see, if you permission plugin is picked up correctly. You should see: `Found permission system: <YourPermissionPlugin>` and `Primary permission group: <YourGroup>`. If not, configure your permission plugin correctly.

## Method 2: Choosing from group list
If you don't know how to configure your permission plugin to show primary group correctly in case players are in more than one or just can't do it because something else would break, you have another option:
1. Go to [advancedconfig.yml](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml) and disable [use-primary-group](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#use-primary-group) by setting it to `use-primary-group: false`
2. Add the groups from your permission plugin to the [primary-group-finding-list](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#primary-group-finding-list). Out of player's groups the highest one in this list will be chosen.  
3. Save the file and reload the plugin. Check with `/tab debug` if everything's correct.  

_Note: This does nothing for sorting, just puts you in the right group._

## Method 3: Permission nodes
Wait, you are still not in the right group? You did all of the above? Now you don't care about permission groupnames anymore or maybe you never did and just jumped to this method right ahead? Alright! Here you go:
1. Go to TABs plugin folder and open up [advancedconfig.yml](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml).
2. Set `assign-groups-by-permissions:` to `true`.
3. Save the file.
4. Assign the permission `tab.group.<groupname>` with your permission plugin to the user _Groupname needs to be replaced with the names you set in [config.yml](https://github.com/NEZNAMY/TAB/wiki/config.yml)_.
5. Save the changes if neccessary. Reload the TAB plugin. Congratulations!

If you need any further assistance you can come to [our TAB support discord](https://discord.gg/EaSvdk6) and ask for help. Please provide your server version, client version, TAB version (in numbers like 2.7.0) and a screenshot of /tab debug.
Enjoy TAB!