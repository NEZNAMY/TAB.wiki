# Content
* [Introduction](#introduction)
* [Usage](#usage)
  * [Magic codes](#magic-codes)
* [Invalid code handling](#invalid-code-handling)
* [Compatibility with <1.16](#compatibility-with-116)
  * [Manually defining legacy color](#manually-defining-legacy-color)
* [Disabling support](#disabling-support)

# Introduction
As of 1.16 mojang introduced RGB color support. This allows us to use 256^3 different colors instead of the original 16 ones. This is not supported on <1.16 in any way.  
  
# Usage
Supported RGB formats:  
`#RRGGBB`  
`&#RRGGBB`  
`{#RRGGBB}`  
`#<RRGGBB>`  
`&x&R&R&G&G&B&B`  

Gradients:  
`<#RRGGBB>Text</#RRGGBB>`  
`{#RRGGBB>}Text{#RRGGBB<}`  
`<$#RRGGBB>Text<$#RRGGBB>`  

TAB uses the first by default, but is able to accept the other types as well without leaving any characters (such as `{}`) behind.  

**Don't forget to replace `RRGGBB` with actual hexadecimal numbers, for example `FFAA00`** (yes, some people straight up copy "RRGGBB" and ask why is it not working):  
This color code has 256 red, 170 green and 0 blue. It is equal to the legacy color `6` (gold/orange).  

You can use a tool like [this one](https://htmlcolorcodes.com/) to easily find suitable colors.  

## Magic codes
Just like with legacy colors, use color first, then magic codes (in any order). For example with **bold**: `#00FFFF&lText`.  

For gradients, put the magic codes at the beginning of text. For example `<#00FF00>&lBold gradient text</#FF00FF>`.  

# Invalid code handling
In case you accidentally use invalid hex color code, the plugin will simply ignore it and keep it in raw format.

# Compatibility with <1.16
Since <1.16 clients do not understand these color codes, something else must be displayed instead. The plugin will find the closest legacy color to the desired RGB combination and will use that color instead.  

## Manually defining legacy color
If you want to specify a legacy color to use instead of plugin finding the closest one, you can define it by adding `|L` after RGB code, where `L` is a legacy color to use (0-9 a-f).  
Usage for classic codes:  
`#RRGGBB|L`  
`&#RRGGBB|L`  
`{#RRGGBB|L}`  
`#<RRGGBB|L>`  
`&x&R&R&G&G&B&B|L`  

For gradients, defining color will result in the whole text having the same color instead of each character converting to closest colors, resulting in color groups. To define it, put `|L` after the begin color of gradient.  
Usage:  
`<#RRGGBB|L>Text</#RRGGBB>`  
`{#RRGGBB|L>}Text{#RRGGBB<}`  
`<$#RRGGBB|L>Text<$#RRGGBB>`  

# Disabling support  
If for any reason you don't want the plugin to support RGB (such as when having another plugin translate them in pipeline), you can disable RGB support by adding [`rgb-support: false`](https://github.com/NEZNAMY/TAB/wiki/config.yml#rgb-support) line into your [config.yml](https://github.com/NEZNAMY/TAB/wiki/config.yml).  
**Warning: Option to disable support will be removed in the future. If you need it, please contact me to discuss this and possible solutions.**