# Content
* [About](#about)
* [Who is behind it](#who-is-behind-it)
  * [History with TAB](#history-with-tab)
  * [Their behavior](#their-behavior)
  * [Bug report feedback](#bug-report-feedback)
* [API](#api)
  * [Lack of functions](#lack-of-functions)
  * [Even present functions have issues](#even-present-functions-have-issues)
  * [Hard to add functions](#hard-to-add-functions)
  * [Constant changes](#constant-changes)
  * [Missing features are unlikely to be added](#missing-features-are-unlikely-to-be-added)
* [Lack of users](#lack-of-users)

# About
This page, although in chaotic order, explains both subjective and objective reasons why I don't want to support Velocity. It is more complicated than BungeeCord, has far less features, has toxic community and on top of it not many users are actually interested to run TAB on Velocity. In the current state, the plugin should kinda work on Velocity, but there is go guarantee it will in the future, as I may decide to drop the support entirely.

# Who is behind it
## History with TAB
Although every server software is directly led by a different person, it's all the same group of people just with different positions. This originally started with minecraft 1.14.4, where TAB broke and caused issues on version it did not even claim to support at that time (https://github.com/PaperMC/Paper/pull/2038 from the great Tux himself). I was able to fix the issue and release an update within a few hours (because I was asleep when it happened). However, since that point they called TAB brain-damaged and kept telling everyone to uninstall TAB for the next 2 years, call it buggy while not being able to name a single bug (but since no one asked, they didn't even have to try).  

## Their behavior
Every time I say something on one of their discords (kyori, old velocity discord), I get attacked by the same group of people who seemingly have nothing else to do in their lives than sniping me (see link above; https://discord.com/channels/472484458856185878/472486015525847050/840301445341249557; there's more but I can't find it).  
Last time I was attacked it was when they saw I was tracking Velocity 2 development in the plugin which I was apparently not allowed to.  
![image](https://user-images.githubusercontent.com/6338394/155391053-0eb686a3-f05c-4696-866c-ae6c65f2e5da.png)  
![image](https://user-images.githubusercontent.com/6338394/155391073-861f50c3-fa7e-4940-b5ee-cfcfe05d5e92.png)  
![image](https://user-images.githubusercontent.com/6338394/155391098-e4525368-6c60-4440-a39f-66906775c6dc.png)  
The best part about this is that 1 week later, an announcement was made asking developers to start adding v2 support. And then a few days later they cancelled it because why not.

## Bug report feedback
About a year ago, a bug in adventure (a library velocity uses) was exposed by TAB, which led to the plugin getting called brain-damaged again (https://discord.com/channels/319355592605040642/420342659115122688/750941182502371342 - kyori discord, idk if the link still works) and everyone just ran with irrelevant messages at me when I was asking for explanation behind their statements, which I didn't even end up getting.  
  
Later, when I found another kyori bug related to bossbars, I decided to not tell them to avoid this situation again and implemented a workaround with comments explaining why the code looks the way it does. Apparently someone is reading my commits afterall, because despite me not telling anyone, the next day the bug was fixed saying "someone found this bug, but decided not to report it". Then again, I was told on their discord that it's my fault, trying to use bossbar function on proxy, which should not be used on proxy, but backend servers. Great.  

# API
## Lack of functions
Out of all TAB's functions, only header/footer, bossbar, tablist name formatting (partially) and global playerlist (partially) are available on velocity. This makes it not worth installing the plugin on proxy.

## Even present functions have issues
Tablist name format is bound to player uuid, not names. However, velocity has no way of getting player's tablist uuid (they even told me on discord), so that function may or may not work. Same with global playerlist, which might duplicate players because of this. In the end, header/footer is the only actually working feature on velocity.

## Hard to add functions
To make the plugin any worth installing there, I had to add missing features myself by injecting packets velocity is missing. This is obviously not a good solution, however there was no other way. Even this process was complicated, as they refuse to upload velocity proxy module to maven to allow this without manually linking local maven file, which is a pain. I was able to find a way without local file, but it's not as clean, required 2 additional maven projects to be made and just proves they are trying to make it as hard as possible to do this. I ended up dropping that entirely.  

## Constant changes
First they decide to use optionals in the code, then make a thread explaining it's useless. For velocity 2 they decide to remove get/set prefixes from methods, shortly after making a thread argumenting if it should be reverted or not. They ask developers to start porting plugins for velocity 2, a few days later it's not a thing anymore. We could go on.

## Missing features are unlikely to be added
Over the past 2 years I requested scoreboard packets to be added 3 times, as well as many many other users, yet they still show no interest in doing so. At the same time they disliked when BTLP author said he won't add velocity support due to missing features without actually naming them. I named them. It had no effect.  
Someone opened a [pull request](https://github.com/VelocityPowered/Velocity/pull/556) adding team API, which athough is just 1/4 of the missing content, is a good start. Yes, it has flaws, but they were not even pointed at. The PR got declined, because velocity author wants kyori/adventure devs to do this, while they don't. There was no complaint about the actual PR content, which may have caused it.

# Lack of users
On top of everything, amount of people using TAB is velocity is just really low and not worth all the trouble and time, especially for a free opensource project.