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
- Disused Areas (ass applicable)
- Holding Points

## Understanding EuroScope Draw Order
EuroScope reads the data from the sector file sequentially and as such, will draw regions on top of one another. It is important to plan the order in which regions are drawn, to not only ensure that the data is displayed correctly, but if done well can reduce the amount of data, reducing associated loading time. The GIF below shows the layers being added to the Glasgow SMR, one on top of another to highlight the EuroScope draw logic
<div style="width:100%;height:0;padding-bottom:57%;position:relative;"><iframe src="https://giphy.com/embed/3oEhmCmotaH9QoqJuo" width="100%" height="100%" style="position:absolute" frameBorder="0" class="giphy-embed" allowFullScreen></iframe></div><p><a href="https://giphy.com/gifs/3oEhmCmotaH9QoqJuo">via GIPHY</a></p>

The order for this particular SMR is:-
1. Apron/Taxiway
1. Runway
1. Disused Areas
1. Grass Areas
1. Buildings

