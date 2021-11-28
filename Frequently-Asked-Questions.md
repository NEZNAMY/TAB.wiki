# Content
* [How can i make belowname not affect NPCs but keep it for players?](#how-can-i-make-belowname-not-affect-npcs-but-keep-it-for-players)
* [Why does abovename/belowname not work?](#why-does-abovenamebelowname-not-work)
* [Why is player sorting not working?](#why-is-player-sorting-not-working)
* [How to add players to %staffonline% placeholder?](#how-to-add-players-to-staffonline-placeholder-)
* [How do i make %online% not count vanished players?](#how-do-i-make-online-not-count-vanished-players-)
* [How do i disable ping in tablist?](#how-do-i-disable-ping-in-tablist-)
* [So, i enabled unlimited nametag mode understanding it's experimental, but it doesn't seem to work. Why?](#so-i-enabled-unlimited-nametag-mode-understanding-its-experimental-but-it-doesnt-seem-to-work-why-)
* [How to make player heads visible in tablist?](#how-to-make-player-heads-visible-in-tablist-)
* [Where can i find current default config files?](https://github.com/NEZNAMY/TAB/tree/master/src/main/resources)
* [How can I add more columns?](#how-can-i-add-more-columns-in-tablist-)
* [Can i show some text in the variable next to the connection bar in tablist? / Can i change the number's color?](#can-i-show-some-text-in-the-variable-next-to-the-connection-bar-in-tablist---can-i-change-the-numbers-color-)
* [How to use space in prefix/suffix command?](#how-to-use-space-in-prefixsuffix-command)

## How can I make belowname not affect NPCs but keep it for players?
Disable [vanilla belowname](https://github.com/NEZNAMY/TAB/wiki/config.yml#classic-vanilla-belowname), enable [unlimited nametag mode](https://github.com/NEZNAMY/TAB/wiki/config.yml#unlimited-nametag-prefix-suffix-mode) and run `/tab group _OTHER_ belowname &c%health% Health`.

## Why do the abovename/belowname properties not work?
These properties require [Unlimited nametag mode](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-nametag-mode). By default, you won't see your nametag, you will only see other players' nametags. To see your own, use /tab ntpreview. See the [Unlimited nametag mode wiki page](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Unlimited-nametag-mode) for more information.

## Why is player sorting not working?
The most common causes for this include sorting being disabled, weights not being configured correctly in LuckPerms, and enabling sorting by permissions but not configuring it correctly / giving OP to everyone. See [Sorting guide](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Sorting-players-in-tablist) for more information.

## How to add players to the %staffonline% placeholder?
Give them the `tab.staff` permission.

## How do i make %online% not count vanished players?
Use %canseeonline% instead. This placeholder will display the amount of players the viewer can actually see in the tablist. That means vanished admins will still see the real player count because they can see themselves obviously, but (other) players won't.  
Same with %staffonline% -> %canseestaffonline%.
More information about these placeholders is available on the [Placeholders page](https://github.com/NEZNAMY/TAB/wiki/Placeholders).  

## How do i disable the ping in tablist?
`yellow-number-in-tablist: ''`

## So, I enabled unlimited nametag mode understanding it's experimental, but it doesn't seem to work. Why?
This thing shows nametags completely differently than vanilla. As a result, hacked clients that allow you to see your own nametag will not work for this. To see your nametag, you need another person to look at you. You can also use /tab ntpreview to temporarily display your nametag for yourself (the command is a toggle). 

## How to make player heads visible in tablist?
online-mode=true in server.properties. There's no way a cracked player can see heads. If you want your server in offline mode but want to use online connection for premium usernames, check out plugins like [FastLogin](https://www.spigotmc.org/resources/14153/) or [JPremium](https://www.spigotmc.org/resources/27766/) that change connections of premium players to online connections.

## How can I add more columns in tablist?
Players are put into columns by the client, it is not managed by the server. The only way is to get more players. They automatically split into more columns at 21, 41 and 61 players (due to limit of 20 entries per column).
There could be a way in a future to do that aswell as add fake players slots in the tablist but it isn't a priority yet.  
You can check the progress about this feature [here](https://github.com/NEZNAMY/TAB/issues/31).
There are no plans to add support for fake players.

## Can I show some text in the variable next to the connection bar in tablist / Can I change the number's color?
No. There are only 2 options: yellow number or hearts. Nothing else. The color cannot be changed.
However, the [premium version](https://www.mc-market.org/resources/14009/) offers automatic suffix aligning for the same effect but with no limits.

## How to use spaces in prefix/suffix command?
Use "", for example `/tab group owner tabprefix "&2&lOwner&r "`