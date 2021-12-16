## Why
ViaVersion offers a check for packet per second limit and kick those sending more.  
  
TAB contributes towards this when installed on bungecord and [PlaceholderAPI support on bungeecord](https://github.com/NEZNAMY/TAB/wiki/How-to-set-up-PlaceholderAPI-support-on-bungeecord) is set up and used. This is due to plugin message packets going through the player to retrieve placeholder outputs. To minimize this problem, you have 2 options:  

## Fix #1 - Reducing amount of packets sent  
To reduce amount of packets sent by the plugin to refresh placeholders, you must increase refresh intervals of those. This is explained at [Optimizing the plugin - Placeholder refresh intervals](https://github.com/NEZNAMY/TAB/wiki/Optimizing-the-plugin#2---placeholder-refresh-intervals).  
  
## Fix #2 - Increase/remove the limit in ViaVersion config
Open viaversion config.yml and find these options:  
`max-pps: 800` - increase it (try doubling until the issue is gone), or set to `-1` to disable the check  
  
`tracking-period: 6` - this can be set to `-1` to disable the feature  
`tracking-warning-pps: 120` - try increasing it  