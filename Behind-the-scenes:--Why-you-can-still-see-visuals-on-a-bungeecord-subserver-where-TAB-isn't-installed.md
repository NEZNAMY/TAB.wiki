# The problem
When connected to a server under a bungeecord network, switching server into one where TAB isn't installed will result in majority of features (most notably header/footer and bossbar) still being displayed despite TAB not being installed there. This is not a bug.

# Cause
When switching servers, bungeecord makes the client think it's just switching world since it's impossible to actually switch a server like that. That's what the bungeecord core is based on. The client does not reset header/footer or anything when switching worlds and keeps the current value, keeping it when switching to a server where TAB isn't installed. It is not possible to send reset packets on quit since the moment bukkit server receives quit request the connection is dead and does not accept any more packets.

# Solution #1
First solution is [installing TAB on bungeecord](https://github.com/NEZNAMY/TAB/wiki/Installation#bungeecord) instead and configuring [Disabling features in servers](https://github.com/NEZNAMY/TAB/wiki/Disabling-features-in-worlds-%7C-servers#bungee). When switching to a server where the features should be disabled, TAB will properly send reset packets to clear the visuals.

# Solution #2
Instead of uninstalling TAB from servers where you don't want header/footer (or just disabling the feature), keep it enabled, but make both header and footer empty. TAB will then send empty packets that clear header/footer. This however doesn't work on bossbar.  