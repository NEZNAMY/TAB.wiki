# Content
* [`%vault-suffix%` in prefix](#vault-suffix-in-prefix)
* [`%vault-prefix%` for every groups](##vault-prefix-for-every-groups)
* [LuckPerms tracks placeholders](#luckperms-tracks-placeholders)

# `%vault-suffix%` in prefix
You want to use `%vault-suffix%` in the prefix but don't think it works because it's for the suffix ?  
Then you're wrong ! Placeholders can be used anywhere, `%vault-prefix%` or `%vault-suffix%` are just the placeholders' names, you can use them wherever you want.  
You could for example put %vault-prefix% in the `tagsuffix` and `%vault-suffx%` in the `tagprefix`, it depends on what you want, it's completely customizable !

# `%vault-prefix%` for every groups
So, you configured every groups, and they ALL have `%vault-prefix%` as `tagprefix` and `tabprefix` (or any other property as seen right above) ?  
Then let me tell you that, it isn't a really efficient and clean way.  
If every groups have the same thing for each properties, you can simply  assign them to the `_OTHER_` group, this way, your configuration will look way less massive =)

# LuckPerms Tracks Placeholders