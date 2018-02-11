Our path planning algorithm utilizes rasterized LiDAR data (highest elevation map) to do the following in order of priority:
1. Avoid terrain obstacles. 
2. Attempt to remain close enough to the ground for the attached LiDAR sensor to sense the ground.
3. Ensure movement is reasonable within the movement parameters of the surveying vehicle.