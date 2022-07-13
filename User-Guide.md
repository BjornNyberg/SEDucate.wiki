# Background

The aim of this user guide is to give an overview of the tools available in SEDucate to create tailored sedimentary log exercises. This assumes that you have a basic understanding of GIS concepts and the QGIS interface. If you would like a quick overview of QGIS I highly recommend this youtube video available [here](https://www.youtube.com/watch?v=NHolzMgaqwE&t).

The workflow for creating tailored sedimentary log exercises is simple requiring 1. loading a sedimentary environments map, 2. creating the sedimentary logs and 3. creating paleogeographic maps for the students to interpret. The following sections provide a guide to achieving those steps.

## Load Example

In the first step we will load an example that has mapped the extent of depositional environments using the '2. Load Example'. We will use an example of the lower Brahmaputra in Bangladesh showing a distribution of channel belts and floodplain environments. Use the following options :

1. Load Example
2. Choose an example...[optional] -> example_1.tif
3. Load Google Satellite Basemap -> checked

Make sure to check the Load Google Satellite Basemap to show the background satellite imagery within the map view! 

![Media1](https://user-images.githubusercontent.com/37108459/178699539-4410f4b2-9d08-484f-a2a6-4100db8ff23f.gif)

To view the legend of the different colors use the following steps:

1. Right click the 'example' layer in the Layers panel.
2. Click properties
3. Click Symbology

![Media3](https://user-images.githubusercontent.com/37108459/178699415-2c04842e-24fa-4fc3-a41f-2bc5726e013d.gif)

## Create Sedimentary Logs

The second step involves creating sedimentary logs based on depositional environments loaded in step 1. Apply the following parameters:

1. Sedimentary environments map -> example [EPSG:4325]
2. Number of random sedimentary logs -> 10
3. Output Image Folder -> Working directory 

_Note that if the 'Output Image Folder' or the 'Sedimentary Logs' field are left blank temporary files are created. These temporary files will be **deleted** after QGIS is closed._

![Media2](https://user-images.githubusercontent.com/37108459/178697805-b89d3bd0-c0fb-45b4-a39e-2d97716cd96e.gif)

Each sedimentary log is individually saved in the user specified 'Output Image Folder' as jpg files. For ease of use, the sedimentary logs are also combined into 5 sedimentary log sections starting with the naming logs_x_x.jpg. 

<img src="https://github.com/BjornNyberg/SEDucate/blob/main/Images/logs_example.jpg" width="2500" height="400">



## Create Print Layout

The aim of this third and last step is to create a template 

