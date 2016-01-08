### Circular Blur

Today was all about getting a perfectly square area of an image into a perfect circle, and in doing so I encountered a wealth of new topics to explore. First and foremost, the ability to generate a ramp with values from 0-1, and then "fit" those values into an array of 8-bit chars for output as an image for visualisation. A true mouthful.

The next challenge was in actually looking at this image, and as I was using Sublime for image display - which doesn't provide an ability to zoom - I figured I'd take this opportunity to get my head around resizing an image. But, as opposed to how resizing was done in pset4, this time we were using an in-memory linear array of pixels with multiple components; i.e. colors.

Next, I wanted an increasing strength towards the center of the circle. This turned out to involve interpolating between the Gaussian kernel, and an "identity" kernel. That is, a kernel which when applied had no effect.

Equipped with my radial ramp, I set out to overlay it across the currently blurred area and to sample from it in order to get the "weight" that was to determine how much of the kernels to apply to the final pixel.

Later it struck me that a more efficient method was to simply calculate the ramp - that is, distance from the center of the area - as I was moving along applying the kernels. 

#### Allocating past the bounds

During the resizing experiment, I updated the dimensions of the file write portion accordingly and produced a n-sized image. It looked *almost* correct. It was resized, but with an odd offset that I simply could not narrow down.

After a while, I realised I had correctly updated the dimensions, but forgot to read from the array containing the newly resized image. It was reading from the original, which just so happened to be lying right in front of the new array in memory, resulting in the old array getting squashed into the sides of the resulting image, producing the odd offset I had seen earlier.