First, you should set up your environment like described in https://github.com/t-oster/VisiCut/wiki/Development:-Getting-started

Then you should read the example driver code in order to understand what steps are needed:

https://github.com/t-oster/LibLaserCut/blob/develop/src/com/t_oster/liblasercut/drivers/SampleDriver.java

The general steps to write your own driver are:
- Find out the Connection type of your Lasercutter (Serial,USB,Ethernet). Ethernet es the easiest to implement and to sniff (for protocol identification)
- Identify the protocol your Lasercutter uses. You can try to use serial/parallel or ethernet sniffing tools, look at the software that comes with your cutter or ask the vendor of your device. Common protocols are G-Code and PCL
- Use a LibLasercut driver which is nearest to your device as Base. You can look at the source of the drivers here https://github.com/t-oster/LibLaserCut/tree/develop/src/com/t_oster/liblasercut/drivers
- Develop your driver and submit a pull request to get it into VisiCut https://github.com/t-oster/VisiCut/wiki/submit-a-fix-or-feature.