<p align="center">
  <img src="Assets/icon.png" width="128" alt="Owl's app icon">
</p>

<h1 align="center">Owl</h1>

<p align="center">
  A free, native Mac video player for the folders of videos you already have.
</p>

<p align="center">
  <a href="https://github.com/limboy/owl/releases/latest"><b>Download for macOS</b></a><br>
  Requires macOS 26 and Apple silicon
</p>

![A season of a series in Owl's library, with artwork, episode titles, and watched marks](Assets/screenshots/screenshot1.jpg)

## Why Owl

QuickTime can't open many of the video files people actually have, such as MKV.
Players that can usually leave you to find the next episode in Finder. Media
servers solve that, but you have to set one up and keep it running.

Owl sits in between. Point it at a folder and you get a library: artwork, proper
episode titles, what you've watched, and where you stopped. There is no server,
account, or import step, and your files stay where they are.

- **It plays nearly anything.** MKV, MP4, MOV, AVI, WebM, and more, with hardware
  decoding. Owl is built on [mpv](https://mpv.io), which is included, so there
  is nothing else to install.
- **It keeps your place.** Every video resumes where you left off, and the next
  one in the folder starts when it ends.
- **It makes Finder better too.** Press Space on an MKV or WebM file to play it,
  and see real thumbnails instead of blank icons.
- **It takes subtitles seriously.** Show two languages at once. Owl finds
  subtitle files even when they're named for a different release, and remembers
  the track and timing you chose for each video.
- **It feels like a Mac app.** It's written in SwiftUI, with Liquid Glass controls
  that get out of the way, media key support, and Live Text for copying or
  translating words in a paused frame.

![Owl's player, with a preview of the frame under the pointer on the timeline](Assets/screenshots/screenshot2.jpg)

You also get timeline previews, chapters, full-size screenshots, playback from
0.5× to 2×, and a pin to keep the player above other windows.

## Get started

1. Download the DMG from the [latest release](https://github.com/limboy/owl/releases/latest)
   and drag Owl to Applications. It's signed and notarized, and updates itself.
2. Open Owl and add a folder of videos, or open a single video on its own.

Opening Owl once also turns on the Finder previews. If they don't appear, enable
**Owl Preview** and **Owl Thumbnail** in System Settings → General → Login Items
& Extensions → Quick Look.

## Good to know

- **Privacy:** Owl has no analytics. To fetch titles and artwork, it sends the
  titles it reads from your file names to
  [The Movie Database](https://www.themoviedb.org). Turn off **Sync Metadata** in
  the library's Options menu to stop that. The only other thing it goes online
  for is updates.
- **HDR:** HDR videos play, but are converted to standard dynamic range.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Space` | Play or pause |
| `←` / `→` | Skip back / forward 10 seconds |
| `↑` / `↓` | Volume up / down |
| `Page Up` / `Page Down` | Previous / next chapter |
| `J` | Next subtitle track, then off |
| `Z` / `⇧Z` | Show subtitles earlier / later |
| `S` | Take a screenshot |
| `O` | Show the current position |
| `⌃⌘F` | Toggle full screen |

## Build from source

You need Xcode 26 and [Homebrew](https://brew.sh).

```sh
brew install xcodegen mpv ffmpeg
xcodegen generate
./scripts/bundle-mpv-deps.sh   # gathers mpv and ffmpeg to include in the app
xcodebuild -project Owl.xcodeproj -scheme Owl -configuration Release \
  -destination 'platform=macOS,arch=arm64' -derivedDataPath build build
```

The app is saved to `build/Build/Products/Release/Owl.app`. Titles and artwork
need your own TMDB API key; [`.env.example`](.env.example) explains how to add
one, along with the credentials `scripts/release.sh` needs to publish a release.

Found a bug or missing something? [Open an issue](https://github.com/limboy/owl/issues).
See the [changelog](CHANGELOG.md) for what's new.

## License

[GPLv3](LICENSE). Owl includes GPL-licensed builds of mpv and FFmpeg.
