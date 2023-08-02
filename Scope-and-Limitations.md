**Note**: If you were sent here by another wiki page and aren't yet familiar with the BRRES format, don't worry too much about anything that you don't understand. Feel free to jump around here and come back later. After your first skim of this page, proceeding to [[ Installation | Installation ]] and [[ Getting Started | Getting-Started ]] is recommended.

# Introduction

<!-- <img src="https://github.com/hayden0729/berrybush/blob/main/docs/logo-blender.png"> -->

This tool aims to provide an alternate workflow for NSMBW model editing, due to a lack of stability or straightforwardness in existing tools that were never created with this game in mind (namely, BrawlBox/BrawlCrate). However, though it may sometimes function as a full-on replacement for those tools, this will not be true in all cases. Conversion between Blender models and BRRES models is not a direct process in either direction, and while BerryBush aims to be the best tool suited for this conversion for NSMBW, BrawlCrate is still very handy for examining the precise contents of BRRES files throughout the process (just as long as you don't save any changes). Using both tools to verify one another is always recommended.

That said, BerryBush is an addon for **Blender 3.3 LTS**. It's also known to work with **Blender 3.4**, though this may be less stable. The addon should theoretically be cross-platform, but it has only been tested on **Windows**. If you're able to test it on another operating system, please feel free to reach out. Support for Blender 3.5+ is planned eventually, but not any time soon.

# Current Limitations

So far, the goal has been to release this addon as soon as it's reasonably stable and practical. It's at about point, but it still needs some work, and due to the complexity of Blender & variety in potential workflows, there are guaranteed to be bugs. Fixes and optimizations are the #1 concern for now, but in the meantime, here are the main currently known limitations. If a BRRES feature isn't mentioned here, you can assume it's supported to some degree.
- Very large/complex meshes need to be manually split up in order to be exported. The exact size limit varies, but a rule to keep in mind for now is that meshes with less than 65,000 face corners should always be safe. If the limit is reached during export, there will be an error message and the export will be abandoned
- Models containing multiple bones with the same name cannot be imported, and attempting to do so results in a message reading `IndexError: tuple index out of range` (note that there are no vanilla models with this property, so this only pertains to custom models created using other tools)
- Certain material features (especially those that relate to lighting or indirect texturing) are not properly documented or reflected yet in the render engine
- Only the BRRES sub-file versions used in NSMBW are supported (11 for MDL, 3 for TEX, 3 for PLT, 5 for CHR, 4 for CLR, 4 for PAT, 5 for SRT, and 4 for VIS)
- The SCN sub-file format (used in 3 files in NSMBW's `Env` folder) and SHP sub-file format (unused in NSMBW) are unsupported, and get ignored on import (SCN support is planned, but SHP has a much lower priority)
- Fur (unused in NSMBW) is unsupported, and gets ignored on import
- Models using XSI bone conventions (unused in NSMBW) cannot be imported or exported
- Little-endian BRRES files (unused in NSMBW) cannot be imported or exported
- Bounding box information is not exported

Additionally, there are several areas that are currently lacking in optimization, but will receive improvements in the future. Here are the biggest examples:
- Mesh data is often bloated to around 2-3x the size of data in retail files
- CHR & SRT animation data is often similarly bloated, and can get significantly worse in some cases
- The importer, exporter, & render engine can all be slow at times (complex CHR animations being the #1 culprit)

The file size issues are particularly important, as they make models take up significantly more space than needed in the Wii's limited memory. Fow now, make sure to keep size in mind at all times when using BerryBush. Eventually, this won't be something to worry about quite as much.

## Exporting Complex Rigs

Due to the complexity of Blender's rigging system and the limits of the BRRES format, export of bone animations can be fundamentally lossy. More info on this topic is available [[ here | Animations#chr ]].

## Notes About Lighting

This topic is described in depth in the [[ Getting Started guide | Getting-Started#importing-lightmaps ]]. Here's a brief summary:

Lighting effects in NSMBW are primarily achieved through vertex colors and special lightmap images. These lightmap images are generated while the game is running, based on parameters defined within files in the game's `Env` folder (all part of an engine called EGG on which NSMBW is based). BerryBush is strictly a BRRES tool at the moment, so although more is planned, it currently offers no features for editing these lighting files. However, it does allow you to take advantage of the lightmaps via the same means used in vanilla models.

All that you have to do is give certain names to your models' images and NSMBW will overwrite them at runtime with the corresponding lightmaps. These names and their uses are documented in [[ an image on the Horizon wiki | https://horizon.miraheze.org/wiki/File:Lightmap_Documentation.png ]]. (The numbers before each name, as well as their extensions, can be disregarded; for instance, to use the first background lightmap, simply name your image `lm_01m`). If this seems confusing, try importing some models from the base game and checking out their setups.

Note that since the lightmaps are replaced at runtime, the lightmap images used in retail models are simply placeholders, and they generally don't look too great. Often, they wash out the colors or have wacky highlights, and one even has the letters "obj" written on it. Because these are just placeholders, you can replace them with whatever you like. If you want to replace them with actual lightmaps from the game, you can dump them using Dolphin with **Graphics > Advanced > Dump EFB Target**. This will extract (among other things) the images generated by the game (in the order from the image linked above - `lm_01` first, then `lm_02m`, then `lm_01mo`, etc.), which should help make your models look a little nicer in Blender.