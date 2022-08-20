# Content
* [About](#about)
* [Disabling in worlds / servers](#disabling-in-worlds--servers)
* [Whitelisting worlds / servers](#whitelisting-worlds--servers)
* [Wildcards](#wildcards)
* [Notes](#notes)

# About
Almost every core feature allows you to control in which worlds / servers it is enabled / disabled.  
Every feature allowing it contains `disable-in-worlds`.  
On BungeeCord, you can also control servers where a feature is disabled. This can be configured in `disable-in-servers` section.  

# Disabling in worlds / servers
Let's take a look at an example. This page will use **header-footer** as an example, but same logic applies to all features.  
```
header-footer:
  disable-in-worlds:
    - disabledworld
  disable-in-servers:
    - disabledserver
```
With this setup, the feature will be disabled in `disabledworld` world and `disabledserver` server.  

# Whitelisting worlds / servers
To disable the feature in all worlds / servers except listed ones, add `WHITELIST` keyword to the list, which will make it a list of enabled worlds / servers instead. Example:  
```
header-footer:
  disable-in-worlds:
    - WHITELIST
    - enabledworld
```

# Wildcards
If all your desired worlds / servers start with the same text, you can use wildcard for cleaner and easier configuration. To use it, add `*` after the shared text. Example:  
```
header-footer:
  disable-in-servers:
    - Lobby-*
```
With this example, the feature will be disabled (or enabled if whitelist is used) in all servers starting with `Lobby-`, such as `Lobby-1`, `Lobby-2`, `Lobby-99` and more.  

# Notes
**Note 1**: Disabling in servers is BungeeCord only.  
**Note 2**: To make disabling in worlds work on BungeeCord, install [TAB-Bridge](https://www.mc-market.org/resources/21641) plugin on backend servers.