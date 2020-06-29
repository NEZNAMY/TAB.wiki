# Content
* [Introduction](#introduction)
* [Usage](#usage)
* [Invalid code handling](#invalid-code-handling)
* [Compatibility with old clients](#compatibility-with-old-clients)

## Introduction
As of 1.16 mojang introduced RGB color support. This allows us to use 256^3 different colors instead of the original 16 ones.  
  
## Usage
As of 2.8.1 TAB only supports `#RRGGBB` as RGB color code prefix.  Since 2.8.2, `&#RRGGBB` and `{#RRGGBB}` will be added in case you need it because you're using a placeholder which several plugins use, but they accept different format.  
For example `#FFAA00`:  
This color code has 256 red, 170 green and 0 blue. It is equal to the legacy color `6` (gold/orange).
You can use a tool like [this one](https://htmlcolorcodes.com/) to find the hex color code that you want. 

## Invalid code handling
In case you accidentally use invalid hex color code, the plugin will simply ignore it and keep it in raw format.

## Compatibility with <1.16
Since <1.16 clients do not understand these color codes, something else must be displayed for those clients. The plugin will find the closest legacy color to the desired RGB combination using a 3D distance check and will use that color instead.  

**Note:** This is a client version check, not server version. This means <1.16 clients on 1.16 server will see old colors and 1.16 clients on <1.16 server **SHOULD** see RGB. **However, as of ViaVersion 3.0.1 they intentionally block RGB on <1.16 servers.**  