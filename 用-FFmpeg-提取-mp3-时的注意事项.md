用 FFmpeg 转换音频格式时，需要注意这一条日志，这条日志表示输出的时长和输入的时长可能会不一致。
```
Estimating duration from bitrate, this may be inaccurate
```
还有直接使用这一条命令提取 mp3
```shell
ffmpeg -i input.mp4 output.mp3
```
MP3 的时长可能和 MP4 的时长不一致。