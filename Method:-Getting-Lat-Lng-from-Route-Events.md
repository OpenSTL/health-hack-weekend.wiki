By request!  :)

The Trailnet ped/cycle crash data doesn't have a latitude and longitude, nor does it have a traditional address to geocode.  This is a writeup of how I converted that data to geojson w/ lat/lng - it looks more complicated than it really is, but I wanted to capture all the steps.  

This process is imperfect because it was only able to handle crashes that had a TRAVELWAY_ID and Log to compare with Missouri routes from MSDIS. There are other points that still have to be geocoded to the intersection of ON_LOCATION_STREET and AT_LOCATION_STREET.  To handle those, the street fields may have to be cleaned (get rid of CST and other "junk" in the fields???) and then a geocoding reference layer will likely need to be built. 

### General Info

MODOT uses linear referencing to reference specific data or events (crashes, pavement type, speed limit, signage, etc.) to locations along a route/road.  Crashes are represented as points somewhere along a route at a single measure (such as a log mile).  This is actually better than saying “it is at the intersection” – because what you really have is the “precise” location along the street where the accident occurred.
 
So to look at where crashes are, you need two things, a route layer (roads) and a table with events (crashes).

### Step 1

Download the most recent Missouri route data from here: [www.msdis.missouri.edu/data/datalist.html#transnet](www.msdis.missouri.edu/data/datalist.html#transnet)

### Step 2

Load route data and crash .csv data into GIS software (for this particular task, I used ESRI ArcMap...I imagine QGIS, which is free/open source, has a way to handle this task as well, but I was familiar with the ArcMap approach).

I found a plugin for QGIS that should be able to handle linear referencing/route events if someone wants to play with it: [https://plugins.qgis.org/plugins/lrs/](https://plugins.qgis.org/plugins/lrs/)

### Step 3

If using ArcMap, open ArcToolbox --> Linear Referencing --> Make Route Event Layer

The Route Identifier Field for the route features/roads is TRAVELWAY_ID, the Route Identifier Field for the ped/cycle crashes is TRAVELWAY_ID, and the Measure Field is Log.

More information on using ArcMap to create Route Events is here: [http://help.arcgis.com/en/arcgisdesktop/10.0/help/index.html#/Make_Route_Event_Layer/003m00000008000000/](http://help.arcgis.com/en/arcgisdesktop/10.0/help/index.html#/Make_Route_Event_Layer/003m00000008000000/)

You'll end up with an events layer that can be saved as a shapefile or other ArcMap format.

### Step 4

At this point I switched back to QGIS.

If you do use ArcMap, it will create "multipoints" which aren't going to convert well to geojson.  I opened the resulting multipoints in QGIS, and used Vector --> Geometry Tools --> Single Part to Multiparts to turn those points into regular points.

### Step 5

QGIS allows easy conversion to geojson (just save as) and that's that!



 