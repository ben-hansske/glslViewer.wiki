Decode videos files, capture devices or streaming URL on the CPU you will need [`libav`](https://libav.org/) dependencies (same libraries behind the amazing FFMPEG). RaspberryPi < 4 can also do GPU decoding (which need no extra dependencies).


## On **MacOS** CPU video decoding using FFMPEG

Install libav libraries through ffmpeg

```
brew install ffmpeg --build-from-source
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


## **Linux** CPU video decoding using FFMPEG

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


## Raspberry Pi GPU Video decoding using OpenMAX/MMAL 

This for the moment only works on all Raspberry Pi models except on RaspberryPi 4 which have a different video chip and drivers. Previous versions to RPi v4 can do GPU decoding of RespberryPi Cameras through MMAL or H264 video files through OpenMax at surprisingly fast speeds like 60fps at 1080p!!

To open the video camera stream use the `--video ...` argument (similarly that MacOS) but follow by the desired width, height, fps and rotation: `--video <widthxheight>[xfps][xrotation]`. (note the fps and rotation are optative)

```
glslViewer examples/2D/00_tests/test.frag --video 1920x1080x30
```

To open H264 video files just add the path to it. For the moment it needs to be a raw H264 file (finishing on the `.h264` extension) otherwise will be picked up by the cpu-based ffmpeg decoder (if it's present). 

You can test with the big bunny example present on all Raspbian distributions:

```
glslViewer examples/2D/00_tests/test.frag /opt/vc/src/hello_pi/hello_video/test.h264
```

Or convert a your own file using ffmpeg:

```
ffmpeg -i test.mp4 -vcodec copy -an -bsf:v h264_mp4toannexb test.h264
```