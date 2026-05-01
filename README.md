# fl-patcher-presets

Collection of FL Studio Patcher Presets by DANX87.

# How to install
1. Download presets ![how to download](assets/how-to-download.png).
2. Move `.fst` files to the location of Patcher presets. On MacOS, the default path is `/Users/<user>/Documents/Image-Line/FL Studio/Presets/Plugin presets/Effects/Patcher`.

# Detail Preserving Clipper

![Patcher preview](assets/preview.png)

## Overview
Standard clipping removes information from the incoming signal whenever the threshold is exceeded.
The general idea of this clipper is to preserve this mid and high frequency content despite limiting the overall waveform.

This leads to the following results for a simple input signal (low sine wave + saw wave two octaves above).

Standard Clipper | Detail Preserving Clipper
--|--
![Clipper](/assets/clipper.png)| ![Detail Preserving Clipper](assets/detail-preserving-clipper.png)

## Versions

There are two versions available:
1. The regular version.
2. The `_dev` version contains extra oscilloscopes that allow to inspect intermediate signals. These can be helpful to understand the effect of all parameters on the delta signal. ![](assets/dev-version-scopes.png)

## Manual
For more details on the controls and signal flow, check out the README page embedded into the `Map` tab in Patcher.

## Testing

Tested on FL Studio v25.2.25 [build 5055] for MacOS and Patcher verison 2.7.0.5055.

## Credits
This is an adaptation of AU5's method (https://www.youtube.com/shorts/3VoCmQl3CzU) for FL Studio Patcher.

## Requirements
KHS Compactor (free, https://kilohearts.com/products/kilohearts_essentials).

No equivalent native plugin is available in FL Studio at the moment.
