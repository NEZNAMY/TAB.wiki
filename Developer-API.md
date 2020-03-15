Due to several requests, API was added into the plugin. To use it, import `me.neznamy.tab.api.TABAPI` class.  
This will unlock you several static methods:
* [boolean **isUnlimitedNameTagModeEnabled**()](#boolean-isunlimitednametagmodeenabled)  
* [void **enableUnlimitedNameTagModePermanently**()](#void-enableunlimitednametagmodepermanently)  
* [void **setValueTemporarily**(UUID player, EnumProperty type, String value)](#void-setvaluetemporarilyuuid-player-enumproperty-type-string-value)  
* [void **setValuePermanently**(UUID player, EnumProperty type, String value)](#void-setvaluepermanentlyuuid-player-enumproperty-type-string-value)  
* [String **getTemporaryValue**(UUID player, EnumProperty type)](#string-gettemporaryvalueuuid-player-enumproperty-type)  
* [boolean **hasTemporaryValue**(UUID player, EnumProperty type)](#boolean-hastemporaryvalueuuid-player-enumproperty-type)  
* [boolean **void removeTemporaryValue**(UUID player, EnumProperty type)](#boolean-void-removetemporaryvalueuuid-player-enumproperty-type)
* [String **getOriginalValue**(UUID player, EnumProperty type)](#string-getoriginalvalueuuid-player-enumproperty-type)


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

# TO-DO
```
	/**
	 * Makes player's nametag invisible until server restart/reload or /plugman reload tab
	 * @param player UUID of player
	 * @see showNametag 
	 * @see hasHiddenNametag
	 * @since 2.4.12
	 */
	public static void hideNametag(UUID player);
	
	
	/**
	 * Makes player's nametag visible again
	 * @param player UUID of player
	 * @see hideNametag
	 * @see hasHiddenNametag
	 * @since 2.4.12
	 */
	public static void showNametag(UUID player);
	
	
	/**
	 * Return whether player has hidden nametag or not
	 * @param player UUID of player
	 * @return Whether player has hidden nametag or not
	 * @since 2.4.12
	 * @see hideNametag
	 * @see showNametag
	 */
	public static boolean hasHiddenNametag(UUID player);
	
	
	/**
	 * Registers a player placeholder (placeholder with player-specific output)
	 * @param placeholder - Placeholder handler
	 * @since 2.6.5
	 * @see registerServerPlaceholder
	 * @see registerServerConstant
	 */
	public static void registerPlayerPlaceholder(PlayerPlaceholder placeholder);
	
	
	/**
	 * Registers a server placeholder (placeholder with same output for all players)
	 * @param placeholder - Placeholder handler
	 * @since 2.6.5
	 * @see registerPlayerPlaceholder
	 * @see registerServerConstant
	 */
	public static void registerServerPlaceholder(ServerPlaceholder placeholder);
	
	
	/**
	 * Registers a server constant (constant with same output for all players)
	 * @param constant - Constant handler
	 * @since 2.7.0
	 * @see registerPlayerPlaceholder
	 * @see registerServerPlaceholder
	 */
	public static void registerServerConstant(ServerConstant constant);
```