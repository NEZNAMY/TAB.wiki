# Adding players into TAB groups

In this tutorial section we will show you the 3 different ways of adding people to TAB groups.
You can find all your groups in the `Groups:` section of your [config.yml](https://github.com/NEZNAMY/TAB/wiki/config.yml).
You can use which ever one you like the most, but please stick to one.

_Note: If you do not have a permission plugin and have no intentions of getting one, please assign meta data to your users directly using `User:` section in [config.yml](https://github.com/NEZNAMY/TAB/wiki/config.yml) or using [commands](https://github.com/NEZNAMY/TAB/wiki/Commands-&-Permissions)._

## Requirements:
* The latest TAB release: [Spigot-Website](https://www.spigotmc.org/resources/tab-1-5-x-1-15-x-reborn.57806/updates) or [Discord-DevBuilds](https://discord.gg/EaSvdk6) with **clean** configs.
* An editor for .yml files like [Notepad++](https://notepad-plus-plus.org/downloads/).
* Permission plugin of your choice (We currently recommend [LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/)).

## Method 1: Automatic detection
This is the easiest method, because you don't have to do any work. TAB did it for you. Isn't that nice?
1. Make sure your permission plugin is installed correctly.
2. Make sure you only have **1** permission plugin installed.
3. Run `/tab debug` to see, if you permission plugin is picked up correctly. You should see: `Found permission system: <YourPermissionPlugin>` and `Primary permission group: <YourGroup>`.
4. Go to [config.yml](https://github.com/NEZNAMY/TAB/wiki/config.yml) and add meta data to `Groups:`. Make sure you replace the group names with the ones from your permission plugin, so they are the same.
Or use [commands](https://github.com/NEZNAMY/TAB/wiki/Commands-&-Permissions) if that's more your style.
5. Save and reload aaaaaaand thats it, you are done!

## Method 2: Listing groups
Okay, so that did not work? /tab debug says, you are still in `default` group but all your weights are configured correctly? _(If you do not know what weights are, check your plugins wiki. They determine, which group is the "most important" if you have multiple.)_
Don't worry, there is an easy fix:
1. Go to TABs plugin folder and open up [advancedconfig.yml](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml).
2. Disable [use-primary-group](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#use-primary-group) by setting it to `use-primary-group: false`
3. Add the groups from your permission plugin to the [primary-group-finding-list](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#primary-group-finding-list). The most important one should be at the top! _This does nothing for sorting, just puts you in the right group._
4. Save the file and reload the plugin. Check with `/tab debug` and you are done!

## Method 3: Permission-Groups **NEW**
Wait, you are still not in the right group? You did all of the above? Now you don't care about permission groupnames anymore or maybe you never did and just jumped to this method right ahead? Alright! Here you go:
1. Go to TABs plugin folder and open up [advancedconfig.yml](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml).
2. Set `assign-groups-by-permissions:` to `true`.
3. Save the file.
4. Assign the permission `tab.group.<groupname>` with your permission plugin to the user _Groupname needs to be replaced with the names you set in [config.yml](https://github.com/NEZNAMY/TAB/wiki/config.yml)_.
5. Save the changes if neccessary. Reload the TAB plugin. Congratulations!

If you need any further assistance you can come to [our TAB support discord](https://discord.gg/EaSvdk6) and ask for help. Please provide your server version, client version, TAB version (in numbers like 2.7.0) and a screenshot of /tab debug.
Enjoy TAB!