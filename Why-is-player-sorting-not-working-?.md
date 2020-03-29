This is not a bug in the plugin, you just did something wrong.  
Check the following steps to find out what the reason is.

* Make sure sorting is actually enabled. This can be done in [config.yml](https://github.com/NEZNAMY/TAB/wiki/config.yml) by keeping [`change-nametag-prefix-suffix`](https://github.com/NEZNAMY/TAB/wiki/config.yml#change-nametag-prefix-suffix) at `true`.  
* Now that sorting is enabled, it needs to be configured. This can be done in [config.yml](https://github.com/NEZNAMY/TAB/wiki/config.yml) by configuring [`group-sorting-priority-list`](https://github.com/NEZNAMY/TAB/wiki/config.yml#group-sorting-priority-list) in the same order as you want your groups to be in tablist (the list is not case sensitive).  
* Make sure players have their primary permission group correctly set. This can be verified using `/tab debug [player name]`. If the group isn't what you expected, check [How to assign players into groups](https://github.com/NEZNAMY/TAB/wiki/How-to-assign-players-into-groups).
* Make sure you did NOT accidentally enable [`sort-players-by-permissions`](https://github.com/NEZNAMY/TAB/wiki/advancedconfig.yml#sort-players-by-permissions) not knowing how to configure it.

Sorting should now work as expected.  