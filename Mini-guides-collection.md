# Content
Sum up all knowledge you gathered reading the wiki to get interesting results, most frequently asked ones listed here.  
* [Displaying death counter in tablist](#displaying-death-counter-in-tablist)
* [Making nametags completely invisible](#making-nametags-completely-invisible)
* [Taking prefixes/suffixes from permission plugin](#taking-prefixessuffixes-from-permission-plugin)
* [Showing player version in tablist](#showing-player-version-in-tablist)

## Displaying death counter in tablist
`yellow-number-in-tablist: "%deaths%"`  
**Note:** This is taken from server stats. You can modify / reset this for each player in `<main world>/stats/<player uuid>.json` file.  

## Making nametags completely invisible
Set `invisible-nametags: true` in config.yml.  
**Note:** This still requires nametag handling feature enabled (`change-nametag-prefix-suffix: true`).  
**Note 2:** [Unlimited nametag mode](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-nametag-mode) must be **disabled**.

## Taking prefixes/suffixes from permission plugin
Delete all groups and only keep this:
```
Groups:
  _OTHER_:
    tabprefix: "%vault-prefix%"
    tagprefix: "%vault-prefix%"    
    tabsuffix: "%vault-suffix%"    
    tagsuffix: "%vault-suffix%"
```
This requires Vault and a permission plugin to work.  
If you have luckperms installed on the same server instance, you can use `%luckperms-prefix%` (and suffix) instead.  
**Note:** If TAB is on bungeecord and you want prefixes to be taken from backend servers, use `%vault_prefix%` (or `%luckperms_prefix%`) with [PlaceholderAPI support on bungeecord](https://github.com/NEZNAMY/TAB/wiki/How-to-set-up-PlaceholderAPI-support-on-bungeecord).

## Showing player version in tablist
Run `/tab group _OTHER_ tabsuffix " &8[&3%player-version%&8]"` or any other color combination you want.  
If you're using premium version and want it aligned on the right, enable [Aligned tabsuffix](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Aligned-Tabsuffix-(premium-only)).