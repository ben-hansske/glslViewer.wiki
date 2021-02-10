There are three "drivers" to use when create the OpenGL context for GlslViewer:

* **GLFW** a cross platform windowing system which brings support for all Linux, MacOS and Windows OS.

* **KMS** this use Linux direct rendering manager or DRM to create a GL context without X11. it's the default for RaspberryPi's v4 (you will need to set up you GL Drivers to "fake KMS").

* **VideoCore IV** which also creates a context without X11 and is the legacy drivers for Raspberry PI previous to v4.

Although the `Makefile` will choose the best one for your OS (except Windows that requires [preMake](https://premake.github.io/) ), you can force the make script to specifying one by using the `DRIVER=` argument follow by: `glfw`, `gbm` or `vc`. So it might looks like:

```
make DRIVER=glfw
make DRIVER=fake_kms
or
make DRIVER=legacy
```

This is particularly useful when compiling for the RaspberryPi because you can choose between working on a X11 environment or directly from the console (default behavior in RPi). Note that if you have a Raspberry Pi 4 you will need to choose "Fake KMS" as your GL Driver.

This also means unless you are in a Raspberry Pi 3 or under, you will need to install some dependencies:
* GLFW
* GBM: only for RaspberryPi 4 
* FFMPEG: read more about this in "[compiling with video support](https://github.com/patriciogonzalezvivo/glslViewer/wiki/Compiling-with-video-support)" only if you want support for videos

The following are the different steps depending on your OS: 

* Linux
  - [Ubuntu](https://github.com/patriciogonzalezvivo/glslViewer/wiki/Compiling#a-compiling-on-ubuntu-and-other-debian-distributions-with-glfw)
  - [Raspbian](https://github.com/patriciogonzalezvivo/glslViewer/wiki/Compiling#c-compiling-for-raspberrypi-with-glfw-gbm-or-vc)
  - [Arch](https://github.com/patriciogonzalezvivo/glslViewer/wiki/Compiling#d-compiling-on-arch-linux)
  - [Fedora](https://github.com/patriciogonzalezvivo/glslViewer/wiki/Compiling#b-compiling-on-fedora-distributions-with-glfw)
* [MacOS](https://github.com/patriciogonzalezvivo/glslViewer/wiki/Compiling#e-compiling-on-macos)
* [Windows 10](https://github.com/patriciogonzalezvivo/glslViewer/wiki/Compiling#f-compiling-on-windows)

**Note:** you need to install the GIT client by your self

## A. Compiling on Ubuntu and other Debian distributions (with GLFW)

You can choose to install the GLFW 3 library using the package manager:

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install libglfw3-dev
```

But, in Ubuntu 18.04 is recommended to compile GLFW3 from source:

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install cmake xorg-dev libglu1-mesa-dev
cd ~
git clone https://github.com/glfw/glfw.git
cd glfw
cmake .
make
sudo make install
```

Once GLWF is install proceed to compile GlslViewer

```bash
git clone https://github.com/patriciogonzalezvivo/glslViewer.git
cd glslViewer
make -j 4
sudo make install
```

## B. Compiling on Fedora distributions (with GLFW)

Install the GLFW 3 library, build tools are already included in the base install.

```bash
sudo dnf install mesa-libGLU-devel glfw-devel libXi-devel gcc-c++ libXxf86vm-devel
sudo yum install libXdamage-devel
```

Download the glslViewer code, compile and install:

```bash
git clone http://github.com/patriciogonzalezvivo/glslViewer
cd glslViewer
make
sudo make install
```

## C. Compiling for RaspberryPi (with GLFW, GBM or VC)

Although you can install GlslViewer from `apt` they are usually outdated:

```bash
sudo apt-get install glslviewer
```

So I highly recommend compiling from source with one of the following options.

### C.a Compiling `glwf` to run on a X11 windows system on RaspberryPi

Raspbian is a Debian distribution so this option is similar to A. It's important to understand that the resulting binaries will only run inside a X11 window manager.

### C.b Compiling `legacy`: using VideoCore IV drivers (Raspberry Pi before version 4)

Video Core IV drivers and libraries already comes on Raspbian distributions, so you don't need to install any dependency. You just need to clone and compile: 

```bash
cd ~
git clone http://github.com/patriciogonzalezvivo/glslViewer
cd glslViewer
make
sudo make install
```

### C.c Compiling `fake_kms` using the newer VideoCore VI drivers on Raspberry Pi version 4 and up

Raspberry Pi v4, at the moment of writing this, has no full KMS driver, because the GPU is different from the previous ones. Instead of using the vc libraries, you will need to use the DRM/GBM.

You need to install:

```
sudo apt-get install libegl1-mesa-dev libgbm-dev libgles2-mesa-dev
```

Make sure on your `/boot/config.txt` you have the following lines present and uncommented:

```
dtoverlay=vc4-fkms-v3d
max_framebuffers=2
hdmi_force_hotplug=1
```

Then compile the code and install:

```bash
cd ~
git clone http://github.com/patriciogonzalezvivo/glslViewer
cd glslViewer
make
sudo make install
```

### D. Compiling on Arch Linux

Install GLFW dependencies

```bash
sudo pacman -S glu glfw-x11
```

Then download, compile and install:

```bash
git clone http://github.com/patriciogonzalezvivo/glslViewer
cd glslViewer
make
sudo make install
```

There is also a AUR package [glslviewer-git](https://aur.archlinux.org/packages/glslviewer-git/) with an [AUR helper](https://wiki.archlinux.org/index.php/AUR_helpers).


### E. Compiling on MacOS

Install GLFW dependencies using `brew`:

```bash
brew update
brew upgrade
brew tap homebrew/versions
brew install glfw3 pkg-config
```

Then download, compile and install:

```bash
git clone http://github.com/patriciogonzalezvivo/glslViewer
cd glslViewer
make
make install
```

Alternativelly there is a [Homebrew](https://brew.sh) formula for glslViewer and its dependencies, but not always have the latest version:

```bash
brew update
brew upgrade
brew install glslviewer
```

**Important Note** : If `glfw3` was installed before, after running the code above, remove `glfw3` and try:

```bash
brew install glfw3 pkg-config
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig
make
make install
```

### F. Compiling on Windows


* Download [Visual Studio 2019](https://visualstudio.microsoft.com/vs/) and install. Make sure to check "Desktop development with C++" and "Universal Windows Platform development"
![vs2019](https://github.com/patriciogonzalezvivo/glslViewer/blob/master/images/vs2019.png)

* Clone the entire repository

```
git clone https://github.com/patriciogonzalezvivo/glslViewer.git
git submodule update --init
```

* Download [PreMake 5.0](https://github.com/premake/premake-core/releases)
* Extract `premake.exe` in the `glslViewer/` folder
* Run: 
```
premake5.exe vs2019
```
* Open the generated project (`glslViewer.sln`) with Visual Studio 2019
* Compile and run
