The goal of the LaserVision project is to be able to generate an aerial path for drones that not only avoids obstacles from the terrain, but also remains within close enough proximity of the ground that it can perform LiDAR scans. 

***

The first step in this process is to use data already generated from aerial surveying to create an elevation map of the highest obstacles in each block of a grid (rasterizing the data). This is done by taking USGS data and processing it using ArcGis. More info about this step can be found on our [DEM Page](https://github.com/ThisChessPlayer/LaserVision/wiki/DEM).

The rasterized datafile is then passed into the path planning script, which generates waypoints in 3D space. When connected, these form a path that avoids all terrain obstacles. More info about this step can be found on our [Path Planning Page](https://github.com/ThisChessPlayer/LaserVision/wiki/PathPlanning).