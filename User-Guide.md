# Background

The aim of this user guide is to give an overview of the tools available in SEDucate to create tailored sedimentary log exercises. This assumes that you have a basic understanding of GIS concepts and the QGIS interface. If you would like a quick overview of QGIS I highly recommend this youtube video available [here](https://www.youtube.com/watch?v=NHolzMgaqwE&t).

The workflow for creating tailored sedimentary log exercises is simple requiring 1. loading a sedimentary environments map, 2. creating the sedimentary logs and 3. creating paleogeographic maps for the students to interpret. The following sections provide a guide to achieving those steps.

# Getting Started...

## Step 1 - Load Example

In the first step we will load an example that has mapped the extent of depositional environments using the '2. Load Example'. We will use an example of the lower Brahmaputra in Bangladesh showing a distribution of channel belts and floodplain environments. Use the following options :

1. Click '2. Load Example' tool
2. Choose an example...[optional] -> example_1.tif
3. Load Google Satellite Basemap -> checked

Make sure to check the Load Google Satellite Basemap to show the background satellite imagery within the map view! 

![Media1](https://user-images.githubusercontent.com/37108459/178699539-4410f4b2-9d08-484f-a2a6-4100db8ff23f.gif)

To view the legend of the different colors use the following steps:

1. Right click the 'example' layer in the Layers panel.
2. Click properties
3. Click Symbology

![Media3](https://user-images.githubusercontent.com/37108459/178699415-2c04842e-24fa-4fc3-a41f-2bc5726e013d.gif)

## Step 2 - Create Sedimentary Logs

The second step involves creating sedimentary logs based on depositional environments loaded in step 1. Apply the following parameters:

1. Click '3. Create Sedimentary Logs' tool
2. Sedimentary environments map -> example [EPSG:4325]
3. Number of random sedimentary logs -> 10
4. Output Image Folder -> Working directory 

_Note that if the 'Output Image Folder' or the 'Sedimentary Logs' field are left blank temporary files are created. These temporary files will be **deleted** after QGIS is closed._

![Media2](https://user-images.githubusercontent.com/37108459/178697805-b89d3bd0-c0fb-45b4-a39e-2d97716cd96e.gif)

![Media4](https://user-images.githubusercontent.com/37108459/178705889-f24bd596-706d-4b26-8696-5098df1fbfbd.gif)


Each sedimentary log is individually saved in the user specified 'Output Image Folder' as jpg files. For ease of use, the sedimentary logs are also combined into 5 sedimentary log sections starting with the naming logs_x_x.jpg. 

<img src="https://github.com/BjornNyberg/SEDucate/blob/main/Images/logs_example.jpg" width="2500" height="400">

## Step 3 - Create Print Layout

The aim of the third and last step is to create a map of the sedimentary log locations for the students to interpret. This is achieved by the '4. Print Layout Template' script using the following steps:

1. Click '4. Print Layout Template' tool
2. Left click the '..' symbol for the Extent field.
3. Choose the 'Draw on Canvas' option from the dropdown menu.
4. Left click on the map, hold and drag the cursor to include the entire mapped region.

      _Note - It is recommended to select a region that is slightly larger than the sedimentary environments map._

![Media5 (1)](https://user-images.githubusercontent.com/37108459/178706384-5c1446ce-748c-4787-a750-c97d9a3fc87a.gif)

To use the new print layout use the following steps:

1. Click 'Project' -> 'Layouts' -> EXA_123
2. In the new window select 'Layout' -> 'Export as Image...' 
3. Select a filename, filetype and click save.

This will save a new image containing the contents of the current map view. For a student excerice it may be helpful to create two maps that include 1) the original satellite imagery and sedimentary log locations as an answer sheet and 2) a blank canvas with only the sedimentary log locations for the students to initally interpret based on the sedimentary logs in step 2 (see videos and image below).  

![Media6](https://user-images.githubusercontent.com/37108459/178707039-56bd2d7a-5702-4891-b166-9cfbdfe70ab2.gif)

![Media6 (1)](https://user-images.githubusercontent.com/37108459/178708982-21bd58f0-02b3-4fc1-b4e1-1536d30b2198.gif)

<img src="https://github.com/BjornNyberg/SEDucate/blob/main/Images/map_example.jpg" width="2000" height="400">

# Creating your own sedimentary maps
