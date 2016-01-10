Below is the first working attempt at implementing a convolution filter by hand, without programming reference, in C.

```c
#define _XOPEN_SOURCE

#include <ctype.h>
#include <stdio.h>
#include <stdint.h>
#include <assert.h>
#include <stdlib.h>
#include <stdbool.h>
#include <unistd.h> // getopt

#define STB_IMAGE_IMPLEMENTATION
#define STB_IMAGE_WRITE_IMPLEMENTATION
#include "stb_image.h"
#include "stb_image_write.h"


/** Multiple image with kernel; i.e. convolute image.
 *
 *  @param width   Width in pixels of /p data
 *  @param height  Height in pixels of /p data
 *  @param comp    Number of components of each pixel; i.e. RGB = 3
 *  @param data    Pointer to the pixel data; i.e. data[0] = R, data[2] = B
 *  @param kernel  Matrix which to apply to pixel data
 *
 */
uint8_t
convolve(int width,        // width of image
         int height,       // height of image
         int components,   // number of components/channels
         uint8_t *in,      // pointer to the start of incoming image
         uint8_t *out,     // pointer to the start of outgoing image
         double kernel[],  // kernel used for convolution
         int kernelWidth,  // width of kernel
         int kernelHeight) // height of kernel
{

  /* Current pixel */
  uint8_t *inPixel = in;
  uint8_t *outPixel = out;

  for (int h = 0; h < height; h++)
  {
    for (int w = 0; w < width; w++ )
    {
      if (h < 1 || h > (height - 2) || w < 1 || w > (width - 2))
      {
        /* Skip border for now, color it black */
        for (int i = 0; i < components; i++)
        {
          outPixel[i] = 0x00;
        }
      }
      else
      {
        /* 3x3 sample around current pixel
         +----------|---------|---------+
         |          |         |         |
         | (-1, -1) | (0, -1) | (1, -1) |
         |          |         |         |
         |----------|---------|---------|
         |          |         |         |
         | (-1,  0) | (0,  0) | (1,  0) |
         |          |         |         |
         |----------|---------|---------|
         |          |         |         |
         | (-1,  1) | (0,  1) | (1,  1) |
         |          |         |         |
         +----------|---------|---------+
        */

        uint8_t *topLeft      = inPixel - width * components - components;
        uint8_t *top          = inPixel - width * components;
        uint8_t *topRight     = inPixel - width * components + components;
        uint8_t *left         = inPixel - components;
        uint8_t *middle       = inPixel + 0;
        uint8_t *right        = inPixel + components;
        uint8_t *bottomLeft   = inPixel + width * components - components;
        uint8_t *bottom       = inPixel + width * components;
        uint8_t *bottomRight  = inPixel + width * components + components;

        uint8_t *sample[] = {
          topLeft,      top,        topRight,
          left,         middle,     right,
          bottomLeft,   bottom,     bottomRight
        };

        /* Mix each component separately */
        for (int component = 0; component < components; component++)
        {
          /* Sum of convolution, per component */
          uint8_t **samplePixel = sample;
          double *kernelPixel = kernel;
          uint8_t sum = 0;

          for (int sh = 0; sh < kernelHeight; sh++)
          {
            for (int sw = 0; sw < kernelWidth; sw++)
            {
              uint8_t *px = inPixel[];
              sum += (*samplePixel)[component] * (*kernelPixel);

              samplePixel++;
              kernelPixel++;
            }
          }

          outPixel[component] = sum;
        }
      }

      inPixel += components;
      outPixel += components;
    }
  }

  return true;
}


int main(int argc, char **argv)
{
  int x = 0, y = 0, s = 0;

  int c;
  while ((c = getopt(argc, argv, "x:y:s:")) != -1)
    switch (c)
    {
      case 'x':
        x = atoi(optarg);
        break;
      case 'y':
        y = atoi(optarg);
        break;
      case 's':
        s = atoi(optarg);
        break;
      default:
        return 1;
    }

  if (argc - optind != 1)
  {
    printf("Usage: ./blur [x] [y] [size] input\n");
    return 1;
  }

  const char *fname = argv[optind];
  int width, height, comp;
  uint8_t *pixelsIn = stbi_load(fname, &width, &height, &comp, 3);
  comp = 3;
  uint8_t *pixelsOut = (uint8_t *) calloc(height * width * comp, sizeof(uint8_t *));

  if (pixelsIn == NULL)
  {
    printf("Could not load %s.\n", fname);
    return 1;
  }

  double kernel[] = {
    0.0625, 0.125, 0.0625,
    0.125,  0.25,  0.125,
    0.0625, 0.125, 0.0625
  };

  printf("Blurring: %s (%ix%ix%i)\n", fname, height, width, comp);
  convolve(width, height, comp, pixelsIn, pixelsOut, kernel, 3, 3);

  const char* dst = "out.png";
  if (stbi_write_png(dst, width, height, comp, pixelsOut, 0) == 0)
  {
    printf("Could not write %s\n", dst);
  }

  stbi_image_free(pixelsIn);

  return 0;
}
```