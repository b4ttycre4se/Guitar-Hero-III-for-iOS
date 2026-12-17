| **Project status:** Guitar Hero III for iOS is an early public release. It has been developed and tested on an iPhone 14 Pro Max; other devices have not been tested yet. |
|:--|

<div align="center">

An unofficial iPhone and iPad port of **Guitar Hero III: Legends of Rock** (PC, USA release), with portrait menus, touch controls and a native app shell. It plays from your own game files.

<a href="https://en.wikipedia.org/wiki/Guitar_Hero_III:_Legends_of_Rock">
  <img src="https://upload.wikimedia.org/wikipedia/en/9/93/Guitar-hero-iii-cover-image.jpg" alt="Guitar Hero III: Legends of Rock cover art" width="260">
</a>

[![Latest release](https://img.shields.io/github/v/release/b4ttycre4se/gh3-app?label=release&color=brightgreen)](https://github.com/b4ttycre4se/gh3-app/releases/latest)
[![iOS 14+](https://img.shields.io/badge/platform-iOS%2014%2B%20(arm64)-000000?logo=apple&logoColor=white)](https://github.com/b4ttycre4se/gh3-app/releases)
[![Built with Theos](https://img.shields.io/badge/built%20with-Theos-orange)](https://github.com/theos/theos)
[![Open issues](https://img.shields.io/github/issues/b4ttycre4se/gh3-app?label=issues)](https://github.com/b4ttycre4se/gh3-app/issues)
[![Pull requests](https://img.shields.io/github/issues-pr/b4ttycre4se/gh3-app?label=pull%20requests)](https://github.com/b4ttycre4se/gh3-app/pulls)

[Download latest release](https://github.com/b4ttycre4se/gh3-app/releases/latest) · [Report an issue](https://github.com/b4ttycre4se/gh3-app/issues) · [Contribute](https://github.com/b4ttycre4se/gh3-app/pulls)

</div>

---

## About

**Guitar Hero III for iOS** is an unofficial iPhone and iPad app that runs *Guitar Hero III: Legends of Rock* from your own copy of the PC (USA) release. The game itself is the community-made **Guitar Hero Browser Edition** by chrischan (see Credits). This project adds the iOS app around it: a native shell, a game folder picker, portrait layouts for the menus, and an automated build that produces the IPA.

The app is about 1.7 MB. No game files are included. You supply the `DATA` folder from your own copy.

## What's new in 1.0.1

- **Star Power button:** a round STAR POWER button now appears at the bottom left while a song is playing.
- **Two-finger chords:** the second finger of a chord is no longer counted as an extra strum.
- **Song previews:** previews now play for every song as you scroll the set list, not only the first one.
- **Default venue:** the venue now defaults to matching the song instead of none. This is applied once, and you can still change it in Options.
- **Clearer setup screen:** it now asks for the folder that contains `DATA` and says that `GH3.exe` is not needed.
- **Portrait loading screen:** the LOADING word is no longer cut in half.
- **Portrait main menu:** a soft shadow now covers the join between the two pages, and the web version's build stamp is hidden.
- **Multi-touch:** the app now explicitly allows several fingers at once on the game view.

## Features

- **Native iOS app** built with Theos. A `WKWebView` runs the game full screen with no browser interface.
- **On-device server:** a small C server bound to `127.0.0.1:8777` serves the game page and streams your game files from disk, with range request support for audio and large files.
- **Game folder picker:** choose the folder that contains `DATA` once with the native Files picker (in your game files it sits next to `GH3.exe`, which is not needed). It is remembered between launches.
- **Portrait menus:** the menus are laid out for a tall screen instead of a small letterboxed landscape picture.
  - **Main menu:** the artwork page sits above the menu page, each at full screen width.
  - **Set list:** the paper is scaled to the screen width, so song names are large and readable.
  - **Other menus** (difficulty, options, training and practice, multiplayer, online, end-of-song screens): each is split into pages stacked top and bottom, drawn as torn-paper cards on the game's own poster wall. Pop-ups such as the pause menu and warnings are centred.
  - **Loading screen:** artwork, tip, LOADING word and progress bar stacked for a tall screen.
  - In landscape, the unused side areas are filled with a mirrored extension of the picture instead of black bars.
- **Touch controls:** tap a lane to fret and strum it, use two or more fingers for chords, and tap the **STAR POWER** button to deploy Star Power.
- **Tappable helper buttons:** Select, Back, Up/Down, Bonus and Downloads are drawn along the bottom.
