# About
This is a collection of random information about the plugin not bound to any specific feature or function.

# Content
* [Bedrock compatibility](#bedrock-compatibility)
* [Updating the plugin](#updating-the-plugin)

# Bedrock compatibility
It is job of plugin allowing bedrock clients to connect (probably Geyser) to correctly translate all packets. If you are experiencing an issue on bedrock but not java, it is not an issue in TAB code.  
  
Currently, TAB does check for bedrock clients only for 1 function:  
* Displaying scoreboard numbers as 1-15 instead of all 0 even if it's set to all 0, because lines would not be ordered correctly.  
  
For TAB to properly detect player as a bedrock player, floodgate and TAB must be installed on the same server instance.

# Updating the plugin
Updating the plugin is always as simple as replacing old jar with the new one.  

If any changes to configuration are made (changed / removed / added), TAB will automatically convert your existing configuration files to the latest format (most notably 2.9.2 -> 3.0.0, but any other changes as well).  

Downgrading is completely unsupported, as old plugin version cannot know what the future config format is / will be. There is no reason for downgrading anyway.