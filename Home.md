The goal of the LaserVision project is to be able to generate an aerial path for drones that not only avoids obstacles from the terrain, but also remains within close enough proximity of the ground that it can perform LiDAR scans. 

***

The first step in this process is to use data already generated from aerial surveying to create an elevation map of the highest obstacles in each block of a grid (rasterizing the data). This is done by taking USGS data and processing it using ArcGis. More info about this step can be found on our [ArcGis Page](https://github.com/ThisChessPlayer/LaserVision/wiki/ArcGis).

The rasterized datafile is then passed into the path planning script, which generates waypoints in 3D space which when connected, forms a path that avoids all terrain obstacles.