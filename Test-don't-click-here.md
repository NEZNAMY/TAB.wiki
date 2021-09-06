# Why most features were deleted on Velocity and full drop may happen in the future

# Content
* [Who is behind it](#who-is-behind-it)
  * [History with TAB](#history-with-tab)
  * [Their behavior](#their-behavior)
* [API](#api)
  * [Lack of functions](#lack-of-functions)
  * [Even present functions have issues](#even-present-functions-have-issues)
  * [Hard to add functions](#hard-to-add-functions)
  * [Constant changes](#constant-changes)
  * [Missing features are unlikely to be added](#missing-features-are-unlikely-to-be-added)
* [Nobody uses it](#nobody-uses-it)
* [Velocity is going abandoned](#velocity-is-going-abandoned)
* [Author is a joke](#author-is-a-joke)

# Who is behind it
## History with TAB
Although every server software is directly led by a different person, it's all the same group of people just with different positions. This originally started with minecraft 1.14.4, where TAB broke and caused issues on version it did not even claim to support at that time (https://github.com/PaperMC/Paper/pull/2038 from the lord Tux himself). I was able to fix the issue and release an update within a few hours (because I was asleep when it happened). However, since that point they called TAB brain-damaged and kept telling everyone to uninstall TAB for the next 2 years, call it buggy while not being able to name a single bug (but since no one asked, they didn't even have to try). 1 year later, a bug in adventure (a library velocity uses) was exposed by TAB, which led to the exact same actions (https://discord.com/channels/319355592605040642/420342659115122688/750941182502371342, the conversation keeps going and everyone just runs at me).

## Their behavior
Every time I say something on one of their discords, I get attacked by the same group of people who seemingly have nothing else to do in their lives than sniping me (see link above; https://discord.com/channels/472484458856185878/472486015525847050/840301445341249557; there's more but can't find it). Last time I was attacked it was when they saw I was tracking Velocity 2 development in the plugin which I was apparently not allowed to. The best part about this is that 1 week later, an announcement was made asking developers to start adding v2 support. And then a few days later they cancelled it.

# API
## Lack of functions
Out of all TAB's functions, only header/footer, bossbar, tablist name formatting and global playerlist (partially) are available on velocity. This makes it not worth installing the plugin on proxy.

## Even present functions have issues
Tablist name format is bound to player uuid, not names. However, velocity has no way of getting player's tablist uuid (they even told me on discord), so that function may or may not work. Same with global playerlist, which might duplicate players because of this. In the end, header/footer is the only actually working feature on velocity.

## Hard to add functions
To make the plugin any worth installing there, I had to add missing features myself by injecting packets velocity is missing. This is obviously not a good solution, however there was no other way. Even this process was complicated, as they refuse to upload velocity proxy module to maven to allow this without manually linking local maven file, which is a pain. I was able to find a way without local file, but it's not as clean, required 2 additional maven projects to be made and just proves they are trying to make it as hard as possible to do this.

## Constant changes
First they decide to use optionals in the code, then make a thread explaining it's useless. For velocity 2 they decide to remove get/set prefixes from methods, shortly after making a thread argumenting if it should be reverted or not. They ask developers to start porting plugins for velocity 2, a few days later it's not a thing anymore. We could go on.

## Missing features are unlikely to be added
Over the past 2 years I requested scoreboard packets to be added 3 times, yet they still show no interest in doing so. At the same time they disliked when BTLP author said he won't add velocity support due to missing features without actually naming them. I named them. It had no effect.  
Someone opened a [pull request](https://github.com/VelocityPowered/Velocity/pull/556) adding team API, which athough is just 1/4 of the missing content, is a good start. Yes, it has flaws, but they were not even pointed at. The PR got declined, because velocity author wants kyori/adventure devs to do this, while they don't. There was no complaint about the actual PR content, which may have caused it.

# Nobody uses it
On top of everything, almost no one uses velocity and those who do, don't use TAB on it. According to bStats, very few are using TAB on velocity right now. Going through all of this for a few free users is simply not worth the time.

# Velocity is going abandoned
[An announcement was made that velocity is going abandoned](https://gist.github.com/astei/9e972b9194288413cf61f82ebed84b65). Although title doesn't say this, the content does. Looking at paper's 200 issues and 100 open PRs from 2-3 years ago it doesn't look like they have any more time to spare. Velocity becoming "a community project" is a KEKW too, when suggested features are not implemented and when PR'ed, declined.

# Author is a joke
What we saw so far was a lot already. But there's more! He decided to accept monthly donations which will turn into more time spent into Velocity.  Although it may not sound weird at first, with the slightly-above-minimum-wage 100$/h rate his current goal is 400$/h month, which will turn into an entire hour (3600 seconds!) every single week put into Velocity development. At time of writing this he is at 47%, which means he will put 28 minutes and 12 seconds every week into Velocity right now. I'm wondering if he sets up the clock for that to not exceed it. I hope this is all a joke, but it doesn't look like it.