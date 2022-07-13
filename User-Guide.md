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

# Create New Sedimentary Maps

If the [example](https://github.com/BjornNyberg/SEDucate/wiki/User-Guide#step-1---load-example) sedimentary maps provided in the SEDucate plugin are not suitable for a particular course curriculum, a custom map can also be created. This is achived in the following steps.

## Step 1 - Load a Basemap

The basemap is used as a reference map to digitize the sedimentary environments map used by the SEDucate plugin. The reference map may be satellite imagery, a paleogeographic map or a schematic illustration. For the purpose of this tutorial we will use the existing Google Satellite Imagery Basemap available within QGIS/SEDucate plugin. To do so, use the following steps:

1. Click on the '2. Load Example' script.
2. Check the 'Load Google Satellite Basemap' option -> Run
3. Zoom to a desired location for mapping.

![Media11](https://user-images.githubusercontent.com/37108459/178728298-72d2bb0c-1c7e-4427-a547-20e854f126df.gif)

## Step 2 - Create a new vector layer
There are several different methods to create a raster map. In this tutorial we will show how to first create a vector file and convert that to a raster map for the SEDucate plugin using standard GIS tools. This is achieved by using the following procedure:

1. Create a new layer by selecting 'Layers' -> 'Create Layer' -> 'New Shapefile Layer'
2. Select a File name
3. Select 'Polygon' for the Geometry type field.
4. Select 'OK'

![Media12](https://user-images.githubusercontent.com/37108459/178728655-01ba7164-d694-4cc1-ba38-93299f963e62.gif)

## Step 3 - Edit the new vector layer
Here we will create the different depositional environments based on the basemap. In this example we will map a simple channel belt and floodplain environment. 

_**Note** - The raster image requires the correct code corresponding to each environment for the algorithm to recognize which sedimentary log sequence to create. Current environments supported by SEDucate are listed in the Table below (to add environments see this [section](https://github.com/BjornNyberg/SEDucate/wiki/User-Guide#create-new-sedimentary-log))._ 

<img src="https://github.com/BjornNyberg/SEDucate/blob/main/Images/codes.jpg" width="800" height="350">

1. Select 'Toggle Editing' button that has the pencil symbol.

   _Note - make sure to select the new vector layer in the Layers panel to start editing the layer._

2. Select the 'Add Polygon Feature' button or Ctrl+. 
3. Draw the feature on the map view by creating a series of vertices by clicking the left button. Close the polygon by right clicking!
4. In the popup window of the Feature Attributes write the corresponding number of the environment that is mapped. In this simple case we will use code of 1 for the channel belt and a code of 2 for the floodplain. 
5. Once all the features have been added, click the 'Toggle Editing' button again and save the edits.

![Media_13](https://user-images.githubusercontent.com/37108459/178729915-ebbf6077-2cad-486c-b08c-f526e03cf753.gif)

## Step 4 - Rasterize the map
Once the map has been vectorize, we need to convert it to a raster using standard GIS tools. 

1. Search for the 'Rasterize' tool in the Processing Toolbox. 
2. Select the Input Layer as the new vector layer from step 2.
3. Select the 'ID' field for the parameter 'Field to use for a burn-in value [optional]'. This will specify which value of the polygon feature attributes will be used for the raster map.
4. Select 'Pixels' in the 'Output raster size units' dropdown menu. This specifies that we will define the size of the new raster based on a user-specified number of pixels that are defined in steps 5 and 6 below.
5. Select 1000 for the 'Width/Horizontal resolution' parameter.
6. Select 1000 for the 'Height/Vertical resolution' parameter.
7. For the 'Output extent' parmater select the '...' dropdown menu -> 'Calculate from Layer' -> Select the newly created layer from step 2.
8. Select 11 for the 'Assign a specified nodata value to output bands [optional]'. The value of 11 corresponds to a nodata value used by SEDucate (see Table). 
9. Click Run
10. Once the raster map has been created, follow the original [step 2](https://github.com/BjornNyberg/SEDucate/wiki/User-Guide#step-2---create-sedimentary-logs) in the creation of the sedimentary logs. 

![Media14](https://user-images.githubusercontent.com/37108459/178726994-2ef59f57-e521-44a2-b90b-46a4d0f9db76.gif)

![Media13](https://user-images.githubusercontent.com/37108459/178727698-e4c05428-e6aa-4b49-aab9-5a0948cf4123.gif)

# Create New Sedimentary Log Sequence
If we want to create a new depositional environment, facies association or facies in the vertical sequence of a sedimentary log there are two additional tools available in the SEDucate plugin. 

_Note - The current implementation of SEDucate will require the new depositional environments to be mapped in a plan-view perspective in order to generate the vertical sequence of environments based on Walthers Law._

## Create New Environment
For instance, if we wanted to further subdivide the environment of the shoreface into lower and upper shoreface we would apply the following procedure. 

1. Click the '5. Create New Environment' script.
2. Write 'Lower Shoreface' for the 'Name' field.
3. Select a 'Start Grainsize' of 'v. fine'.
4. Select a 'Min Grainsize' of 'v. fine'.
5. Select a 'Max Grainsize' of 'Medium.
6. Select a thickness of 3 (measured in plot units).
7. Select a 'Coarsening Upwards' trend.
8. Select a 'Sharp' contact.

The parameters defined above describe the basic grainsize profile and trend of the sedimentary log. To add sedimentary structures to the grainsize profile use the Advanced Parameters dropdown menu.

9. In this example we will select the '...' option for the 'Fine Grainsize Structures' and the 'Medium Grainsize Structures' parameters.
10. Select the 'hcs' button for hummocky cross-stratification and click 'OK'. This will now provide the algorithm with sedimentary structures that would be expected within that environment at that grainsize. 
11. Click 'Run'

Once the algorithm is complete there will be a new message saying 'INFO - New x environment created with a raster code of x.' This new raster code has been added to the Table mentioned in the previous section. Now you can create a [new sedimentary environments map](https://github.com/BjornNyberg/SEDucate/wiki/User-Guide#create-new-sedimentary-maps) that contains the new raster code to apply the new depositional environment into a sedimentary log sequence. 

![Media_15](https://user-images.githubusercontent.com/37108459/178797454-4363d643-3bbc-49a0-8746-183943a6ded6.gif)

## Delete Depositional Environment

To delete a a depositional environment profile use the '6. Delete Environment' tool. Select the environment that you wish to delete and press run.

_**Important** - This step is permanent and cannot be reversed._

## Adding Sedimentary Structures

To add new sedimentary structures not currently available in the SEDucate plugin for the creation of a new depositional environment, you need to use the following steps:

1. Navigate to the QGIS plugin directory - normally available at _C:\Users\username\AppData\Roaming\QGIS\QGIS3\profiles\default\python\plugins\seducate_
2. Find the structures folder
3. Copy and paste a new sedimentary structure into the folder as a 155x33px jpg image.




