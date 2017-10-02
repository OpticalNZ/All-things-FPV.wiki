_**Code segments to explore:**_

**1. Telemetry on aircraft**

1.1 Implementing software FSK modem to iNav: https://github.com/AeroQuad/AeroQuad/blob/master/Libraries/AQ_SoftModem/AQ_SoftModem.h
https://github.com/KipK/Ghettostation/tree/master/GhettoProxy

Could also send LTM via FrSky telemetry channel: https://www.rcgroups.com/forums/showthread.php?2964122-u360gts-360%C2%B0-antenna-tracker

**2. Telemetry on ground**

2.1 Serial port reading: Read in LTM telemetry data from FSK modem etc.

2.2 Potentially decode FSK in software using mark/space measurements from zero crossing data. Possible use of MAX9927 chip to produce robust zero crossing signal

**3.1 Tracker on ground**

3.1 Provide output for tracker/servos for antenna pan and tilt

**4. OSD on ground**

4.1 Process LTM data to extract relevant variables from LTM data

4.2 Generate Formation OSD overlay -Explore reading several (up to 4?) LTM inputs, extracting data, generate formation OSD information for each pilot

4.3 General OSD-on-ground overlay generation Ground OSD (look at ShikraOSD code which receives LTM data and generates OSD. https://github.com/ShikOfTheRa/scarab-osd/issues/219). 

Arduino-based OSD generation: https://www.rcgroups.com/forums/showthread.php?1473207-Diy-osd-%28Arduino-and-opensource%29


![](http://i63.tinypic.com/10nvreb.png)

![](http://i65.tinypic.com/260batt.jpg)