Our path planning algorithm utilizes rasterized LiDAR data (highest elevation map) to do the following in order of priority:
1. Avoid terrain obstacles. 
2. Attempt to remain close enough to the ground for the attached LiDAR sensor to sense the ground.
3. Ensure movement is reasonable within the movement parameters of the surveying vehicle.

This is done through:
1. Interpolating the waypoints across the terrain, adjusting their heights to be just over the surface map.
2. Smoothing the waypoints upwards, such that the path is simplified and within the parameters of the vehicle, but will never collide with the terrain. As a secondary priority, the smoothing attempts to ensure that at all points, the vehicle will be able to stay within a certain proximity to the bare earth.