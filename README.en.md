# Download Media Converter

[Documentația completă în română](README.md)

A free, portable Windows app that downloads, converts, searches, plays and records audio and video. It was built from the start for the NVDA and JAWS screen readers and works entirely from the keyboard, and it is just as comfortable with the mouse.

**Download:** [latest release](https://github.com/DanielTataru626/download-media-converter/releases/latest), file `DownloadMediaConverter-portabil.zip`. **License:** MIT. **Requires:** Windows 10 or 11.

This page is a summary. The full documentation is in [Romanian](README.md).

## Getting started

1. Unzip the archive into a folder you can write to and run `Download Media Converter.exe`. There is nothing to install.
2. If Windows shows "Windows protected your PC", choose "More info", then "Run anyway". The program is not digitally signed.
3. On first start, the program asks permission to download its components (yt-dlp, FFmpeg and Deno, about 150 MB), only from their official sources, checked with SHA-256.

## What it does

- **Downloads** from YouTube and more than 1,700 other sites through yt-dlp: MP3, M4A, FLAC, WAV, MP4, MKV and others, at the resolution you choose, including whole playlists.
- **Converts** local files, including old DVD files (VOB), with presets for phones and consoles.
- **Joins** several files into one.
- **Searches** YouTube, YouTube Music, SoundCloud, Dailymotion, PeerTube and Internet Archive.
- **Plays** clips with picture inside the program. Albums and playlists play in order.
- **Translates** subtitles, or text in the picture, into the program language while a clip plays (O key). Text recognition uses the languages installed in Windows.
- **Records** audio and video for personal use, only from TVR Plus, TRM and Radio România.
- **Updates itself** after a Yes / No question. It checks at every start, unless you turn this off in Settings.

### Romanian-language platforms

| Platform | What it offers | Account | Download |
|---|---|---|---|
| eteatru.ro | radio theatre | no | yes |
| TVR Plus | Romanian public television: live channels and shows | free account required | no |
| TRM | public broadcaster of Moldova: live TV, live radio and shows | no | no |
| Radio România | 31 live stations, schedules and shows | no | only episodes the site itself offers for download |

Some shows may be unavailable outside Romania or Moldova.

## Languages

The interface is available in 20 languages: Bulgarian, Croatian, Czech, Dutch, English, Estonian, French, German, Greek, Hungarian, Italian, Polish, Portuguese, Romanian, Russian, Serbian (Latin script), Slovak, Spanish, Turkish and Ukrainian.

On first start the program follows your Windows language and falls back to English. To change it, press Ctrl+comma and open the **Change language** tab. The translations have not been reviewed by native speakers yet; corrections are welcome in [Issues](https://github.com/DanielTataru626/download-media-converter/issues). Titles and schedules from the platforms, and the program log, stay in their original language.

You can correct a translation without rebuilding: put a file such as `fr.ini` in `date\limbi\`, with only the lines you want to change. The format is described in the [Romanian documentation](README.md#limba-programului).

## Main keys

| Key | Action |
|---|---|
| F1 | full list of keys |
| Alt or F10 | menu |
| Ctrl+Tab | next page: Download, Search, Convert |
| Ctrl+Shift+V | paste addresses from the clipboard |
| F5 / Shift+F5 | start / stop the download |
| F6 / Shift+F6 | start / stop the conversion |
| Enter on a result | actions menu, with Play already selected |
| Ctrl+comma | Settings |
| Ctrl+U | check and update the components |

While a clip plays: Space pauses, Left / Right seek 5 seconds (with Ctrl, one minute), Up / Down change the volume, P / N go to the previous / next clip, T tells the time, R repeats, F switches full screen and Escape closes.

## Privacy

The program has no ads and collects no data. It contacts the services you use and, at every start, reads the public catalogues of eteatru.ro, TVR Plus, TRM and Radio România and checks for updates on GitHub and the official component sources. After you download an album, the artist and album name are sent to Deezer and, if needed, to iTunes and MusicBrainz, to find the official track order. The O key sends the subtitle text, or the text recognized in the picture, to Google Translate. Settings stay in the `date` folder next to the program. The TVR Plus sign-in is stored there encrypted, so do not share that folder.

## Building from source

Run `powershell -ExecutionPolicy Bypass -File build.ps1`. It uses the C# compiler included in Windows (.NET Framework 4.8), so Visual Studio is not needed.

## Platforms and content rights

Download Media Converter is an independent program. It is not affiliated with, endorsed or sponsored by any of the platforms it can access; their names are used only to identify the source and belong to their owners. It does not host or redistribute content and does not circumvent copy protection (DRM).

Rights to the content belong to their holders. Download and record only for personal use and only what the law in your country and the terms of each site allow. You are responsible for how you use the program. If you represent a platform and have a request about it, please open an [issue](https://github.com/DanielTataru626/download-media-converter/issues).

## Author and license

Made by Daniel Tataru with the help of Claude, an AI assistant developed by Anthropic. Provided free of charge, as is, without warranty, under the [MIT license](LICENSE).

- **Harp sounds:** made from notes in [VSCO 2 Community Edition](https://github.com/sgossner/VSCO-2-CE) by Versilian Studios, CC0 1.0.
- **Music box sounds:** made from ["Music box notes"](https://commons.wikimedia.org/wiki/File:Music_box_notes_1.ogg) by Luisalvaz (Wikimedia Commons), cut, combined and adjusted in volume. These two sounds are under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), not MIT.
- **Components downloaded on first start** have their own licenses: [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense), [FFmpeg](https://ffmpeg.org) from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) (GPL v3) and [Deno](https://github.com/denoland/deno) (MIT).
