Code segments to explore:

Implementing software FSK modem to iNav
https://github.com/AeroQuad/AeroQuad/blob/master/Libraries/AQ_SoftModem/AQ_SoftModem.h

Serial port reading
-read in LTM telemetry data from FSK modem etc.

Process LTM data
-extract relevant variables from LTM data

Tracker
-use extracted to determine tracker variables

Ground OSD
-Explore generation of ground generated OSD - look at ShikraOSD code which receives LTM data and generates OSD.

Formation OSD
-Explore reading several (up to 4?) LTM inputs, extracting data, generate formation OSD information for each pilot



![](http://i63.tinypic.com/10nvreb.png)

![](http://i65.tinypic.com/260batt.jpg)