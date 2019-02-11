I got the urge to try my hand at noise based maps due to https://cartographersguild.com/showthread.php?t=26931. I use a poisson disc generator to generate random points, use delaunay triangulation to piece them together, then connect the points based somewhat on chance and changes of elevation.

Originally I had rivers going downhill, which led to 

![rivers attempt 1](https://github.com/RichardTang75/noise_map/blob/master/images/river_1.png)

which has rivers starting from the mountains as well as rivers connecting to one another midstream.

I then changed it so that rivers started from low elevations and worked their way up, which made things better, but still kept the rivers connecting suddenly midstream.

![rivers attempt 2](https://github.com/RichardTang75/noise_map/blob/master/images/river_2.png)

Finally, I read a bit more on how the other guy did it, made each river "capture" its own points and prevent others from taking them. This finally lead to the pleasing results with few points:

![rivers final few points](https://github.com/RichardTang75/noise_map/blob/master/images/final_river_few_points.png)

and many points:

![rivers final many points](https://github.com/RichardTang75/noise_map/blob/master/images/final_river_many_points.png)
