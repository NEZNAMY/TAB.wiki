![](https://images-ext-2.discordapp.net/external/Jm9G7_fX8Rq4KU-Syj57W2a_leel380bZ4lmd6c0vBs/https/image.prntscr.com/image/qvuAdtgZTDeZ4IeABi8I3g.png)

# About
Minecraft feature **introduced in 1.8** showing text above and below playerlist. It cannot be displayed on 1.7 clients in any way.  

# Enabling
To enable this feature, open **config.yml** and set  
```
header-footer:
  enabled: true
```

# Configuring  
The example above is using this configuration:  
```
header-footer:
  header:
  - "This is the first line of header"
  - "2nd line of header"
  footer:
  - "This is the first line of footer"
  - "2nd line of footer"
```

It is the default header/footer for everyone, unless overridden in some way.  
You can configure per-user, per-group and per-world (and combination of those) header/footer.  
  
An example of per-group header and footer could look like this:  
```
Groups:
  example:
    header:
      - "This is a header for example group"
    footer:
      - "This is a footer for example group"
```