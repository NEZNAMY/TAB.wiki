# Before  
![](https://images-ext-2.discordapp.net/external/2Jh0uDEmJCkApxkDQaJTI8fA2QHB0mo6CLAPFwL12sQ/https/image.prntscr.com/image/faAIeMY1RlGyPEEEYOzMtg.png)   
# After  
![](https://images-ext-1.discordapp.net/external/YDdQYlsyoQPu6lUDsHY3uxVVWY4EJOme58Jq2STi35w/https/image.prntscr.com/image/aH8iW20BRnGgMa42MoPOvg.png)  

# About
As of Minecraft 1.9 mojang introduced a feature where tamed pets named using nametag item copy nametag properties of their owner. This includes prefix and nametag visibility rule. As a result, 1.9+ clients on 1.9+ servers will see prefixes of players on their pets as well. They will be completely invisible when unlimited nametag mode is enabled as it sets nametags to be invisible so it can display armor stands instead.  
Enabling this feature will make tamed animals no longer copy nametag properties from their owner.  

# Configuration
**Bukkit only - this feature is not available on bungeecord**  
Open **config.yml**,find this setting  
`fix-pet-names: false`  
and set it to **true**. After running /tab reload, players must reconnect to see the change on entities in their range. Making it update immediately on reload would be nearly impossible and not worth the trouble.