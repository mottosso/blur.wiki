Today is about building a graphical user interface for the Gaussian Blur I've developed in the past week, and also about wrapping things up, reflecting on what I've done and how I could have done it differently.

<br>
<br>
<br>

### Graphical User Interface


<br>
<br>
<br>

### Optimisations

- An interactive command-line interface
- stdout vs. file output
- Only output influence area
- Caching the kernel
- Interpolation vs. recomputing

### Interactive command-line interface

Currently, the `blur` process is launched per-frame. This means a buffer is allocated, filled and freed every frame. This is highly inefficient.

What we could have done instead, is to launch the process, allocate buffers and potentially pre-calculate a number of kernels. Then, via `stdin`, we could take command from the user and perform computations without allocating or freeing memory between commands.

```bash
$ blur -o out.png in.png
```

### `stdout` Versus `file` Output

Currently, a file is read in full, and written in full, only to be read once more by the GUI. What we could do instead, is output the resulting image to `stdout`, potentially as a base64 string, and read that directly from the GUI. Cutting out a huge portion of I/O which is undoubtedly slowing things down tremendously.

### Isolated Influence Area

Currently, an entire image is loaded into memory and copied into a new buffer. During copy, a kernel and interpolation is computed for each pixel in the the influence area. Finally, the whole buffer is written into a file, which is then fully loaded by the GUI for display.

This is highly inefficient!

What I could do instead, is to only output the influence area to stdout and pass that directly to the parent GUI for display. I would expect an exponential increase in performance.

### Interpolation vs. Recompute

The Gaussian Blur is applied with decreasing strength outwards from the center of the influence area. The method with which the effect lessens is via linear interpolation between the "identity" and Gaussian kernel.

```
0 0 0         0.06125 0.125 0.06125
0 1 0   --->   0.125   0.5   0.125
0 0 0         0.06125 0.125 0.06125
```

But the effect wasn't quite what I expected.

![image](https://cloud.githubusercontent.com/assets/2152766/12231053/9eca3c3c-b84c-11e5-9948-a6fcd399fe58.png) ![image](https://cloud.githubusercontent.com/assets/2152766/12231074/c50c4c6e-b84c-11e5-9924-4b54cf946cb2.png)

Disregarding the fact that the target effect is substantially stronger than what I could achieve, it is also the case that it isn't *just* a blend between identity and a single Gaussian kernel, but rather a blend of radiuses.

See how the apparent *radius* of the effect is visible larger towards the center than it is at the border?

What I probably should have done instead, is to not interpolate but rather recompute the kernel using different with differing radiuses (sigma's). The one obstacle in doing this currently is that the kernel-size and sigma are not related. That is, changing one does not affect the other, and it's likely that these have an invariant I could use to perform the falloff.

In doing so, it is also likely that I would be able to blur closer to the edge of an image, because currently the distance from the edge is proportional to the size of the influence area; i.e. a larger area equals greater distance from the edges.

<br>
<br>
<br>

### Unknowns

There are at least two unknowns in the final result. One is the apparent [**banding**](https://en.wikipedia.org/wiki/Colour_banding) in the influence area, and the other is the **darkening**.

I took special care not to darken the result by normalising the kernel, regardless of the inner values. But yet, it darkened. The banding is more of a mystery; the values are all `double` which should be enough to encompass the possible values? It's likely something happening during the interpolation.