Due to several requests, API was added into the plugin. To use it, import `me.neznamy.tab.api.TABAPI` class. This will unlock you several static methods.
```
/**
 * Returns true if enabled, false if disabled
 * @return Whether unlimited nametag mode is enabled or not
 * @see enableUnlimitedNameTagModePermanently
 * @since 2.4.12
 */
public static boolean isUnlimitedNameTagModeEnabled();


/**
 * Enables unlimited nametag mode permanently in config
 * @throws IllegalStateException if called from a proxy
 * @see isUnlimitedNameTagModeEnabled
 * @since 2.4.12
 */
public static void enableUnlimitedNameTagModePermanently();


/**
 * Changes the requested property of a player temporarily (until next restart, reload or /tab reload)
 * @param player UUID of player
 * @param type Type of property
 * @param value The value to be used
 * @since 2.5.3
 */
public static void setValueTemporarily(UUID player, EnumProperty type, String value);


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
 */
public static void registerPlayerPlaceholder(PlayerPlaceholder placeholder) {
	Placeholders.playerPlaceholders.add(placeholder);
}
	
	
/**
 * Registers a server placeholder (placeholder with same output for all players)
 * @param placeholder - Placeholder handler
 * @since 2.6.5
 * @see registerPlayerPlaceholder
 */
public static void registerServerPlaceholder(ServerPlaceholder placeholder) {
	Placeholders.serverPlaceholders.add(placeholder);
}
```