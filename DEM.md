### Digital Elevation Map (DEM)
- ArcGis was our software of choice for rasterizing the raw LAS LiDAR point clouds.
- A script was written using this software (`las2dem.py` from the `scripts/` folder).
- Used in the pathfinding algorithm to avoid canopy, buildings and stay above a certain elevation of the ground.
- This DEM is generated from a raster of point cloud data from LAS files to a GeoTIFF format.


### Example rendered GeoTIFF from USGS Survey of San Diego 
Buildings and Canopy       |    Bare Earth Model
:-------------------------:|:-------------------------:
![](https://github.com/ThisChessPlayer/LaserVision/blob/master/images/usgs-buildings-canopy-model.png?raw=true)  | ![](https://github.com/ThisChessPlayer/LaserVision/blob/master/images/usgs-bare-earth-model.png?raw=true)

### Install + Setup
- Download and install a copy of [ArcMap](https://desktop.arcgis.com/en/). 
  - Note: A license is required and ArcMap only works on Windows.
- Once installation has been completed, the setup windows should have installed a copy of Python 2.7. This is necessary to run the scripts as this has the ArcGIS python packages.
- Edit the `las2dem.py` file with necessary parameters (Dataset location, output file names, rasterization params, etc) as it does not take in command arguments (as of right now).
- Then you should be able to run the script and generate the DEM in the format you want (based on output file name extension).
