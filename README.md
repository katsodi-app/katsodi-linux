<div align="center">

<img src="./.github/assets/logo.svg" alt="Katsodi" width="88" />

# Katsodi for Linux

**Rooms for films, music and conversation on your Linux desktop. The native Linux client of [Katsodi](https://katsodi.watch): C++20 and Qt Quick, Wayland and X11, AppImage and Flatpak.**

[![Release](https://img.shields.io/github/v/release/katsodi-app/katsodi-linux?style=flat-square&label=release&labelColor=0d0d10&color=c6f36b)](https://github.com/katsodi-app/katsodi-linux/releases/latest)
[![Linux](https://img.shields.io/badge/Linux-x86__64%20·%20aarch64-fcc624?style=flat-square&logo=linux&logoColor=white&labelColor=0d0d10)](#requirements)
[![Wayland](https://img.shields.io/badge/Wayland%20·%20X11-supported-ffbc00?style=flat-square&logo=wayland&logoColor=white&labelColor=0d0d10)](#features)
[![Qt](https://img.shields.io/badge/Qt-6.11%20·%20C%2B%2B20-41cd52?style=flat-square&logo=qt&logoColor=white&labelColor=0d0d10)](#tech-stack)
[![Discord](https://img.shields.io/badge/Discord-community-5865f2?style=flat-square&logo=discord&logoColor=white&labelColor=0d0d10)](https://discord.gg/hDpZq49wCU)
[![License](https://img.shields.io/badge/license-AGPL--3.0-534dff?style=flat-square&labelColor=0d0d10)](./LICENSE)

[Download](#download) • [Preview](#preview) • [Features](#features) • [Tech stack](#tech-stack) • [Architecture](#architecture) • [Getting started](#getting-started) • [Packaging](#packaging) • [Status](#status) • [License](#license)

<br/>

<img src="./.github/assets/linux/home.webp" alt="Katsodi Home on Linux (Wayland)" width="100%" />

</div>

---

## Download

> [!WARNING]
> **Beta.** The Linux app is in active development: every download is a beta test. Expect rough edges, and tell us what breaks in [Issues](https://github.com/katsodi-app/katsodi-linux/issues) or on [Discord](https://discord.gg/hDpZq49wCU).

Get the AppImage from **[Releases](https://github.com/katsodi-app/katsodi-linux/releases/latest)** or from the button on [katsodi.watch/overview](https://katsodi.watch/overview), or [build the app from source](#getting-started).

```bash
chmod +x Katsodi-*-x86_64.AppImage
./Katsodi-*-x86_64.AppImage
```

On first start, Settings → About offers **Add to the applications menu** (and registers `katsodi://` links). Once releases are signed, the AppImage updates itself: it downloads the new version, checks its SHA-256 and its OpenPGP signature with the release key built into the app, and swaps the file. Without a release key in the build it only tells you a new version is out.

> [!NOTE]
> Accounts are created on the website. On the sign-in screen, **Create an account** and **Forgot password?** open [katsodi.watch](https://katsodi.watch) in your browser; come back to the app and sign in when you are done. The session is kept in the Secret Service (GNOME Keyring, KWallet, KeePassXC); without one, you stay signed in until the app closes.

> [!IMPORTANT]
> On Ubuntu 24.04 and newer, the Chromium sandbox inside the AppImage needs the AppArmor profile shipped in `share/katsodi/apparmor`. Katsodi never turns the sandbox off silently.

---

## Preview

<div align="center">
<table>
  <tr>
    <td align="center" colspan="2"><img src="./.github/assets/linux/room.webp" alt="A Katsodi room on Linux with the player and the chat" /><br/><sub><b>A room: player, chat and the people in it</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="./.github/assets/linux/rooms.webp" alt="Katsodi Rooms on Linux" /><br/><sub><b>Rooms</b></sub></td>
    <td align="center" width="50%"><img src="./.github/assets/linux/fandoms.webp" alt="Katsodi Fandoms on Linux" /><br/><sub><b>Fandoms</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="./.github/assets/linux/music.webp" alt="Katsodi Music on Linux" /><br/><sub><b>Music</b></sub></td>
    <td align="center" width="50%"><img src="./.github/assets/linux/search.webp" alt="Katsodi search for блич on Linux" /><br/><sub><b>Search</b></sub></td>
  </tr>
</table>
<sub>Screenshots: Ubuntu 26.04, Wayland.</sub><br/>
<sub>The film in the room is <a href="https://peach.blender.org/">Big Buck Bunny</a> © Blender Foundation, CC BY 3.0. The chat in it is sample text.</sub>
</div>

---

## Features

The same app as [Katsodi for Windows](https://github.com/katsodi-app/katsodi-desktop), built from the same code: screens, QML and texts are shared, and the differences between systems sit behind interfaces in `src/platform/`.

- **Embedded player.** Providers play inside the app window through Qt WebEngine; menus and dialogs draw on top of the video.
- **Subscription services.** Each tile says whether it needs Widevine from Google Chrome, or whether the service refuses Linux players.
- **Screen sharing.** On X11, Katsodi lists windows with previews; on Wayland, *Choose what to share…* opens the system picker through `xdg-desktop-portal`.
- **Shared browser.** A separate `katsodi-browser` process renders off screen; members click and type in it as on Windows. It never opens your local network or this computer's addresses.
- **Single instance.** A second launch hands its `katsodi://` link to the open window (with a Wayland activation token).
- **Follows the desktop.** Reduced motion follows the portal, GNOME or KDE setting live; Auto resource mode detects weak machines (memory, cgroup limits, power profile, software rendering).
- Voice, chat, music, fandoms, Discord Rich Presence, five palettes, Russian and English.

---

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | C++20, QML |
| Framework | Qt 6.11.3 (GCC): Quick, Quick Controls 2, Multimedia, Network, SQL, DBus, WebEngine |
| Media | LiveKit C++ SDK 1.13.1, xcb (X11 windows), xdg-desktop-portal ScreenCast (Wayland) |
| Player and browser | Qt WebEngine in-process player, off-screen `katsodi-browser` helper, uBlock Origin Lite |
| System | libsecret (loaded at runtime), `$XDG_RUNTIME_DIR` sockets, PowerProfileMonitor, AppArmor profile |
| Build | CMake 3.27+ presets, Ninja, GCC 13+ or Clang 18+ |
| Packages | AppImage (linuxdeploy, glibc 2.35+), Flatpak (`watch.katsodi.Katsodi`) |
| Tests | Qt Test (`tst_core`, 42 tests on Linux) |

---

## Architecture

```
katsodi-linux/
├── src/
│   ├── platform/              # Linux back ends: Secret Service, system info, Discord sockets, X11 windows
│   ├── browser-helper-linux/  # katsodi-browser: off-screen WebEngine for the shared browser
│   ├── provider-helper/       # Shared player rules (HelperPolicy)
│   ├── media/                 # LiveKit voice and screen engines, player channel
│   ├── infrastructure/        # API client, credential stores, local SQLite library
│   ├── presentation/          # Models and controllers for QML
│   ├── application/           # Session
│   ├── domain/                # Records, search, deep links
│   └── app/                   # main()
├── qml/
│   ├── linux/                 # WebPlayerView and other Linux-only views
│   └── ...                    # Shell, controls, screens, theme (shared with Windows)
├── packaging/
│   ├── linux/                 # .desktop, AppStream metainfo, AppArmor profile, AppImage script
│   └── flatpak/               # watch.katsodi.Katsodi.yml
├── resources/                 # Fonts, icons, stickers, generated strings, palettes, fandoms
├── tests/                     # Qt Test suites
├── tools/                     # native.sh, toolchain installers, WebEngine with codecs
└── CMakePresets.json          # linux-dev, linux-release
```

Installed layout follows the FHS (`bin`, `lib`, `share`). Settings live in `~/.config/Katsodi/`, service sign-ins in `$XDG_DATA_HOME/Katsodi/accounts/`, and temporary player and browser profiles in `$XDG_RUNTIME_DIR` with mode `0700`, removed on exit.

---

## Getting started

### Requirements

- **x86_64** Linux (aarch64 builds too, less tested)
- **GCC** `13+` or **Clang** `18+`, **CMake** `3.27+`, **Ninja**, **Python** `3.10+`
- A desktop session: Wayland (GNOME 46+, KDE Plasma 6) or X11
- Optional at runtime: a Secret Service provider, PipeWire and `xdg-desktop-portal` with a ScreenCast back end

On Ubuntu or Debian, the compilers and the libraries Qt 6 needs:

```bash
sudo apt install build-essential cmake ninja-build python3 python3-venv \
  libgl1-mesa-dev libxkbcommon-dev libxcb-cursor0
```

### Setup

```bash
# Clone
git clone https://github.com/katsodi-app/katsodi-linux.git
cd katsodi-linux

# Pinned Qt and LiveKit (checked by SHA-256) into a toolchain folder
export KATSODI_TOOLCHAIN=~/katsodi-toolchain
python3 tools/install-qt.py "$KATSODI_TOOLCHAIN" --host linux
python3 tools/install-livekit.py "$KATSODI_TOOLCHAIN" --host linux
```

### Running in development

```bash
# Build, test and run the development preset
tools/native.sh build linux-dev
tools/native.sh test linux-dev
tools/native.sh run linux-dev
```

A development build talks to a local API server at `http://127.0.0.1:8787`. Start it from the [website repository](https://github.com/katsodi-app/katsodi-web) with `npm run native:api`, or set `KATSODI_API_ORIGIN` to another loopback origin. Release builds always use `https://katsodi.watch`.

---

## Packaging

```bash
# Install into an FHS prefix
tools/native.sh install linux-release ~/.local

# AppImage: build/appimage/Katsodi-<version>-<arch>.AppImage
python3 tools/install-appimage-tools.py "$KATSODI_TOOLCHAIN"
tools/native.sh appimage linux-release

# Flatpak (flatpak-builder)
tools/native.sh flatpak
```

Release builds that play H.264/AAC need Qt WebEngine built with proprietary codecs: `tools/build-qtwebengine.sh`. The Flatpak manifest explains every permission it asks for.

---

## Status

Katsodi for Linux is in active development. Built and tested on Ubuntu 26.04 (Wayland, x86_64): the app starts and renders, all 42 unit tests pass, `katsodi-browser` loads and controls pages and refuses local addresses, and the installed tree passes `desktop-file-validate` and `appstreamcli validate`.

Not finished yet: sharing sound through PipeWire (the switch is hidden until it works), portal sharing with a restore token, full AppImage and Flatpak release builds, aarch64, and live checks of voice and playback across distributions.

---

## Other platforms

| Platform | Repository | Get it |
| --- | --- | --- |
| Web | [katsodi-app/katsodi-web](https://github.com/katsodi-app/katsodi-web) | [katsodi.watch](https://katsodi.watch) |
| Windows | [katsodi-app/katsodi-desktop](https://github.com/katsodi-app/katsodi-desktop) | [Katsodi-Setup.exe](https://github.com/katsodi-app/katsodi-desktop/releases/latest) |
| Linux | this repository | [AppImage](https://github.com/katsodi-app/katsodi-linux/releases/latest) (beta) |
| Android | [katsodi-app/katsodi-mobile-android](https://github.com/katsodi-app/katsodi-mobile-android) | [Katsodi.apk](https://github.com/katsodi-app/katsodi-mobile-android/releases/latest) (beta) |

There is no iOS version yet.

---

## Contributing

Ideas, bug reports and pull requests are welcome in [Issues](https://github.com/katsodi-app/katsodi-linux/issues); see [CONTRIBUTING.md](./CONTRIBUTING.md), and report security problems privately as [SECURITY.md](./SECURITY.md) describes. Settings → About → **Copy details** gives the session type, package type and versions a bug report needs. Join the community on [Discord](https://discord.gg/hDpZq49wCU).

---

## License

**The code is released under the [GNU AGPL-3.0](./LICENSE) with the additional terms in [NOTICE](./NOTICE):** keep the author attribution "Based on Katsodi by Veracept" in the interface and the sources, mark a modified version as different from the original, and do not use the Katsodi name or logo. A modified version you distribute or run for others must be open under the same licence.

- **Covered:** the C++ and QML sources, shaders, packaging, build scripts and tests.
- **Not covered:** fandom posters and other images, and the fonts in `resources/fonts` (SIL Open Font License). Third-party components are listed in `resources/licenses/THIRD-PARTY-NOTICES.txt`; image sources are on [katsodi.watch/credits](https://katsodi.watch/credits).

<!-- Katsodi monorepo: desktop/, published as katsodi-linux. Obsidian vault index: [[docs/Home]] -->
