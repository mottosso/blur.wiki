I set out to break down the problem into a smaller, more easily reachable goals.

<br>
<br>
<br>

### Divide and conquer

It was clear that I did not yet encompass enough knowledge to start writing the final program. So instead I needed to find smaller goals whose solutions I could more easily visualise in my head before attempting to code it.

1. Load an image
2. Blur entire image
3. Blur portion of image
4. Blur portion of image, where portion of a circle
5. Blur image with a radial falloff
6. Provide a command-line interface to the effect
7. Provide a graphical user interface for the command-line interface
8. Done!

Time will tell whether any of these goals will need to be broken down further.

<br>
<br>
<br>

### Loading an image

As luck will have it, I had recently come into contact with an external library for loading images and was keen on trying it. From my experience in pset4, loading a Bitmap image, it seemed as though this was a topic I could handle, but something I would rather delegate elsewhere for now and focus on the task at hand which was figuring out how to blur anything.

- https://github.com/nothings/stb/blob/master/stb_image.h

This library also provide the means for writing an image, closing the I/O loop.

- https://github.com/nothings/stb/blob/master/stb_image_write.h

And with that, I would tick of goal number 1, and move onto blurring.

<br>
<br>
<br>

### Gaussian Blur

Turns out, that Gaussian blur is achieved using something known as "convolution filtering" which in a nutshell is about averaging a pixel with its neighbouring pixels.

The averaging was made by building a matrix of the source pixel and it's immediate neighbours, and then multiplying that with a matrix of equal size but populated with values from the ["Gaussian function"](https://en.wikipedia.org/wiki/Gaussian_function) which looks like this.

![image](https://cloud.githubusercontent.com/assets/2152766/12222429/1030dfb4-b7b4-11e5-833c-7927f28d1e36.png)

As I had no idea how to actually apply this, I resorted to picking a pre-built kernel from a nearby website.

- http://setosa.io/ev/image-kernels/

This is where I also learnt that convolution is quite a useful technique, applicable not only to a wide variety of effects, but also to other disciplines such as audio and physics!

<br>
<br>
<br>

### Understanding The Problem

In an attempt to best flex my algorithm muscles, I decided early on that I didn't want a pre-cooked solution for 2d convolution and that I instead wanted to try to figure out an implementation on my own; no matter how naive and inefficient it would most likely become.

So I kept looking at the results on that website, trying hard to understand why each pixel got the value that it got. It didn't take long, it is really quite a simple technique.

Now the difficult part was converting my new-found understanding into C.