# Frequently Asked Questions

* [Can I use a space in command to set prefix/suffix ? Or do I need to edit it manually in the config ?](#can-i-use-a-space-in-command-to-set-prefixsuffix--or-do-i-need-to-edit-it-manually-in-the-config-)  
* [Can you add scoreboard function ?](#can-you-add-scoreboard-function-)  
* [How do i make %online% not count vanished players ?](#how-do-i-make-online-not-count-vanished-players-)  
* [Is PlaceholderAPI supported ? / PlaceholderAPI placeholders don't work ?!](#is-placeholderapi-supported---placeholderapi-placeholders-dont-work-)  
* [Can i show some text in the variable next to the connection bar in tablist ? / Can i change the number's color ?](#can-i-show-some-text-in-the-variable-next-to-the-connection-bar-in-tablist---can-i-change-the-numbers-color-)  
* [How to make player heads visible in tablist ?](#how-to-make-player-heads-visible-in-tablist-)  
* [So, i enabled unlimited nametag mode understanding it's experimental, but it doesn't seem to work. Why ?](#so-i-enabled-unlimited-nametag-mode-understanding-its-experimental-but-it-doesnt-seem-to-work-why-)  
* [How do i disable the ping in tablist ?](#how-do-i-disable-ping-in-tablist-)  
* [Where can i find current default config ?](https://github.com/NEZNAMY/TAB/tree/master/src/resources)  
* [How to add players to %staffonline% placeholder ?](#how-to-add-players-to-staffonline-placeholder-)  
* [Why is player sorting not working ?](https://github.com/NEZNAMY/TAB/wiki/Why-is-player-sorting-not-working-%3F)  
* [Why does %rank% say "No Rank" ?](#why-does-rank-say-no-rank-)  

## Can I use a space in command to set prefix/suffix ? Or do I need to edit it manually in the config ?
Yes, you can use spaces in command, but the space can't be the first or last character (for example prefix "**&4Admin &f**" instead of "&4Admin&f " and "**&f &6Suffix**" as a suffix instead of " &6Suffix").  

## Can you add scoreboard function ?
Check out the premium version with scoreboard feature and more https://www.mc-market.org/resources/14009/  

## How do i make %online% not count vanished players ?
Use %canseeonline% instead (vanished admins will still see the real count because they can see themselves obviously, but (other) players won't). Same with %staffonline% -> %canseestaffonline%.  

## Is PlaceholderAPI supported ? / PlaceholderAPI placeholders don't work ?!
PlaceholderAPI is supported and plugin is hooking into PlaceholderAPI correctly. If some placeholder doesn't work, make sure you have appropriate expansion downloaded.
Relational placeholders were tested and confirmed to be working by a few people too. If you still can't get PlaceholderAPI placeholders to work, you can ask for help on [PlaceholderAPI's discord server](https://helpch.at/discord).  

## Can i show some text in the variable next to the connection bar in tablist ? / Can i change the number's color ?
No, there are only 2 options: yellow number and hearts. Nothing else, color cannot be changed.
However, [premium version](https://www.mc-market.org/resources/14009/) offers automatic suffix aligning for the same effect but with no limits.  

## How to make player heads visible in tablist ?
online-mode=true in server.properties or get a plugin like [FastLogin](https://www.spigotmc.org/resources/14153/) that changes connections of premium players to online connections. There's no way a cracked player can see heads.  

## So, i enabled unlimited nametag mode understanding it's experimental, but it doesn't seem to work. Why ?
This thing shows nametags completely differently than vanilla. As a result, hacked clients that allow you to see your own nametag will not work for this. To see the result, you need another person to look at you. You can also use /tab ntpreview to temporarily display the text for yourself (the command is a toggle).  

## How do i disable ping in tablist ?
yellow-number-in-tablist: ''  

## How to add players to %staffonline% placeholder ?
As mentioned on placeholders page and in default config too, give them tab.staff permission.  

## Why does %rank% say "No Rank" ?
Your permission group is not defined in [rank-aliases](https://github.com/NEZNAMY/TAB/wiki/config.yml#rank-aliases).