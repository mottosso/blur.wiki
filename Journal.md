Below is a summary of things learnt and observed, along with a per-day journal with more detailed thoughts.

<br>
<br>
<br>

- [[Day 1]] - Mock up idea as an animation
- [[Day 2]] - Implement Gaussian Blur on an entire image
- [[Day 3]] - Implement command-line interface, project structure and add to GitHub
- [[Day 4]] - Apply blur to square portion of image, given input from command-line
- [[Day 5]] - Apply blur to circular, masked portion of image

<br>
<br>
<br>

### Techniques

These were some of the techniques learnt during this project.

- Pixels as a linear array
- Color and transparency (i.e. "components")
- Interpolating between linear arrays
- Scale an image
- Generate ramp
- Generate radial ramp
- Linear interpolation between 2 arrays
- Fit values of array
- Convolution
- Gaussian blur

<br>
<br>
<br>

### Conscious Decisions

For future reference, when I look back at this age 60. There were a few choices made that may have turned out differently had I had more or less experience in programming beforehand.

1. Functions general, interface specific
  - In a nutshell, it means I made functions stick with general principles and interfaces, taking a perhaps larger number of inputs than was necessary for the particular interface (e.g. command-line interface) I was building. The reason being that I wanted to be able to apply what I learnt to more than just this one interface, I wanted to learn more about the techniques in general, and let the interface bend to its design rather than the other way around.
2. Offsets made external
  - The primary convolution function takes top-left and bottom-right points as four input values, whereas the interface provides inputs for center and size; three values total. The reason being due to point (1).

<br>
<br>
<br>

### Alternative Design and Optimisations

One of the things I realised when completing and finally seeing the result of interpolating between the identity and the Gaussian kernels was that firstly, I probably don't need to consider the edges being a problem as the amount of blur at the precipice of the blurred area is 0 by definition. However, because I had resorted to interpolate between two identically sized kernels, I still needed all surrounding pixels in order to fully calculate one of them prior to interpolating.

What would have been optimal, in terms of quality and effect, would have been to shrink the kernel the further away from the center we got. It is questionable however whether this would be more or less performant, as we would be required to recalculate the kernel and the Gaussian coefficients per pixel. A process potentially suited for optimisation, considering they would remain identical at identical distances from the center, resulting in the amount of kernels equalling the number of pixels from the minX and the center.