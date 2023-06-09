# Content
* [Configuring nickname placeholder](#configuring-nickname-placeholder)
* [Tips & Tricks](#tips--tricks)
  * [Tip 1 - Nickname prefix](#tip-1---nickname-prefix)

# Configuring nickname placeholder
The only thing needed is to configure TAB to display the nickname.  
To do so, configure `customtabname` and `customtagname` properties and use nickname placeholder from your nickname plugin. If you want to use this for all groups, you can use `_DEFAULT_` group keyword, which applies that property to all groups that don't define it. Example:  
**groups.yml**
```
_DEFAULT_:
  customtabname: '%essentials_nickname%'
  customtagname: '%essentials_nickname%'
```
Another way is to use commands (`/tab group _DEFAULT_ customtabname %essentials_nickname%`).  
You only need to find correct PlaceholderAPI placeholder from your plugin and use it.  
  
`customtagname` doesn't work by default. It is a property introduced by [Unlimited nametag mode](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-nametag-mode), which you need to enable to make it work. Even then, keep in mind that [you cannot see your own armor stands by default](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-nametag-mode#additional-info), so you will still see your original name, just others won't.  

**WARNING: Do NOT put nickname placeholder into tabprefix/tagprefix! You will end up with double names!**  

# Tips & Tricks
## Tip 1 - Nickname prefix
By default, Essentials prefixes nicknames of players in chat using `~` symbol for nicked players. We can very easily replicate that with [Conditional placeholders](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Conditional-placeholders). First, create a new condition:  
```
conditions:
  nick:
    conditions:
    - '%essentials_nickname%=%player%'
    yes: "%player%"              # If nickname = player name -> player is not nicked
    no: "~%essentials_nickname%" # If nickname != player name -> player is nicked
```
Then, use `%condition:nick%` in your `customtabname` & `customtagname` instead of the placeholder directly.