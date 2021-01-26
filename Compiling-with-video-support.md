Beside the if you use GLFW, GBM/DRM or Video Core IV drivers if you want to load video files, capture devices or streaming URL you will need [`libav`](https://libav.org/) dependencies (same libraries behind the amazing FFMPEG). To install those dependencies please do

* **MacOS**:

```
brew install ffmpeg
```

* **Linux**:

```
sudo apt install ffmpeg libavcodec-dev libavcodec-extra libavfilter-dev libavfilter-extra libavdevice-dev libavformat-dev libavutil-dev libswscale-dev libv4l-dev libjpeg-dev libpng-dev libtiff-dev
```

And then compile with the following argument

```
make LIBAV=true
sudo make install
```