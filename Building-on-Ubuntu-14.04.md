This page illustrates how to build `blur` on your machine.

<br>
<br>
<br>

On a good day, you can simply copy-paste this into your terminal. But you'll need to be root. Otherwise, append `sudo` to most of the below commands.

```bash
apt-get update
apt-get install -y \
  build-essential \
  wget \
  make \
  cmake \
  python3 \
  git \
  python3-pyqt5

git clone https://github.com/mottosso/blur.git
cd blur
mkdir build
cd build
cmake ..
make
```

**Testing**

Command-line interface.

```bash
$ ./blur -o out.png ../res/default.png
Wrote: /blur/res/default.png (180x180x0) (x=0, y=80, size=3) to out.png in 0.000s (0.020s total)
```

Graphical user interface

```bash
$ cd blur/build
$ PYTHONPATH=${pwd}../src/python python3 -m blur ./blur ../res/default.png
Launching GUI..
```

See the resulting image in `out.png`, or witness and interact with it in real-time via the GUI.

**Command-line options**

```bash
-x (int)    Position X in pixels, default 0
-y (int)    Position Y in pixels, default 0
-s (int)    Size of influence area in pixels, default 80
-k (int)    Size of kernel, defaults to 5
-r (double) Radius, or strength, of effect. Defaults to 1.0
```