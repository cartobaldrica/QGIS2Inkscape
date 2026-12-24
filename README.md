# QGIS2Inkscape
An Inkscape extension for formatting SVG exports from QGIS. Typically, SVG exports are filled with empty layers and ungrouped styles. This extension is designed to improve ease of use for QGIS to Inkscape workflows.

This extension contains source code from the ["Remove Empty Groups"](https://inkscape.org/~MarioVoigt/%E2%98%85remove-empty-groups) extension and the ["Deep Ungroup"](https://github.com/rebatov/deep-ungroup-inkscape?tab=MIT-1-ov-file) extension.

### Why QGIS + Inkscape?

For a fully free and open-source (FOSS) cartographic workflow! Unburden yourself from proprietary headaches—no more always-online desktop applications, expensive subscriptions, high compute requirements, or pesky proprietary formats (i.e. .AIX, yuck!). No more untimely crashes (just kidding! but at least you'll be crashing for free). Neither QGIS or Inkscape are perfect, but combined they enable the creation of professional quality cartography. 

* Want to learn QGIS? Check out the official [training manual](https://docs.qgis.org/3.44/en/docs/training_manual/index.html). Learning QGIS from scratch? Check out the [Gentle Introduction to QGIS](https://docs.qgis.org/3.44/en/docs/gentle_gis_introduction/index.html).
* Want to learn Inkscape? Check out the [official tutorials](https://inkscape.org/learn/tutorials/). There are also plenty of great how-to resources on YouTube. I hope to, at some point, produce a video walkthrough covering some basic cartographic practices in Inkscape.

### Why SVG?

Scalable Vector Graphics (SVG) is an open-source vector-graphics format developed by the World Wide Web Consortium (W3C). SVGs can be embedded natively into websites, or exported from Inkscape as images. Most importantly, since SVG is open-source, it can be used across vector-graphics editing software. While SVG is the native format for Inkscape, if you needed to (and I mean _really_ needed to) make further edits using Illustrator or Affinity Designer, you could!

### QGIS2Inkscape Features
When you run the extension on an SVG layout from QGIS, it will do the following:

__Delete__ empty layers

![Empty Layers](./img/empty_layers.jpg)

__Group__ features within a layer based on similar styles. The name of each resulting group will be the style unique to that group.

![Groups](./img/groups.jpg)

__Rename__ label layers in the layers panel with their text content.

![Text](./img/text.jpg)

### Installing

1. Download the [QGIS2Inkscape](QGIS2Inkscape.zip) library ZIP file, and unzip the QGIS2Inkscape folder.
2. Open Inkscape.
3. Determine where extension files are stored.
    - (Mac) Inkscape > Settings > System > User extensions. Open that folder.
    - (Windows/Linux) Edit > Preferences > System > User extensions. Open that folder.
4. Copy the QGIS2Inkscape folder into the extensions folder.
5. Restart Inkscape.
6. The QGIS2Inkscape extension can now be found in Extensions > QGIS2Inkscape. YOU'RE READY!

### How to Use
1. Create a map in QGIS! 
2. Create a layout using your QGIS map.
3. Once your layout has been created, select "Export Map as SVG"
4. In the "SVG Export Options" window, select the following settings. 
    - Export map layers as SVG groups
    - Always export as vectors
    - Simplify geometries to reduce output file size
    - Always Export Text as Text Objects
![Export Options](./img/export_options.jpg)
5. Open the resulting SVG in Inkscape.
6. Select and run the QGIS2Inkscape extension!
7. You're good to go! If you run into any errors, please create a "new issue" here on Github.

### Inkscape Cartography Tips
(This is a living list that I will continue updating)

__Labeling along paths__
<br>
You can place a label along a path by selecting both the text object (the label) and the path, then selecting _Text > Put on Path_. Unlike Illustrator, when you place a label along a path in Inkscape, both the text object and the path are stored as separate objects. While this can be annoying, I find clean layer organization can make things easier. I typically do one of two things:
1. Group each text object and its accompanying path.
2. Group all text objects together, and all paths together. 

More information about Put on Path can be found in the official [Inkscape documentation](https://inkscape-manuals.readthedocs.io/en/latest/putting-text-on-path.html).

### FAQ
__I have a raster layer, will that cause any problems?__
Nope! A raster image will export without issue.

__Does this plugin work for SVGs exported from ArcGIS Pro?__
Not currently, though this might be a feature added in the future. 

__Where can I put my QGIS2Inkscape feature ideas?__
Create a "new issue" on Github! I'll get to it (eventually). If it's out of scope, I'll try to recommend alternatives.

__Can Inkscape Export in CYMK for print?__
Yes! Sort of. Inkscape's native format is SVG, which is designed for digital viewing. SVGs will therefore always be in RGB. However, you can set a CYMK color profile for your document in Inkscape. To do so, go to File > Document Properties > Color, and under selected color profiles, add "Generic CYMK". From there, you will need to export your document as a PDF so the CMYK color profile is embedded. Make sure you're editing colors using CYMK values, or some of colors may be out of gamut!

<br>

***

### License

Copyright (C) 2026 CartoBaldrica

This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 2 of the License, or any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.
