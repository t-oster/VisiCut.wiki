This page lists lasercutters and other devices supported by VisiCut (via LibLaserCut), along with example settings. Feel free to extend this page.

# Well-Tested
The following machines work fine in daily use by a FabLab/Makerspace/Hackerspace. Example settings are available in VisiCut by choosing `Options -> Settings -> Download Recommended Settings ...` and then selecting the lab.
* _Manufacturer and Model (Connection type): Example Lab Country, City: Name_
* Epilog Helix (Ethernet, not USB): TODO
* Epilog Mini (Ethernet, not USB): TODO
* Epilog Zing 16 = Zing 4030 (Ethernet, not USB): Germany, Nuremberg: Fab Lab Region Nürnberg, e.V.
* Epilog Zing 24 = Zing 6030 (Ethernet, not USB): Germany, Erlangen: FAU FabLab
* [LAOS board](www.laoslaser.org): TODO
* [Smoothieware](www.smoothieware.org) SmoothieBoard (Ethernet): TODO
* K40 (USB): TODO
* LTT iLaser 4000 (Ethernet via print server): Germany, Erlangen, FAU FabLab
* LaserGRBL, FluidNC or similar G-Code based (USB/Serial): TODO
* RUIDA-based (RDWorks), like Bodor BCL 1309-XM, Thunderlaser Nova35: Germany, Nuremberg: Fab Lab Region Nürnberg, e.V.


# Experimental or Untested
* HPGL-based plotters: "GoldCutHPGL" driver
* Roland iModela CNC mill
* K3/K5/K6
* Lasersaur
* LTT iLaser 3000 / ILS / VLS: should work with the iLaser 4000 driver
* See the [complete list of drivers in LibLaserCut](https://github.com/t-oster/LibLaserCut/tree/master/src/main/java/de/thomas_oster/liblasercut/drivers).

If you have one of these machines, can confirm that everything works fine, and [can provide example settings](https://github.com/t-oster/VisiCut/wiki/How-to-add-default-settings-for-your-lab), feel free to move it to the "well-tested" category. If you find that something does not work, please [report the issue](https://github.com/t-oster/VisiCut/issues) instead of listing it here in the Wiki.

# Unsupported
The following lasercutters do not work with the current version, but you may develop your own driver (or pay a developer to do it).
* Epilog Fusion: Basic support will only require few modifications. Supporting smooth vector curves will be somewhat more complicated. For details, see: https://github.com/t-oster/VisiCut/issues/433