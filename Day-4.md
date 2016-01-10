
Which in C turned out like this.

```c
double sigma = 1;
int W = 5;
double kernel[W][W];
double mean = W/2;
double sum = 0.0; // For accumulating the kernel values
for (int x = 0; x < W; ++x) 
    for (int y = 0; y < W; ++y) {
        kernel[x][y] = exp( -0.5 * (pow((x-mean)/sigma, 2.0) + pow((y-mean)/sigma,2.0)) )
                         / (2 * M_PI * sigma * sigma);

        // Accumulate the kernel values
        sum += kernel[x][y];
    }
```

- [Reference](http://stackoverflow.com/a/8204867/478949)

Which I then converted to better suit the format at which an image was read by the `stb` library; a one-dimensional array of pixel components (with no padding).

```c
double computeGaussian(double x, double y, double sigma, double mean)
{
    return exp(-0.5 * (pow((x - mean) / sigma, 2.0)
                     + pow((y - mean) / sigma, 2.0)))
                / (2 * M_PI * sigma * sigma);
}

double computeKernel(double *out,
                     const int W,
                     const double sigma)
{
    double mean = W / 2,
           sum = 0.0;

    for (int x = 0, i = 0; x < W; ++x)
        for (int y = 0; y < W; ++y) {
            out[i] = computeGaussian(x, y, sigma, mean);
            sum += out[i];
            i++;
        }

    return sum;
}


int normalise(double *out,
              const double sum,
              const int width,
              const int height)
{
  for (int h = 0, i = 0; h < height; h++)
  {
    for (int w = 0; w < width; w++)
    {
      out[i] /= sum;
      i++;
    }
  }

  return 0;
}
```