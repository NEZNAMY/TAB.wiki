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
* [Conclusion](#conclusion)

# About
This page, (although in chaotic order), explains both subjective and objective reasons why I don't want to support Velocity. It is more complicated than BungeeCord, has far less features, has toxic community and on top of it not many users are actually interested to run TAB on Velocity. In the current state, the plugin should partially work on Velocity, but there is no guarantee it will be supported in the future, as I may decide to drop the support entirely.  

# Who is behind it
## History with TAB
Although most server software is led by a different individual, it's quite frequently ran by the same group of people with different positions. This chaos all began with Minecraft 1.14.4, where TAB broke and caused issues on a version that it did not even claim to support at the time: (https://github.com/PaperMC/Paper/pull/2038, from the great Tux himself). I was able to fix the issue and release an update within a few hours (because I was asleep when it happened). However, since that day, they continually called TAB “brain-damaged” and kept telling everyone to uninstall TAB for the next 2 years, calling it buggy whilst still not being able to name a single bug (but since no one asked, they didn't even have to try).  

## Their behavior
Every time I say something on one of their Discord servers; (kyori, old Velocity Discord), I get attacked by the same group of people whom seemingly have nothing better to be doing, other than sniping me: (see link above; https://discord.com/channels/472484458856185878/472486015525847050/840301445341249557; there's more but I cannot find it).
Last time I was attacked was when they saw I was tracking Velocity 2.0 development with my plugin, which I was apparently not allowed to do.  
![image](https://user-images.githubusercontent.com/6338394/155391053-0eb686a3-f05c-4696-866c-ae6c65f2e5da.png)  
![image](https://user-images.githubusercontent.com/6338394/155391073-861f50c3-fa7e-4940-b5ee-cfcfe05d5e92.png)  
![image](https://user-images.githubusercontent.com/6338394/155391098-e4525368-6c60-4440-a39f-66906775c6dc.png)  
The best part about this is that 1 week later, an announcement was made asking developers to start adding v2 support. And then a few days later they cancelled it because why not.  
  
Just search up "tab" on kyori discord and you'll find a lot of random shit like this  
![image](https://user-images.githubusercontent.com/6338394/155405000-6f4c447a-47a8-4f5f-ae9c-1cb9fc81ab29.png)


## Bug report feedback
About a year ago, a bug in Adventure (a library Velocity uses) was exposed by TAB, which led to the plugin getting called "brain-damaged" again and again. Everyone just threw irrelevant messages at me when I was asking for explanation behind their statements, which I didn't even end up getting.  
![image](https://user-images.githubusercontent.com/6338394/155401304-ecbdbe74-4c52-4d47-a251-d99a8c926a09.png)
![image](https://user-images.githubusercontent.com/6338394/155401318-6314d485-e6df-438c-a4c5-3f210861663a.png)
![image](https://user-images.githubusercontent.com/6338394/155401337-68628d73-5657-4ef9-a5b4-f3ba29f497b6.png)
![image](https://user-images.githubusercontent.com/6338394/155401354-479d0cc1-654d-4f21-8bd0-59e937da754b.png)
![image](https://user-images.githubusercontent.com/6338394/155401372-7e5a8b94-17b1-4ca2-933c-a7dd9a3d2991.png)
![image](https://user-images.githubusercontent.com/6338394/155401385-03d76ecf-f840-4f75-bd01-5b2e53086d85.png)
![image](https://user-images.githubusercontent.com/6338394/155401436-0904de8e-02e0-4a72-82bd-0f3859c283e6.png)
![image](https://user-images.githubusercontent.com/6338394/155401480-4066b86a-b7c3-4b4c-88dc-aa0d0a083b42.png)
![image](https://user-images.githubusercontent.com/6338394/155401508-2e59a1f9-74f2-4596-af7c-17cee17ec361.png)
![image](https://user-images.githubusercontent.com/6338394/155401540-7238c94e-45ea-46f8-b174-9cd504a37ccf.png)
![image](https://user-images.githubusercontent.com/6338394/155401577-253639d4-2efe-4c91-a504-013059a64e82.png)
![image](https://user-images.githubusercontent.com/6338394/155401598-cc540a77-a12b-40f9-bfd8-7f3d77058b52.png)  
and so on..

  
Later, when I found another Kyori bug related to boss bars, I decided to not tell them to avoid this situation again and implemented a workaround with comments explaining why the code looks the way it does. Apparently, someone is reading my commits after all, because despite me not telling anyone, the next day the bug was fixed saying "someone found this bug, but decided not to report it." Then again, I was told on their Discord that it's my fault, for trying to use the boss bar function on proxy, which should not be used on proxy; rather, backend servers. Great.  
This conversation all played out on the no longer existing Velocity Discord, so I cannot attach screenshots.  

# API
## Lack of functions
Out of all TAB's functions, only header/footer, bossbar, tablist name formatting (partially) and global playerlist (partially) are available on Velocity. This makes it not worth installing on proxy.  

## Even present functions have issues
Tablist name format is bound to player UUID, not names. However, Velocity has no way of getting player's tablist UUID; (they even told me on Discord), so that function may or may not work. Same with global playerlist, which might duplicate players because of this. In the end, header/footer is the only fully working feature on Velocity.  

## Hard to add functions
To make the plugin any bit worth installing on Velocity, I had to add missing features myself by injecting packets that Velocity is missing. This is obviously not a good solution; however, there was no other way. Even this process was complicated, as they refuse to upload the Velocity proxy module to maven to allow this without manually linking the local maven file, which is a pain. I was able to find a way without local file, but it's not as clean, required two additional maven projects to be made and just proves they are trying to make it as hard as possible to do this. I ended up dropping that entirely.  

## Constant changes
First, they decided to use 'optionals' in the code, then make a thread explaining that it's useless. For Velocity 2.0, they decided to remove get/set prefixes from methods, shortly after making a thread arguing if it should be reverted or not. They ask developers to start porting plugins for Velocity 2.0. Just a few days later, it's not a thing anymore. We could go on and on.  

## Missing features are unlikely to be added
Over the past two years, I've requested scoreboard packets to be added three times, as well as many, many other users did previously and still request; yet, they still show no interest in doing so. At the same time, they disliked when the BTLP author said that he 'won't add Velocity support due to missing features without actually naming them.' I named them. It made no difference.  
  
Someone opened a [pull request](https://github.com/VelocityPowered/Velocity/pull/556) adding team API, (which although is just 1/4 of the missing content), is a good start. Yes, it has flaws, but they were not even pointed at. The PR got declined, because the Velocity author wants Kyori/Adventure developers to do this, yet still while they don't. There was no complaint about the actual PR content, which may have caused it.  
  
As shown in the PR above, no one is interested to add any functions, everyone is just forwarding requests to others, (Velocity wants Kyori to implement a scoreboard API, while they don't want to do it (or Idk, I lost track there)).  

# Lack of users
On top of everything, the number of people using TAB on Velocity is simply really low and not worth all of the trouble and time, especially for a free open source project.  

# Conclusion
Asking me to add support for Velocity is like asking me to stop doing what I enjoy and instead focus on something that I do not. It's frustrating having to implement features with an API that has virtually no flexibility. To make things worse, dealing with toxic assholes whenever I find a bug/push a feature request; just to have very poor functionality on server software that I don't use nor ever will. For no financial reward, requested by users of a free open source project. Meanwhile, my friends say they earn actual money by coding in their free time, which they can actually use to pay for things with, as well as saying how friendly and respectable their employers/colleagues are about the fact they still study and have limited time. And here I am, doing this and dealing with this community. Doesn't sound too good anymore, does it?  
  
Ever since Minecraft plugins were first developed, authors were not considered humans; rather, are treated as a source of free software which can be used to gain profit off of running Minecraft servers. Since authors are trying to be nice, they fix reported bugs and add requested features, which are being abused by end-users that are taking all of this for granted. For the first time ever, I will consider abusing the powers given to me by creating a plugin - the ability to modify its code and intentionally not implement requested functionality.  
  
Velocity team doesn't realize that by supporting Velocity I made it one step easier for server owners to switch to a new server platform, thanks to more plugins being available. I am not asking for anything in return from them, I did it by myself to help Velocity grow, but their toxic feedback is completely inappropriate and proves that they don't care at all. If they don't care about their software, why should I?  
  
Consider this as a form of protest, if you wish.