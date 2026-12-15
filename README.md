| **Project status:** Early release. Portrait layouts currently cover the main menu, set list and song loading screen. The other menus still use the original landscape layout. |
|:--|

<div align="center">

An unofficial iPhone and iPad port of **Guitar Hero III: Legends of Rock** (PC, USA release), with portrait menus, touch controls and a native app shell. It plays from your own game files.

<a href="https://en.wikipedia.org/wiki/Guitar_Hero_III:_Legends_of_Rock">
  <img src="docs/cover.jpg" alt="Guitar Hero III: Legends of Rock cover art" width="260">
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

## Features

- **Native iOS app** built with Theos. A `WKWebView` runs the game full screen with no browser interface.
- **On-device server:** a small C server bound to `127.0.0.1:8777` serves the game page and streams your game files from disk, with range request support for audio and large files.
- **Game folder picker:** choose the folder containing `GH3.exe` and `DATA` once with the native Files picker. It is remembered between launches.
- **Portrait main menu:** the artwork page sits above the menu page, each at full screen width.
- **Portrait set list:** the paper is scaled to the screen width, so song names are large and readable.
- **Portrait loading screen:** artwork, tip, LOADING word and progress bar stacked for a tall screen.
- **Background fill:** unused screen area in portrait is filled with a soft blurred extension of the picture instead of black bars.
- **Tappable helper buttons:** Select, Back, Up/Down, Bonus and Downloads are drawn along the bottom edge, clear of the home indicator. Tap Back to go back; hold it for about 1.6 seconds to reload.
- **Touch controls** for playing, plus the browser edition's gamepad and guitar controller support.
- **Full game feature set from the browser edition:** career, quickplay, practice with section and speed selection, training, multiplayer screens, options, cheats, saved scores and an online menu.
- **Gesture cleanup:** text selection, the magnifier, long-press menus, double-tap zoom and pinch zoom are disabled so they cannot interrupt play.
- **Screen stays awake**, audio plays with the silent switch on, and the status bar and home indicator are hidden.
- **Automated build:** one GitHub Actions run produces an installable IPA on a Linux runner. No Mac is needed.

## Performance

On my iPhone 14 Pro Max (6 GB RAM, about 4 GB free), the game runs very smoothly in my testing. Other devices are untested. Results may vary by device and iOS version.

## Download and install

1. Download `Guitar_Hero_III.ipa` from [Releases](https://github.com/b4ttycre4se/gh3-app/releases).
2. The IPA is unsigned. Sign and install it with your preferred sideloading method. The minimum iOS version is 14.0.
3. Copy your own legally obtained Guitar Hero III (PC, USA) folder to the device, for example into the Files app. It must contain `GH3.exe` and the `DATA` folder.
4. Open the app, tap **Choose game folder**, and select that folder.

If the app says it could not list the game files, choose the folder again and make sure it contains `DATA`.

No game files are included. Do not share or upload game files.

## Known issues and limitations

- Portrait layouts do not yet cover every screen. Difficulty select, options, online, multiplayer and some other menus still use the original landscape layout, scaled to fit with a blurred fill around it.
- In-game, the highway and side buttons are laid out as in the original. There is empty space above the highway in portrait, and moving the side power-up buttons higher is a goal to investigate.
- The online menu depends on the upstream project's servers, which this project does not control.
- Only the PC (USA) release is supported.
- The IPA is unsigned.

These are goals to investigate, not promises about features or dates.

## How it works

The build downloads the browser edition's page, removes all game files from it, and applies patches for the iOS layouts. It then generates the app source, builds it with Theos, and packages the IPA. Each patch logs `patched:` or `WARNING:` in the run summary, so a change upstream that breaks one is visible.

Playing with your own files does not need internet. The online menu does. The app's site configuration still points at the upstream site, which is used as a fallback if the page asks for a file that is in neither the app nor your folder.

## Building

Builds run entirely in GitHub Actions.

1. Fork this repository.
2. Open **Actions**, choose **Build offline web app IPA (Linux)**, then **Run workflow**.
3. Download the `offline-app-ipa` artifact when it finishes.

| Input | Default | Purpose |
|---|---|---|
| `site_url` | upstream page | Page the build starts from |
| `app_name` | `Guitar Hero III` | Name on the home screen |
| `bundle_id` | `com.personal.gh3offline` | Bundle ID (keep it the same when updating) |

## Credits

- **Guitar Hero Browser Edition** by **chrischan** ([youtube.com/@chrischan](https://www.youtube.com/@chrischan)). The game logic, rendering and original interface all come from this work. If you enjoy the game, please support the original author.
- **iOS app, portrait layouts and build workflow** by **b4ttycre4se**.
- [three.js](https://github.com/mrdoob/three.js) (MIT licence), used by the upstream page for optional 3D backgrounds.
- [Theos](https://github.com/theos/theos), the toolchain used to build the app on Linux.

## Reporting issues and contributing

Please include your device, iOS version, the screen you were on, and steps to reproduce a problem. Screenshots are useful. Pull requests and technical feedback are welcome, especially more portrait layouts for the screens listed above. **Do not attach game files.**

## Disclaimer

This is an unofficial fan project and is not affiliated with or endorsed by Activision or the game's other rights holders. Guitar Hero and all related names, music and artwork remain the property of their respective owners. This repository contains no game assets.