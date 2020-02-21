Due to several requests, API was added into the plugin. To use it, import `me.neznamy.tab.api.TABAPI` class. This will unlock you several static methods.

Methods:
* [boolean isUnlimitedNameTagModeEnabled()](#boolean-isunlimitednametagmodeenabled)  
* [void enableUnlimitedNameTagModePermanently()](#void-enableunlimitednametagmodepermanently)  
* [void setValueTemporarily(UUID player, EnumProperty type, String value)](#void-setvaluetemporarilyuuid-player-enumproperty-type-string-value)  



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


# TO-DO
```
	/**
	 * Changes the requested property of a player permanently (saved into config too)
	 * @param player UUID of player
	 * @param type Type of property
	 * @param value The value to be used
	 * @since 2.5.3
	 */
	public static void setValuePermanently(UUID player, EnumProperty type, String value);
	
	
	/**
	 * Returns temporary value of player's property or null if not set
	 * @param player UUID of player
	 * @param type Type of property
	 * @return Temporary value of player's property or null if not set
	 * @see hasTemporaryValue
	 * @see setValueTemporarily
	 * @since 2.5.3
	 */
	public static String getTemporaryValue(UUID player, EnumProperty type);
	
	
	/**
	 * Returns Whether player has temporary value or not
	 * @param player UUID of player
	 * @param type Type of property
	 * @return Whether player has temporary value or not
	 * @since 2.5.3
	 */
	public static boolean hasTemporaryValue(UUID player, EnumProperty type);
	
	
	/**
	 * Removes temporary value from player if set
	 * @param player UUID of player
	 * @param type Type of property
	 * @since 2.5.3
	 */
	public static void removeTemporaryValue(UUID player, EnumProperty type);
	
	
	/**
	 * Returns original value of property of player
	 * @param player UUID of player
	 * @param type Type of property
	 * @return Original value of property of player
	 * @since 2.5.3
	 */
	public static String getOriginalValue(UUID player, EnumProperty type);
	
	
	/**
	 * Sends requested header and footer to player
	 * @param player UUID of player
	 * @param header Header
	 * @param footer Footer
	 * @since 2.4.12
	 */
	public static void sendHeaderFooter(UUID player, String header, String footer);
	
	
	/**
	 * Sends empty header/footer to a player
	 * @param player UUID of player
	 * @since 2.4.12
	 */
	public static void clearHeaderFooter(UUID player);
	
	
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