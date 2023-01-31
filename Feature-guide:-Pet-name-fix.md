# Content
* [About](#about)
* [Enabling](#enabling)
* [Additional info](#additional-info)

# About
As of Minecraft 1.9, Mojang introduced a feature where tamed pets named using nametag item copy nametag properties of their owner. This includes prefix, suffix and nametag visibility rule. As a result, 1.9+ clients on 1.9+ servers will see prefixes of players on their pets as well. They will be completely invisible when unlimited nametag mode is enabled (since it sets nametags to be invisible so it can display armor stands instead).  
Enabling this feature will make tamed animals no longer copy nametag properties from their owner.  
**Before:**  
![image](https://user-images.githubusercontent.com/6338394/215774720-737b7474-681c-42b4-84fd-de9409bba84e.png)  
**After:**  
![image](https://user-images.githubusercontent.com/6338394/215774817-2f981eb8-6827-4456-91c2-6a31ed07c1a7.png)  

# Enabling
To enable this feature, open **config.yml** and set  
```
fix-pet-names:
 enabled: true
```  
If you have TAB installed on BungeeCord, you will need to install [TAB-Bridge](https://www.mc-market.org/resources/21641) on all backend servers to make it work.

# Additional info
After toggling the feature and running /tab reload, players must reconnect to see the change on entities in their range. Making it update immediately on reload would be very complicated and not worth actually doing.  