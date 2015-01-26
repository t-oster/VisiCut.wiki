This manual needs work, please contribute if you can. 

## Mapping
### By property
### custom 

## Laserprofiles
**Cut**: Cutting through the materials.  
**Mark**: Leaving markings on materials by cutting with less power or more speed.   
**Engrave**: Take a bitmap and "dither" it to black or white pixels (using different algorithms with different results: [Dithering algorithms](http://de.wikipedia.org/w/index.php?title=Datei:Dithering_algorithms.png&filetimestamp=20060805115053))  
Then make a raster job where every black pixel is "laser-on" and every white pixel is "laser-off"  
Resolution: Resolution of conversion. Lower resolution makes bigger pixels and less vertical lines. Less vertical lines means you might see the actual lines and you cut less deep. See following image, top gradient was 500dpi, bottom 200dpi. 
![Effect of resolutions](http://www.fablabamersfoort.nl/downloads/visicut-resolutions.jpg)
Using resolution of 100dpi, 200 dpi and 300 dpi (Floyd-Steinberg dithering lagorithm):
![Effect of resolutions](http://www.fablabamersfoort.nl/downloads/visicut-resolutions2.jpg)
**Engrave 3d**: Take a bitmap and convert it to GREYSCALE. Make a raster-job where every pixel is black=laser 100%, white laser=0% and all in between linearly interpolated.  
The LAOS firmware does not support engrave 3d by default (yet), there is only some old code, converting the raster to a vector job it also doesn't overshoot, making it cut deeper at the edges. I do not know if it works properly, because this mode is rarely used. The Epilog cutters however fully support engrave3d.
## Lasersettings  
You can adjust the settings of every laserprofile. Below are the properties. You can add multiple treatments to one profile.   
**Power**: Which percentage of max power should be used.   
**Speed**: Which percentage of max speed should be used.   
**Focus**: Focus of the laserbeam. Focus is counted from the top of the material, highter numbers mean greater distance between focus lens and object. Focus -1 means that the focus is inside the material, 1mm below the surface. 
**Frequency**  
**Ventilation**: Whether the Lasercutter should ventilate.   
**Purge**  

## Positioning, resizing and rotating

## Using IP camera

## Importing and exporting settings

## Using material presets

To use a material preset just click on the button right to the textfield which says "Material". Now you only need to choose the material you want to cut in the menu which pops up.

## Inkscape and Illustrator extensions
In order to setup visicut on Win 8.1 (64bit) :
After starting Visicut, invoking "Extras/Inkscape Erweiterung installieren" I had to manually modify the line 
     VISICUTBIN=r"visicut"
to
     VISICUTBIN=r"[Path_to_visicut]\Visicut.exe"
or else the automatic start of Visicut would not work.

For some reason the script doesn't do the ".exe" extension. The 'r' in front prevents python from thinking the "\" is a special character - learned that after some googling - no pyhton expert.

The error message I got before began with "Error: Can't find VisiCut at " and contained weird characters instead of the backslash.



## Laserscript
See: https://github.com/t-oster/VisiCut/wiki/LaserScript

## Filetypes
Visicut supports the following filetypes: svg, dxf, eps, ls (laserscript), ...

## Lasercutter properties
**Additional space per Raster line**: How much the laserhead overshoots the drawing so it can accelerate and deaccelerate. This makes sure the laser doesn't engrave deeper towards the edges because of speed differences. 
**Debug output file**: If you fill in a filename here VisiCut will create a text file with the code that's send to the lasercutter. This file is placed next to the Visicut.jar file. In the case of OS X you'll find in by right clicking on the application and selecting _Show Package contents_. Then you'l find it in _Contents/Resources/Java_.