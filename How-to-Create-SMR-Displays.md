## Software Required
- [Google Earth Pro](https://www.google.com/earth/)
- KMZ to SCT converter - I suggest the use of http://fsmine.dhis.org/euroscope/design/
- A good text editor - I suggest the use of [Notepad++](https://notepad-plus-plus.org/) or similar

## Drawing The Layout
You draw the various areas of the airport using Google Earth's polygon tool as shown below
![Google Earth Polygon Tool](https://i.gyazo.com/716676eeb7e5c8798a575bd7bcb5678e.jpg)
Holding Points reside in the [GEO] section of the Sector File and should be drawn using the path tool in Google Earth.

The drawings on Google Earth should include the following
- Aprons/Taxiways
- Grass Areas
- Buildings
- Disused Areas (as applicable)
- Holding Points

## Using Image Overlays
Sometimes, the aerial image provided by Google isn't up to date, and won't reflect the current layout of the airfield. For these situations, you can use the image overlay tool in Google Earth.

The image below shows a new, amended parking chart, overlayed on Glasgow. Take a screenshot of a chart, save it to your PC, then overlay onto the Google Earth image - you will have to do some adjusting to get it to fit nicely! Use the surrounding taxiways/buildings to align the chart to the aerial image.

Cul de-sac N has been extended to include stand 37, we can use the outlines provided on the chart to draw the apron region in this section, rather than the aerial image. 

![Glasgow Image Overlay](https://i.gyazo.com/7497d518f9584b90dafbe4013e69ec3f.jpg)

## Converting KMZ to SCT
Once all areas have been completely drawn in Google Earth, they should be placed in a folder and packaged as one KMZ file.
The file can then be parsed by a converter to convert to the SCT format.
The output of the converter should then be checked, comments added and ordered according to the draw order, explained below.

## Understanding EuroScope Draw Order
EuroScope reads the data from the sector file sequentially and as such, will draw regions on top of one another. It is important to plan the order in which regions are drawn, to not only ensure that the data is displayed correctly, but if done well can reduce the amount of data, reducing associated loading time. The GIF below shows the layers being added to the Glasgow SMR, one on top of another to highlight the EuroScope draw logic:

![](https://media.giphy.com/media/3oEhmCmotaH9QoqJuo/giphy.gif)

The order for this particular SMR is:-
1. Apron/Taxiway
1. Runway
1. Disused Areas
1. Grass Areas
1. Buildings

Therefore the first section in the [REGIONS] data will be the aprons, the last will be the buildings.

## Regions Data
The data for this should be placed in \Airports\[ICAO]\SMR\Regions.txt

The compiler will call for this data in the [REGIONS] Section

This data should be in the format of single coordinates. i.e. EuroScope will attempt to join any gaps, such that it will create a polygon.

The regions should begin with a commented line, describing the object, area or feature.

This should be followed by "REGIONNAME [Airport]" It is important to name all the region objects for a single SMR display the same so that it will display one option for the whole of an airfield.

The first line of coordinates should be prefixed by the colour definition e.g. "terminal"

An example of one region object is shown below.
```
;Gama_Hangars
REGIONNAME Glasgow 
terminal  N055.52.18.009 W004.25.30.965
N055.52.17.533 W004.25.28.636
N055.52.20.992 W004.25.26.411
N055.52.21.486 W004.25.28.800
```

## GEO Data
The data for this should be placed in \Airports\{ICAO}\SMR\GEO.txt

The compiler will call for this data in the [GEO] Section

This will generally only include lines for holding points.

This data should be in the format of point to point (sets of) coordinates. i.e. EuroScope will draw a line from the first point, to the point on the same line

The coordinates should be followed by a colour definition e.g."smrYellow" and a comment to identify what the line shows.

```EGPF Glasgow                  S999.00.00.000 E999.00.00.000 S999.00.00.000 E999.00.00.000
;Holding points
N055.52.42.599 W004.25.07.090 N055.52.42.631 W004.25.06.005 smrYellow ;A1
N055.52.39.081 W004.25.09.844 N055.52.38.628 W004.25.09.177 smrYellow ;A2
N055.52.16.535 W004.25.40.292 N055.52.16.304 W004.25.39.186 smrYellow ;A3
N055.52.36.299 W004.25.19.012 N055.52.36.625 W004.25.17.074 smrYellow ;B1
```

## Labels
The data for this should be placed in \Airports\{ICAO}\SMR\Labels.txt

The compiler will call for this data in the [LABELS] Section

The data should be either taken from the associated textual data (e.g for stand positions) or can be created using the .sline command in EuroScope to provide an uncluttered display (e.g. for Holding Point  labels).

The text you wish to display should be at the start of the line with quote marks ("") surrounding it, followed by the coordinates, followed by a colour defintion such as "standHold"
``` ;Holding Points
"A1" N054.39.47.986 W006.11.50.773 standHold
"A2" N054.39.48.474 W006.11.57.580 standHold
"A3" N054.39.41.214 W006.12.25.046 standHold
"B" N054.39.32.855 W006.12.51.062 standHold
```

## Help
Help is provided on the [VATSIM UK Community Forums](https://community.vatsim.uk/forum/193-uk-sector-file-controller-pack/), so if you have any questions put a topic up and someone will help! Or, use the #ops_uk_sectorfile channel in Slack.