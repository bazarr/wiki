# Whisper Provider Setup

Bazarr's Whisper provider generates subtitles from a file's own audio when no provider has them. Bazarr extracts the audio and sends it to a speech-recognition server running [OpenAI Whisper](https://github.com/openai/whisper) models, which sends back a finished subtitle.

Any server that speaks the [whisper-asr-webservice](https://github.com/ahmetoner/whisper-asr-webservice) API (an `/asr` and a `/detect-language` endpoint) works. This page uses [Subgen](https://github.com/McCloudS/subgen) for its setup examples; see [Compatible servers](#compatible-servers) for the others.

Note: Whisper can **transcribe** many languages, but it can only **translate** into English. It cannot translate into other languages.

The provider works best when Bazarr knows the audio language ahead of time. Turn on **Deep analyze media file to get audio tracks language** for the best results.

## Scores

The minimum score must be lowered if you want Whisper subtitles to be "downloaded" automatically, because they have a fixed score: 220/360 (~61%) for episodes and 60/180 (~33%) for movies.

These scores are fixed because Whisper always matches only `series` + `season` + `episode` for episodes and `title` for movies (see the `get_matches` method in [whisperai.py](https://github.com/morpheus65535/bazarr/blob/master/custom_libs/subliminal_patch/providers/whisperai.py)), against the point values defined in [score.py](https://github.com/morpheus65535/bazarr/blob/master/custom_libs/subliminal_patch/score.py). The score may be 1 higher (221/360 or 61/180) if your language profile's hearing impaired preference matches the subtitle.

## Compatible servers

| Server | Hardware | Translate to English | Subtitle output |
| --- | --- | --- | --- |
| [Subgen](https://github.com/McCloudS/subgen) | NVIDIA, Intel/AMD GPUs (Vulkan), CPU | Yes | Wraps and paces lines, filters text invented over music and silence |
| [wavo](https://github.com/vladkens/wavo) | Intel/AMD GPUs (Vulkan), CPU | No | See its README |
| [whisper-asr-webservice](https://github.com/ahmetoner/whisper-asr-webservice) | NVIDIA, CPU | Yes | Whisper's segments as they come |

### wavo

[wavo](https://github.com/vladkens/wavo) speaks the same API. It runs Parakeet and Whisper models on Intel and AMD GPUs through Vulkan, or on the CPU, so it fits mini PCs and NAS boxes without an NVIDIA card. It only transcribes: keep the audio's own language in your language profile, as translation to English is not supported. See [its setup for Bazarr](https://github.com/vladkens/wavo#-subtitles-with-bazarr).

### whisper-asr-webservice

[whisper-asr-webservice](https://github.com/ahmetoner/whisper-asr-webservice) is the server this API comes from. It runs `openai_whisper` or `faster_whisper` on NVIDIA GPUs or the CPU.

## Subgen setup

[Subgen](https://github.com/McCloudS/subgen) runs Whisper through [whisper.cpp](https://github.com/ggml-org/whisper.cpp). See the [Subgen README](https://github.com/McCloudS/subgen/blob/main/README.md) for every setting. The minimum for Bazarr is below.

### Choosing an image

| Image | Hardware | Pass the GPU with |
| --- | --- | --- |
| `mccloud/subgen:latest` (also `:cuda`) | NVIDIA, GTX 10xx / Pascal and newer | `--gpus all` |
| `mccloud/subgen:vulkan` | Intel iGPU/Arc, AMD GPUs and APUs | `--device /dev/dri` |
| `mccloud/subgen:cpu` | No GPU | |
| `mccloud/subgen:jetson` | NVIDIA Jetson Orin / Thor | see the Subgen README |

### Choosing a model

Larger models are more accurate but slower. Set `WHISPER_MODEL`:

* `large-v3-turbo` is the best balance on a GPU. Its quantized version `large-v3-turbo-q5_0` needs about 1 GB of video memory.
* `large-v3-turbo` can't translate. If you translate to English (`TRANSCRIBE_OR_TRANSLATE=translate`), use `large-v3` (or `large-v3-q5_0`).
* On a CPU, `medium` (the default) or smaller is more practical.

The model downloads on first start to `/subgen/models`, so map that folder to keep it between updates. See [Choosing a model](https://github.com/McCloudS/subgen#-choosing-a-model) in the Subgen README for the full list.

### Docker Compose

Subgen doesn't need your media folders for Bazarr: Bazarr sends the audio over HTTP.

#### NVIDIA

```yaml
services:
    subgen:
        image: mccloud/subgen:latest
        container_name: subgen
        ports:
            - 9000:9000
        volumes:
            - /path/to/subgen/models:/subgen/models
        environment:
            WHISPER_MODEL: large-v3-turbo-q5_0
            CONCURRENT_TRANSCRIPTIONS: 1
            TRANSCRIBE_OR_TRANSLATE: transcribe
        deploy:
            resources:
                reservations:
                    devices: [{driver: nvidia, count: 1, capabilities: [gpu]}]
        restart: unless-stopped
```

#### Intel or AMD GPU

```yaml
services:
    subgen:
        image: mccloud/subgen:vulkan
        container_name: subgen
        ports:
            - 9000:9000
        volumes:
            - /path/to/subgen/models:/subgen/models
        devices:
            - /dev/dri:/dev/dri
        environment:
            WHISPER_MODEL: large-v3-turbo-q5_0
            CONCURRENT_TRANSCRIPTIONS: 1
            TRANSCRIBE_OR_TRANSLATE: transcribe
        restart: unless-stopped
```

#### CPU

```yaml
services:
    subgen:
        image: mccloud/subgen:cpu
        container_name: subgen
        ports:
            - 9000:9000
        volumes:
            - /path/to/subgen/models:/subgen/models
        environment:
            WHISPER_MODEL: medium
            CONCURRENT_TRANSCRIPTIONS: 1
            TRANSCRIBE_OR_TRANSLATE: transcribe
        restart: unless-stopped
```

### Docker on Windows

You can run Subgen on a Windows PC, which is useful if that's where your GPU is. Follow [Docker's WSL instructions](https://docs.docker.com/desktop/wsl/).

### Optional: fix early subtitles on files with an audio offset

Some files (often Amazon WEB-DLs) have audio that starts a few seconds after the video, which makes Whisper's subtitles early by that amount. Subgen corrects this if it can read the video file: mount your media into Subgen at the same paths Bazarr uses, and turn on **Pass video filename to Whisper** in Bazarr's Whisper provider settings.

## Bazarr Configuration

In **Settings > Providers**, add **Whisper** and set:

* **Whisper ASR Docker Endpoint:** the address of your Whisper server, for example `http://192.168.1.10:9000`. Use the server's IP or container name, not `127.0.0.1`, if Bazarr runs in its own container. The endpoint must include `http://` (or `https://` for a server behind a reverse proxy).
* **Transcription/translation timeout in seconds:** raise it if long movies or episodes time out (CPU servers especially).

![img.png](images/whisper_config.png)

Whisper subtitles are already timed from the audio. If you use Bazarr's automatic audio synchronization, exclude the `whisperai` provider from it, or the sync can make them worse.

## Troubleshooting

### Language detection

When Bazarr doesn't know the language of the audio, Whisper must guess from a short clip. Use media with the audio language tagged in the file, and turn on the deep analyze option. Subgen listens past the first 90 seconds by default (`DETECT_LANGUAGE_OFFSET`), so opening themes don't throw the guess off.

### Getting help

* Enable debug logging in Bazarr, and set `DEBUG=True` in Subgen.
* For Subgen problems, open an issue on [Subgen's GitHub](https://github.com/McCloudS/subgen/issues) with both logs.
* For Bazarr problems, post your logs and a description in the #whisper channel on the Bazarr Discord.
