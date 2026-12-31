# Pawprint Converter

**English** | [한국어](README.ko.md) | [日本語](README.ja.md)

A free Windows app for converting, compressing, and trimming video, images, and audio. Need a GIF under 5 MB? Set the limit and Pawprint works out the resolution and frame rate for you.

- Free for personal and commercial use
- No watermarks, no ads, no account
- Runs offline. Your files never leave your PC

![Start screen](docs/images/home.png)

I built this after exporting the same GIF over and over to get it under an upload limit. Then I kept adding the things I used to visit sketchy converter sites for.

> **Heads up:** the UI is only available in Korean for now. After installing, look for **요랑이 컨버터** in the Start menu.

## Download

| | |
|---|---|
| [**PawprintConverter_setup.exe**](../../releases/latest/download/PawprintConverter_setup.exe) | Installer, 69 MB |
| [**PawprintConverter_portable.zip**](../../releases/latest/download/PawprintConverter_portable.zip) | Portable, 99 MB. Unzip and run `요랑이컨버터.exe` |

Requires 64-bit Windows 10 (1809+) or Windows 11. Only tested on Windows 11 so far.

The binaries are unsigned, so SmartScreen will probably warn you on first run. Click **More info** > **Run anyway**. SHA-256 hashes are on the [release page](../../releases/latest).

## Things that bugged me about other converters

- Convert a batch of photos and they lose the date they were taken, so your album ends up out of order. Pawprint keeps the date. It strips the GPS location, though, unless you tell it not to.
- Phone videos have a variable frame rate, which is why the audio drifts once you drop them into an editor. Pawprint re-encodes them with a constant one.
- iPhone HDR clips turn gray and washed out. They're tone-mapped here, so the color holds up on a regular screen.
- You compress a file and it gets *bigger*. That can still happen with footage that's already tightly compressed, but at least you'll get a warning before you save.

## Features

### GIF size limits

Drag the divider to compare the GIF with the original before you export. Once it's saved, Pawprint also makes WebP and MP4 versions so you can see how the sizes compare and grab whichever one you like.

![Video to GIF](docs/images/gif.png)

### Vertical video

Convert a landscape clip to 9:16 for Reels, Shorts, or TikTok. Blur the background, add black bars, or crop and drag to reframe.

The preview shows where the like button and caption appear so you can keep faces and text visible.

![Vertical video](docs/images/vertical.png)

### Trim by frame

Zoom in on the timeline and step through it one frame at a time, or type in the start and end if you already know them. Audio works the same way, with a waveform to go by. If you keep the original format, MP3, M4A, and Opus files are cut without re-encoding, so it only takes a moment and the quality stays the same.

![Audio trimming](docs/images/audio.png)

### Shrink without converting

Make a file smaller and keep its format, whether it's video, audio, or an image. If you're sending a video somewhere, pick the Discord (10 MB), email (20 MB), or KakaoTalk (300 MB) preset and it'll fit. Long videos are encoded on your GPU when that's faster.

### Images

Change the quality and see what it does to the picture right away, then apply it to a whole folder at once. It saves JPG, PNG, WebP, and AVIF, and it opens the HEIC photos iPhones take.

![Image compression](docs/images/image.png)

### PDF

Save PDF pages as images, or combine photos into one PDF. JPGs go in without being recompressed whenever possible. For anything else, you'll want a real PDF editor.

### Other features

- Convert between MP4, MOV, MKV, WebM, and AVI
- Convert between MP3, M4A, WAV, FLAC, and OGG, or pull the audio out of a video
- Make a GIF from multiple images
- Save the current frame as a PNG
- Convert from the right-click menu in Explorer

## Bugs and feature requests

[Open an issue](../../issues). For bugs, include your Windows version and steps to reproduce. Issues are public, so please don't attach personal files.

This is a one-person project, so I can't always reply right away.

## License

Freeware. You can use it anywhere, including at work, and share the original files. You can't sell it or redistribute modified versions. The source isn't public. [Details](LICENSE.txt).

Pawprint runs [FFmpeg](https://ffmpeg.org) (GPL 3.0) as a separate program to convert files. It also uses [PySide6](https://doc.qt.io/qtforpython-6/) (LGPL 3.0), [Pillow](https://python-pillow.org), [libheif](https://github.com/strukturag/libheif), [PDFium](https://pdfium.googlesource.com/pdfium/), and [Pretendard](https://github.com/orioncactus/pretendard).
