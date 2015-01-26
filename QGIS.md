## Install QGIS

Follow the discriptions on the [Download QGIS page](https://www.qgis.org/en/site/forusers/download.html). For Mac OS X, you need to download:
* GDAL Complete 1.11 framework package or later
* Matplotlib Python module
* QGIS 2.6.1 or later

## Georeference Historic Berlin Maps

When importing historic maps as raster maps (images), you have to assign coordinates to the map to place the map at the correct location in a process called georeferencing.

* Make sure you have the Georeferencer GDAL plugin installed. If not, go to **Plugins > Manage and Install Plugins...**, then search for **Georeferencer GDAL** and install the plugin.
* Open the Plugin **Raster > Georeferencer > Georeferencer...**
* Download the map you want to georeference, for example by clicking on the download link for [Berlin 1690](http://fbinter.stadt-berlin.de/fb/berlin/service.jsp?id=a_berlin1690@senstadt&type=FEED) (image is provided in TIF format)
* Open the downloaded image in the Georeferencer plugin with **File > Open raster**
* In the dialog that will open, you have to select the coordinate system of the map (CRS). For the Berlin 1690 map, this information is given on the download page of the map (DHDN / Soldner Berlin, EPSG:3068).
* Next, you'll have to assign coordinates to points on the map so that QGIS knows where the map is located. The more precise you work here, the better the results will be. For the Berlin 1690 map, two reference points are enough because the map was created to match the Soldner Berlin coordinate system perfectly.
  * Reference points for the Berlin 1690 map are again given on the download page (bottom left: 23100/19600, top right: 26300/22600). This coordinates are in the coordinates system of the map (Soldner Berlin). 
  * Zoom in to the left corner of the map, select the **Edit > Add point** tool and click the corner of the map image. Enter 23100 for X / East and 19600 for Y / North in the **Enter map coordinates** dialog.
  * Do the same for the top right corner.
* Open the **Settings > Transform settings** dialog to change the output configuration. For the Berlin 1690 map, you want to minimize distortion and modification because the map is already in a the right output format.
  * **Transform typ**: Linear
  * **Output raster**: a file name of your chosing
  * **Resampling method**: Lanczos
  * **Target SRS**: Soldner Berlin/EPSG:3068
  * **Load in QGIS when done**: enable to automatically create a layer after georeferencing 
* Click **File > Start georeferencing**

Georeferencing will take a while. Afterwards, you'll have a new layer with the georeferenced raster map. (If not, add layer manually with **Layer > Add Layer > Add Raster Layer...**.)

To check that the map was georeferenced correctly, you can use a base map from a known good source such as Google or Open Street Map. Unfortunately, the [Open Layers plugin](https://plugins.qgis.org/plugins/openlayers_plugin/) was broken at the time of writing this article. Instead, follow [this advice](http://gis.stackexchange.com/questions/127175/open-layer-plugin-in-qgis-2-6-1-crashes-and-errors-with-zoom/127519#127519) and add [this Google Maps XML file](http://www.gdal.org/frmt_wms_googlemaps_tms.xml) as raster layer with **Layer > Add Layer > Add Raster layer**.

## Vectorize Map Information

When vectorizing information, please make sure to use maps where we have usage rights as a reference (and not other maps such as Google's) to avoid copyright issues.