# Tools

Below are the scripts of the SEDucate plugin with a description of each input parameter.

1. **Configure SEDucate** - Used to install the necessary modules needed to run the SEDucate toolbox. See installation guidelines [here.](https://github.com/BjornNyberg/NetworkGT/wiki/1.-Digitising-Tools)
2. **Load Example** - Load an example depositional environment map to create the sedimentary logs.

     1. *Choose an example...* - Select an example from the dropdown list to choose that premade depositional environment map.

     2. *Load Google Satellite Basemap* - Load Google Satellite Imagery Basemap to visuallize the depositional environments. 

3. **Create Sedimentary Logs** - Create the sedimentary logs based on the depositional environment map in the previous step.

     1. *Sedimentary environments map* - A raster image containing the classification of sedimentary environments whereby the raster value corresponds to 
        an environment (see table below). The raster image may be 2 bands containing the classification in the first band and the current direction map 
        in the second band (see current direction map parameter).
     2. *Sedimentary log locations (optional)* - A point layer containing the locations of the sedimentary logs. 
     3. *Number of random sedimentary logs* - Number of sedimentary logs to be randomly created within the extent of the sedimentary environments map. 
        _Note - This option will only be applied if a sedimentary logs locations point file was not supplied._

     ***Advanced options***

     4. *Number of environments per log* - Number of environments to be created in a vertical sedimentary log.
     5. *Probability matrix distance (in pixels)* - Search radius from each sedimentary log location in pixels used to calculate the probability that a 
        sedimentary environment will change in a vertical succession based on Walthers law.  
     6. *Minimum distance between logs (map units)* - Minimum distance between each randomly created sedimentary log location provided in map units 
        (e.g., meters or degrees).
     7. *Extent of random logs (optional)* - Maximum extent within which the randomly created sedimentary log locations should be created.
     8. *Current direction map (optional)* - A raster image specifing the drainage direction using a D8 flow direction method (1 to 128). Based on the 
         flow direction, current directions can be created on the sedimentary logs.   

4. **Print Layout Template** - Based on the extent of the sedimentary logs, create a print layout to create student exercises. The print layout is generated with a random number of letters and numbers and can be found under project -> layouts.  


***
## User Guide

## QGIS Basics
[![QGIS Basics](https://img.youtube.com/vi/NHolzMgaqwE/0.jpg)](https://www.youtube.com/watch?v=NHolzMgaqwE)
