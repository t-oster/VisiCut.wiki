## Profiles
**Cut**: Cutting trough the materials.  
**Mark**: Leaving markings on materials.   
**Engrave**: Take a bitmap and "dither" it to black or white pixels (using different algorithms with different results: [Dithering algorithms](http://de.wikipedia.org/w/index.php?title=Datei:Dithering_algorithms.png&filetimestamp=20060805115053))  
Then make a raster job where every black pixel is "laser-on" and every white pixel is "laser-off"  
**Engrave 3d**: Take a bitmap and convert it to GREYSCALE. Make a raster-job where every pixel is black=laser 100%, white laser=0% and all in between linearly interpolated.  
The LAOS firmware does not support engrave 3d by default (yet), there is only some old code, converting the raster to a vector job. I do not know if it works properly, because this mode is rarely used. The Epilog cutters however fully support engrave3d.

## Lasersettings  
**Power**: Which percentage of max power should be used.   
**Speed**: Which percentage of max speed should be used.   
**Focus**  
**Frequency**  
**Ventilation**: Whether the Lasercutter should ventilate.   
**Purge**  