The application is capable to output to MPEG-TS and RTMP streams. The first is commonly used in LAN environments as unicast or multicast, the latter among streaming services. The application uses FFmpeg() API to do this, so the capabilities and restrictions are relevant to the FFmpeg.
Currently, all non-default parameters must be directly provided.
The parameters are pretty self-explanatory, however for specific usage it may be required to read [FFmpeg docs](https://ffmpeg.org/ffmpeg.html).
See the example below, and follow descriptions provided in tool-tips (hints) that appears where mouse pointer is over specific field.

![example](https://user-images.githubusercontent.com/1919742/200425234-2d34066a-3721-4030-8ed2-efca09e02d83.png)

The result (in FFplay):

![result](https://user-images.githubusercontent.com/1919742/200425397-d666e913-7755-4c2a-baf3-c60f885e2857.png)

Note slightly different parameter delimiters than in FFmpeg: here we use notation `name=value`, using coma as a separator, if many parameters are provided.