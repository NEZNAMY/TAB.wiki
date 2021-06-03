# Content
* [Who is behind it](#who-is-behind-it)
  * [History with TAB](#history-with-tab)
  * [Their behavior](#their-behavior)
* [API](#api)
  * [Lack of functions](#lack-of-functions)
  * [Even present functions have issues](#even-present-functions-have-issues)
  * [Hard to add functions](#hard-to-add-functions)
  * [Constant changes](#constant-changes)
* [Nobody uses it](#nobody-uses-it)

# Who is behind it
## History with TAB
Although every server software is directly led by a different person, it's all the same group of people just with different positions. This originally started with minecraft 1.14.4, where TAB broke and caused issues on version it did not even claim to support at that time (https://github.com/PaperMC/Paper/pull/2038 from the lord Tux himself). I was able to fix the issue and release an update within a few hours (because I was asleep when it happened). However, since that point they called TAB brain-damaged and kept telling everyone to uninstall TAB for the next 2 years, call it buggy while not being able to name a single bug (but since no one asked, they didn't even have to try). 1 year later, a bug in adventure (a library velocity uses) was exposed by TAB, which led to the exact same actions (https://discord.com/channels/319355592605040642/420342659115122688/750941182502371342, the conversation keeps going and everyone just runs at me).

## Their behavior
Every time I say something on one of their discords, I get attacked by the same group of people who seemingly have nothing else to do in their lives than sniping me (see link above; https://discord.com/channels/472484458856185878/472486015525847050/840301445341249557; there's more but can't find it. Last time it was when they saw I was tracking Velocity 2 development in the plugin which I was apparently not allowed to. The best part about this is that 1 week later, an announcement was made asking developers to start adding v2 support.

# API
## Lack of functions
Out of all TAB's functions, only header/footer, tablist name formatting and global playerlist are available on velocity. This makes it not worth installing the plugin on proxy.

## Even present functions have issues
Tablist name format is bound to player uuid, not names. However, velocity has no way of getting player's tablist uuid (they even told me on discord), so that function may or may not work. Same with global playerlist, which might duplicate players because of this. In the end, header/footer is the only actually working feature on velocity.

## Hard to add functions
To make the plugin any worth installing there, I had to add missing features myself by injecting packets velocity is missing. This is obviously not a good solution, however there is no choice. Even this process was complicated, as they refuse to upload velocity proxy module to maven to allow this. It can obviously still be done in different ways, but it's not as clean and just proves they are trying to make it as hard as possible

## Constant changes
First they decide to use optionals in the code, then make a thread explaining it's useless. For velocity 2 they decide to remove get/set prefixes from methods, shortly after making a thread argumenting if it should be reverted or not. They ask developers to start porting plugins for velocity 2, a few days later it's not a thing anymore.

# Nobody uses it
On top of everything, almost no one uses velocity and those who do, don't use TAB on it. According to bStats, only a single velocity server is using TAB right now. Going through all of this for just a single server (even that one is using free version btw) is simply a bad deal.