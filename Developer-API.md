Due to several requests, API was added into the plugin. To use it, import `me.neznamy.tab.api.TABAPI` class.  
This will unlock you several static methods.

# Content
* [boolean **isUnlimitedNameTagModeEnabled**()](#boolean-isunlimitednametagmodeenabled)  
* [void **enableUnlimitedNameTagModePermanently**()](#void-enableunlimitednametagmodepermanently)  
* [void **setValueTemporarily**(UUID player, EnumProperty type, String value)](#void-setvaluetemporarilyuuid-player-enumproperty-type-string-value)  
* [void **setValuePermanently**(UUID player, EnumProperty type, String value)](#void-setvaluepermanentlyuuid-player-enumproperty-type-string-value)  
* [String **getTemporaryValue**(UUID player, EnumProperty type)](#string-gettemporaryvalueuuid-player-enumproperty-type)  
* [boolean **hasTemporaryValue**(UUID player, EnumProperty type)](#boolean-hastemporaryvalueuuid-player-enumproperty-type)  
* [boolean **void removeTemporaryValue**(UUID player, EnumProperty type)](#boolean-void-removetemporaryvalueuuid-player-enumproperty-type)
* [String **getOriginalValue**(UUID player, EnumProperty type)](#string-getoriginalvalueuuid-player-enumproperty-type)
* [void **hideNametag**(UUID player)](#void-hidenametaguuid-player)
* [void **showNametag**(UUID player)](#void-shownametaguuid-player)
* [void **hasHiddenNametag**(UUID player)](#void-hashiddennametaguuid-player)
* [void **registerPlayerPlaceholder**(PlayerPlaceholder placeholder)](#void-registerplayerplaceholderplayerplaceholder-placeholder)
* [void **registerServerPlaceholder**(ServerPlaceholder placeholder)](#void-registerserverplaceholderserverplaceholder-placeholder)
* [void **registerServerConstant**(ServerConstant constant)](#void-registerserverconstantserverconstant-constant)


## boolean isUnlimitedNameTagModeEnabled()  
**Since:** 2.4.12  
**Description:** Returns true if unlimited nametag mode is enabled, false if disabled.  

## void enableUnlimitedNameTagModePermanently()  
**Since:** 2.4.12  
**Description:** Enables unlimited nametag mode permanently (also saves into config) and reloads the plugin.  
**Throws:** **IllegalStateException** if called on BungeeCord/Velocity  

## void setValueTemporarily(UUID player, EnumProperty type, String value)  
**Since:** 2.5.3  
**Description:** Changes player's property temporarily to requested value (until server restart, reload or /tab reload)  
**Param** `player`: UUID of player to modify  
**Param** `type`: type of property to change  
**Param** `value`: the value to be used  

## void setValuePermanently(UUID player, EnumProperty type, String value)
**Since:** 2.5.3  
**Description:** Changes player's property permanently to requested value (also saved into config)  
**Param** `player`: UUID of player to modify  
**Param** `type`: type of property to change  
**Param** `value`: the value to be used  

## String getTemporaryValue(UUID player, EnumProperty type)
**Since:** 2.5.3  
**Description:** Returns temporary value of player's property or null if no temporary (API) value is set  
**Param** `player`: UUID of player  
**Param** `type`: type of property  

## boolean hasTemporaryValue(UUID player, EnumProperty type)
**Since:** 2.5.3  
**Description:** Returns whether player has temporary value of requested type or not  
**Param** `player`: UUID of player  
**Param** `type`: type of property  

## boolean void removeTemporaryValue(UUID player, EnumProperty type)
**Since:** 2.5.3  
**Description:** Removes temporary value from player if set  
**Param** `player`: UUID of player  
**Param** `type`: type of property to remove  

## String getOriginalValue(UUID player, EnumProperty type)
**Since:** 2.5.3  
**Description:** Returns original value of property of player (set by the plugin, not API)  
**Param** `player`: UUID of player  
**Param** `type`: type of property  

## void hideNametag(UUID player)
**Since:** 2.4.12  
**Description:** Makes player's nametag invisible to all players  
**Param** `player`: UUID of player  

## void showNametag(UUID player)
**Since:** 2.4.12  
**Description:** Makes player's nametag visible again  
**Param** `player`: UUID of player  

## void hasHiddenNametag(UUID player)
**Since:** 2.4.12  
**Description:** Return whether player has hidden nametag using the API or not  
**Param** `player`: UUID of player  

## void registerPlayerPlaceholder(PlayerPlaceholder placeholder)
**Since:** 2.6.5  
**Description:** Registers a player placeholder (placeholder with player-specific output)  
**Param** `placeholder`: Placeholder handler  
**Example**:
```
//the 1000 is refresh cooldown in milliseconds
TABAPI.registerPlayerPlaceholder(new PlayerPlaceholder("%myPlaceholder%", 1000) {
	public String get(ITabPlayer p) {
		return "Hello " + p.getName();
	}
});
```

## void registerServerPlaceholder(ServerPlaceholder placeholder)
**Since:** 2.6.5  
**Description:** Registers a server placeholder (placeholder with same output for all players)  
**Param** `placeholder`: Placeholder handler  
**Example**:
```
//the 1000 is refresh cooldown in milliseconds
TABAPI.registerServerPlaceholder(new ServerPlaceholder("%myPlaceholder%", 1000) {
	public String get() {
		return "Hello";
	}
});
```

## void registerServerConstant(ServerConstant constant)
**Since:** 2.7.0  
**Description:** Registers a server constant (constant with same output for all players)  
**Param** `constant`: Constant handler  
**Example**:
```
TABAPI.registerServerConstant(new ServerConstant("%myConstant%") {
	public String get() {
		return "Hello";
	}
});
```