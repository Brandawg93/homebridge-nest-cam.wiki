In order to use the below FFmpeg encoders, you must specify your custom FFmpeg path in the `pathToFfmpeg` config option, otherwise, the built-in [ffmpeg-for-homebridge](https://github.com/homebridge/ffmpeg-for-homebridge#readme) will be used.

You can view the list of available FFmpeg h264 encoders via `ffmpeg -codecs | grep 264`.

| Encoder           | OS                | Use Case                                    |
|-------------------|-------------------|---------------------------------------------|
| h264_amf          | Windows           | Used to access AMD GPU                      |
| h264_nvenc        | Windows and Linux | Used to access [NVIDIA GPU](https://developer.nvidia.com/ffmpeg)                   |
| h264_omx          | Raspbian          | Used to access Raspberry Pi GPU             |
| h264_qsv          | Windows and Linux | Use [Intel Quick Sync Video](https://trac.ffmpeg.org/wiki/Hardware/QuickSync)                  |
| h264_v4l2m2m      | Linux             | Use [V4L2](https://en.wikipedia.org/wiki/Video4Linux) API to access hardware             |
| h264_vaapi        | Linux             | Use [VAAPI](https://en.wikipedia.org/wiki/Video_Acceleration_API) to access hardware                |
| h264_videotoolbox | Mac OS            | Use [Video Toolbox](videotoolbox) API to acces Mac hardware |
