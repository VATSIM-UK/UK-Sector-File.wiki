**UPDATE** - Coordinate converter link added below

---
### Coordinates

Coordinates are used to pinpoint the exact location of an object / place / landmark on the earth's surface. For this, we use two bits of information. These are the object's _longitude_ and _latitude_. Both longitude and latitude are measures in degrees. Every 1 degree can be split up into 60 minutes and each minute split up into 60 seconds (60ths) or decimals (100ths). A publication listing latitude and longitude should somewhere state which unit is being used.

* Longitude is the objects position either **EAST** or **WEST** of the Prime Meridian. Unfortunately there is no arbitrary physical reference from which to measure longitude, so one had to be invented. In the last century, the line (more formally known as a _meridian_) of 0 degrees longitude was designated as passing through Greenwich in London, and to this day the 0 degrees meridian of longitude is sometimes known as the 'Greenwich' or 'Prime' meridian. Meridians of longitude extend to 180 degrees East and 180 degrees West making a total of 360 degrees around the earth. 

* Latitude is the objects position either **NORTH** or **SOUTH** of the equator, (which is a line around the earth exactly halfway between the poles). Latitude is described as 0 degrees at the equator and 90 degrees at the poles. This means that the number of degrees in a coordinate representing latitude can never go above 90. 

It should now be noted that even though latitude can only go to 90 degrees, we need to write this as a three figure number for the Sector File. Therefore, lines of latitude need to have a 0 placed before them (this doesn't change the actual value of the number as writing the number 5 would be the same as writing 05). 

Coordinates are used throughout the various sub-files used to create the Sector File. The way coordinates are written in the Sector File and how coordinates are written in the source documents (usually airport specific textual data) are slightly different. In the airport textual data (taken directly from the Gatwick publication) the coordinates for the Billingshurst VRP are written as follows: 510054N 002700W

As those coordinates stand, we cannot use them in the Sector file. In order to write this set of coordinates in a way the Sector File can use them, a few things need to be swapped around and added. As degrees are made up up degrees, minutes and seconds, the first six figure section "510054" can be split up into three parts. These are 51, 00 and 54. (This can now be written as 51.00.54). 

### [NATS to ESCO Tool](https://beta.vatsim.uk/es_tools/gps_nats_to_es.php)

This tool converts coordinates in the 'NATS' format (as in the textual data), to 'Euroscope' format, as described above.

### Manual Conversion

Below is a flow of how to change the textual data coordinates into Sector File coordinates:

* Firstly, the N at the end of 510054N needs to be brought to the front to make N510054
* We then split up the coordinates as described above. N510054 -> N51.00.54
* From what was described earlier, even the lines of latitude need to have 3 figure numbers for the degrees section. Therefore, we change N51.00.54 into N051.00.54
* The Sector File can also read numbers after the seconds or decimals. This last part also needs to be made of three figures. If nothing else is mentioned after the seconds in the source file, .000 can be added to the end. Therefore N051.00.54 can now be written as N051.00.54.000

We have now successfully taken 510054N from the source file and turned it into N051.00.54.000 which the Sector File uses. The same process is followed for the longitude. In the above example, the longitude would become W000.27.00.000

Coordinates are always written in pairs of corresponding latitude and longitude (in that order). In order to separate the two bits of information, we use a : 

If we wanted to put the latitude and longitude of Billingshurst together in a way suitable for the sector file, we would write it as follows:

N051.00.54.000:W000.27.00.000