I got the idea for province generation hewing to natural features from https://mewo2.com/notes/terrain/. Originally I tried to do this through a simple flood fill for each city with xy bounds determined from other cities. Finally at the end I'd run a function that would assign each pixel to a city based on how low the flood fill terrain-based cost was, leading to this:

![province generation 1](https://github.com/RichardTang75/noise_map/blob/master/images/provinces_1.png)

I thought about how to better choose bounds, coming up with a few ideas that didn't go far before going with choosing the radius for flood fill lookups based on the delaunay graph, with each city having the flood fill bound radius being the distance of the furthest city they were connected to on the delaunay graph. This, combined with a reweighing of terrain costs, lead to:

![province generation 2](https://github.com/RichardTang75/noise_map/blob/master/images/provinces_3.png)

I later tried changing the costs assigned to each pixel per city, including mixtures of manhattan distance, euclidian distance, and the terrain costs. I think I almost used something close to A*. I believe that if I did use A*, it might've given me something more coherent. One of the nice attempts from this (I think) was:

![province generation 3](https://github.com/RichardTang75/noise_map/blob/master/images/provinces_2.png)

Finally I realized that using flood fills and the priority queue I was using wasn't going to give me the results I wanted. I changed to a raycast based cost model, with each pixel being assigned a cost based on the terrain the ray had to go through. A single city's costs would've looked like:

![raycast model](https://github.com/RichardTang75/noise_map/blob/master/images/province_creation.png)

This gave me something that looked significantly better. Lines here form the urquhart graph, which I will probably be using for road creation between cities. I originally wanted to use the relative neighbor graph, but the urquhart graph was easier to implement.

![final provinces](https://github.com/RichardTang75/noise_map/blob/master/images/provinces_urquhart.png)