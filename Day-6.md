Today is about building a graphical user interface for the Gaussian Blur I've developed in the past week, and also about wrapping things up, reflecting on what I've done and how I could have done it differently.

<br>
<br>
<br>

### Graphical User Interface

There were a few choices available for developing the GUI.

1. I could have found a GUI library stuck with C
2. Or, I could have developed a web interface with JavaScript and PHP
3. Or, I could develop Python and PyQt

I chose the latter due to wanting most of the focus of this project to lie on the C implementation of the algorithm and effect, and I already have some familiarity with the language and library.

Here is how it ended up looking.

```bash
$ cd blur/build
$ python3 -m blur ./blur ../res/default.png
```

![untitled](https://cloud.githubusercontent.com/assets/2152766/12237235/999ea12a-b875-11e5-9694-70068d9fe55c.gif)

#### Interprocess Communication

Since the GUI is written in Python, but the algorithm was implemented in C, I needed some way for the two languages to communicate.

```
 ___________       ________________
|           |     |                |
| C >> file |-----> file >> Python |
|___________|     |________________|
```

The most straightforward method, and the one I designed the command-line interface for, was for C to write to disk, and for Python to read from it. There they would have a common ground; a language they both speak.

The only remaining thing to do was to trigger a launch of the `blur` executable from within the Python process.

```python

with subprocess.Popen([self.executable,
                       "-x", str(self.pos[0]),
                       "-y", str(self.pos[1]),
                       "-s", str(self.size),
                       "-r", "9",
                       "-k", "5",
                       "-o", "out.png",
                       self.image],
                      stdout=subprocess.PIPE,
                      stderr=subprocess.STDOUT,
                      bufsize=1,
                      universal_newlines=True) as popen:
    for line in popen.stdout:
        sys.stdout.write(line)
```

<br>
<br>
<br>

### Cross-platform

The final thing I wanted to try, was that of cross-platform compatibility.

As I was already using CMake, I quickly tried compiling with Visual Studio 2015 only to find that several of the functions from standard library headers I was using was in fact *not* compatible with Windows.

- `basename`
- `dirname`
- `getopt`

Unfortunately, `getopt` is used quite a bit and stood for the entire command-line interface. Rather than rewrite it and thus parsing arguments by hand, I luckily found an easily added Windows-port of `getopt` that I entered into my `CMakeLists.txt` file for inclusion when the compiler was `MSVC`.

`basename` on the other hand proved more difficult; although there was an equivalent on Windows that would have fit quite well, `_splitpath()`, it still meant I would need to write most of the functionality, and parsing strings in C, as I have learnt, is a big pain. So I removed it from the CLI.

Next up was enabling use of the GUI on Python 3 *and* Python 2. I had written the modules such that they would be executable on both versions, with one remaining difference. The way `subprocess.Popen` provides output and Python handles input is slightly different (i.e. Unicode) and thus they required unique implementations of the core function loading the compiled C executable.

<br>
<br>
<br>

### Potential Optimisations

- [Interactive CLI](#interactive-cli)
- [`stdout` vs. `FILE`](#stdout-vs-file)
- [Isolated Output](#isolated-output)
- [Interpolation vs. Recompute](#interpolation-vs-recompute)
- [Caching the Kernel](#caching-the-kernel)
- [Multiprocessing](#multiprocessing)
- [GPU](#gpu)

#### Interactive CLI

Currently, the `blur` process is launched per-frame. This means a buffer is allocated, filled and freed every frame. This is highly inefficient.

What we could have done instead, is to launch the process, allocate buffers and potentially pre-calculate a number of kernels. Then, via `stdin`, we could take command from the user and perform computations without allocating or freeing memory between commands.

```bash
$ blur -o out.png in.png
```

#### `stdout` Versus `FILE`

Currently, an input file is read in full, and an output file is written in full, only to be read once more by the GUI. What we could do instead, is output the resulting image to `stdout`, potentially as a base64 string, and read that directly from the GUI. Cutting out a huge portion of I/O which is undoubtedly slowing things down tremendously.

#### Isolated Output

Currently, an entire image is loaded into memory and copied into a new buffer. During copy, a kernel and interpolation is computed for each pixel in the the influence area. Finally, the whole buffer is written into a file, which is then fully loaded by the GUI for display.

This is highly inefficient!

What I could do instead, is to only output the influence area to stdout and pass that directly to the parent GUI for display. I would expect an exponential increase in performance.

#### Interpolation vs. Recompute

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

#### Caching the Kernel

At the moment, the Gaussian and identity kernel are interpolated once per pixel within the influence area.

![image](https://cloud.githubusercontent.com/assets/2152766/12232797/915189f4-b859-11e5-8ad2-554d4a3061d1.png)

But, because the influence area is a fixed circle, we could first of all skip computation of pixels in the corner areas, as they are a perfect identity kernel anyway and thus won't make any different in the final output.

Secondly and more importantly, because it is a circle, we could compute only `(n - 1) / 2` where `n` is the width and height, such as 7 in a 7x7 kernel. See the area highlighted in purple above. We could then reuse this calculation on the opposite side, and in fact, around the whole circle, by simply looking up the corresponding value in the pre-computed kernel, perhaps via a hash-table of linked-lists.

This optimisation applies equally well for both interpolation and recompute.

#### Multiprocessing

Because each pixel is independent of the next, this effect should be applicable to multiprocessing. Pixels could be dispatched in chunks by the number of cores present in the system; e.g. 8 cores could get 10x20 pixels each in an 40x40 image.

The most promising approach I could find, apart from handling threading by hand in C, was Inter Threading Building Blocks.

#### GPU

Because we are dealing with pixels, and because there is very little communication between input and computation at run-time - i.e. data is sent once and then returned in full - the algorithm should be suitable for calculation on the GPU, facilitating a much higher parallelism and ultimately much higher performance. Especially with an interactive interface where most data is cached and pre-processed up-front.

Apart from going full OpenGL, the most promising approach I found was OpenCL.

<br>
<br>
<br>

### Unknowns

There are at least three unknowns in the final result.

- [**banding**](https://en.wikipedia.org/wiki/Colour_banding) 
- **darkening** of the influence area
- **strength** of the effect

I took special care not to darken the result by normalising the kernel, regardless of the inner values. But yet, it darkened. The banding is more of a mystery; the values are all `double` which should be enough to encompass the possible values? It's likely something happening during the interpolation.

Finally, the most obvious problem is the (lack of) strength of the effect. I haven't been able to figure out how to increase the strength. I found that increasing the radius (sigma) along with the width/height of the kernel did make the effect stronger, but only up till a certain point.

The strongest was this.

```bash
$ # A 5x5 kernel and 9 pixel radius on a 60x60 pixel area of influence
$ ./blur -o out.png in.png -k 5 -r 9 -s 60
```

![out](https://cloud.githubusercontent.com/assets/2152766/12232574/b958137a-b857-11e5-911d-bb4f2126fdcf.png)

I found that if I wanted a stronger effect, I would have to keep increasing the kernel and radius, which would ultimately lead me to run out of space in the image as it requires a distance from the image edge proportional to the kernel size..