# About
By default, the server sends information about ping of players to everyone, which you can see in the tablist as the green bar. Some modified clients allow to see the exact value instead of just bars. This feature spoofs ping value of all players to the configured value, hiding their true ping. I don't know why would anyone want to do that, but I got this requested and it was done quickly anyway.

# Configuration
Find this section in your **config.yml**
```
ping-spoof:
  enabled: false
  value: 0
```
To enable the feature, set `enabled: true`.  
When the feature is enabled, everyone's ping value will be shown as value configured in `value` field.  
  
The ping intervals for bars are client sided and are as following:
* Negative value: ✖
* 0 - 149: 5 bars
* 150 - 299: 4 bars
* 300 - 599: 3 bars
* 600 - 999: 2 bars
* 1000+: 1 bar