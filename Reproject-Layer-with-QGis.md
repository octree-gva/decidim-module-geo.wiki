To upload a shapefile to Decidim Geo and ensure it is displayed correctly on the map, it is necessary to reproject the shapefile to the WGS84 format, EPSG:4326.
For this task, you can use QGIS to easily convert the shapefile.
The QGIS version used in this example is 3.22 and you can download it from the following link: [https://qgis.org/en/site/](https://qgis.org/en/site/)

Follow the steps below in QGIS to reproject the shapefile:

1. Open the file with the .shp extension.
2. In the menu, click on Vector > Data Management Tools > Reproject Layer.
3. Select "EPSG:4326 - WGS 84" in the "Target CRS" field.
4. In the "Reprojected" field, select "Save to file".
5. Give it a new name to avoid confusion.
6. Click on Run.

This process will create four files with the extensions .shp, .dbf, .prj, and .shx in the selected directory.   

https://github.com/octree-gva/decidim-module-geo/assets/8357006/f430e668-9444-4b99-a425-3d002fd70bb9

