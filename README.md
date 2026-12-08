# Simple-Youtube-LoFi-radio-streamer-py

A 24/7 YouTube live stream from a folder of music. Each track is rendered into
a spectrum-visualizer video, and the videos are streamed over RTMP in a
reshuffled loop. Runs unattended in Docker.

[![Example stream recording](https://img.youtube.com/vi/PbPL1uChWfQ/maxresdefault.jpg)](https://youtu.be/PbPL1uChWfQ)

## Architecture

Two processes started by `run.sh`:

| Process | Role |
| --- | --- |
| `video_master.py` | Watches `resource/music_files/`, renders each new MP3 into a 1080p video with the FFT visualizer from [Magic-FFT-audio-visualizer-py](https://github.com/nordost8/Magic-FFT-audio-visualizer-py), writes it to `resource/ready_videos/`. |
| `translation_master.py` | Picks ready videos in a shuffled cycle, groups several into one segment, and pushes them to YouTube over RTMP with ffmpeg (VidGear `WriteGear`). After the last video the order is reshuffled. |

Rendering and streaming are decoupled through the `ready_videos` folder, so new
tracks can be added while the stream is live.

## Run with Docker

```bash
docker build -t radio .
docker run -d \
  -v "$PWD/resource/music_files:/app/Simple-Youtube-LoFi-radio-streamer-py/resource/music_files" \
  -v "$PWD/resource/ready_videos:/app/Simple-Youtube-LoFi-radio-streamer-py/resource/ready_videos" \
  -e YOUTUBE_STREAM_KEY=... \
  -e VIDEO_GROUPED=5 \
  radio
```

## Configuration

| Variable | Default | Meaning |
| --- | --- | --- |
| `YOUTUBE_STREAM_KEY` | required | Stream key from YouTube Studio |
| `VIDEO_GROUPED` | `5` | Videos joined into one RTMP segment (use 1 for a single long video) |
| `FFMPEG_THREADS_COUNT` | `2` | ffmpeg encoder threads |

If you already have 1080p MP4 files, put them into `resource/ready_videos/`
and skip the renderer.

## Requirements

Python 3.9+, ffmpeg. Tested on Linux.
