# Content
* [Introduction](#introduction)
* [Usage](#usage)
* [Invalid code handling](#invalid-code-handling)
* [Compatibility with old clients](#compatibility-with-old-clients)
* [Disabling support](#disabling-support)

## Introduction
As of 1.16 mojang introduced RGB color support. This allows us to use 256^3 different colors instead of the original 16 ones.  
  
## Usage
Supported RGB formats:  
`#******`  
`&#******`  
`{#******}`  
`#<******>`  
`&x&*&*&*&*&*&*`  

Gradients:  
`<#******>Text</#******>`  
`{#******>}Text{#******<}`  
`<$#******>Text<$#******>`  

TAB uses the first by default, but is able to accept the other types as well without leaving any characters (such as `{}`) behind.  

# **Don't forget to replace `******` with actual hexadecimal numbers, for example `FFAA00`**:  
This color code has 256 red, 170 green and 0 blue. It is equal to the legacy color `6` (gold/orange).  

You can use a tool like [this one](https://htmlcolorcodes.com/) to easily find suitable colors. 

## Invalid code handling
In case you accidentally use invalid hex color code, the plugin will simply ignore it and keep it in raw format.

## Compatibility with <1.16
Since <1.16 clients do not understand these color codes, something else must be displayed for those clients. The plugin will find the closest legacy color to the desired RGB combination using a 3D distance check and will use that color instead.  

## Disabling support  
If for any reason you don't want the plugin to support RGB (such as when having another plugin translate them in pipeline), you can disable RGB support by adding [`rgb-support: false`](https://github.com/NEZNAMY/TAB/wiki/config.yml#rgb-support) line into your [config.yml](https://github.com/NEZNAMY/TAB/wiki/config.yml)