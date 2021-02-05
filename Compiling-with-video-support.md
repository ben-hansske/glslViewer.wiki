Beside the if you use GLFW, GBM/DRM or Video Core IV drivers if you want to load video files, capture devices or streaming URL you will need [`libav`](https://libav.org/) dependencies (same libraries behind the amazing FFMPEG). To install those dependencies please do

## On **Linux**

Install Libav libraries

```
sudo apt install ffmpeg libavcodec-dev libavcodec-extra libavfilter-dev libavfilter-extra libavdevice-dev libavformat-dev libavutil-dev libswscale-dev libv4l-dev libjpeg-dev libpng-dev libtiff-dev
```

And then compile with the following argument

```
make LIBAV=true
sudo make install
```

Once you compile GlslViewer with LibAV support you can open video files, capture devices and streaming URLs in the same way you load any other image texture. 

```
glslViewer shader.frag video.mp4
glslViewer shader.frag rtsp://wowzaec2demo.streamlock.net/vod/mp4:BigBuckBunny_115k.mov
glslViewer shader.frag /dev/video0
```

**Note**: on RaspberryPi with VC driver support you can open the RespberryPi Cam with MMAL support which should give you 60fps at 1080p! by doing:

```
glslViewer shader.frag --video 0
```

## On **MacOS**

Install libav libraries through ffmpeg

```
brew install ffmpeg
```

And then compile with the following argument

```
make LIBAV=true
sudo make install
```

Once you compile GlslViewer with LibAV support you can open video files, capture devices and streaming URLs in the same way you load any other image texture. 

```
glslViewer shader.frag video.mp4
glslViewer shader.frag rtsp://wowzaec2demo.streamlock.net/vod/mp4:BigBuckBunny_115k.mov
```

On **MacOS** there is no file representation of the capture devices, for that particular case there is a program argument you can use to load the cards using the AVFoundation id number.

1. First learn what is the id of the capture device you want to load

```
ffmpeg -f avfoundation -list_devices on
```

2. Then run glslViewer to load that particular device. In this case it will load the first capture card detected by AVFoundation

```
glslViewer shader.frag --video 0
```
