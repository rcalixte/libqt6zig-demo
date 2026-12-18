###

<div align="center">
<img alt="libqt6zig-demo" src="assets/libqt6zig-demo.png" height="128px;" />

[![MIT License](https://img.shields.io/badge/License-MIT-blue)](https://github.com/rcalixte/libqt6zig-demo/blob/master/LICENSE)
[![Static Badge](https://img.shields.io/badge/v0.17%20(stable)-fdc009?logo=zig&logoColor=f7a41d&label=Zig)](https://ziglang.org/download/)

[![Builds](https://github.com/rcalixte/libqt6zig-demo/actions/workflows/builds.yml/badge.svg?branch=master)](https://github.com/rcalixte/libqt6zig-demo/actions/workflows/builds.yml)
</div>

---

Demo application using the [MIT-licensed Qt 6 bindings for Zig](https://github.com/rcalixte/libqt6zig)

This demo application can be thought of as a simpler instructive template for using the main library than the [Widget-based examples](https://github.com/rcalixte/libqt6zig-examples) or the [QML-based examples](https://github.com/rcalixte/libqt6zig-examples-qml). Please try out the demo application and start a [discussion](https://github.com/rcalixte/libqt6zig/discussions) if you have any questions or issues relevant to this demo application.

---

### TABLE OF CONTENTS

- [License](#license)
- [Building](#building)
  - [FreeBSD (native)](#freebsd-native)
  - [Linux (native)](#linux-native)
    - [Debian-based distributions](#debian-based-distributions)
    - [Fedora-based distributions](#fedora-based-distributions)
    - [Arch-based distributions](#arch-based-distributions)
    - [openSUSE-based distributions](#opensuse-based-distributions)
    - [Flatpak](#flatpak)
  - [macOS (native)](#macos-native)
  - [Windows (native)](#windows-native)
- [Screenshots](#screenshots)
- [FAQ](#faq)
  - [Q1. How long does it take to compile the demo application?](#q1-how-long-does-it-take-to-compile-the-demo-application)
  - [Q2. What build modes are supported by the demo application?](#q2-what-build-modes-are-supported-by-the-demo-application)
- [Special Thanks](#special-thanks)

License
-------

The demo application within `libqt6zig-demo` is licensed under the MIT license.

Building
--------

---

### FreeBSD (native)

```bash
sudo pkg install qt6-base
```

> [!NOTE]
> The `zig` package will need to be downloaded and installed separately if the latest stable version is not available in the default repositories.

---

### Linux (native)

#### Debian-based distributions

```bash
sudo apt install gcc libstdc++-14-dev qt6-base-dev
```

> [!NOTE]
> The `zig` package must be downloaded and installed separately.

#### Fedora-based distributions

```bash
sudo dnf install gcc libstdc++-devel qt6-qtbase-devel
```

> [!NOTE]
> The `zig` package will need to be downloaded and installed separately if the latest stable version is not available in the default repositories.

#### Arch-based distributions

```bash
sudo pacman -S gcc qt6-base
```

> [!NOTE]
> The `zig` package will need to be downloaded and installed separately if the latest stable version is not available in the default repositories.

#### openSUSE-based distributions

```bash
sudo zypper install qt6-base-devel
```

> [!NOTE]
> The `zig` package will need to be downloaded and installed separately as the version in the default repositories is too unstable for usage.

#### Flatpak

These instructions assume that you have already installed and configured the Flatpak package manager with [Flathub](https://flathub.org/setup) and installed the `flatpak-builder` command-line tool.

```bash
flatpak-builder --user --install --force-clean --install-deps-from=flathub zig-out/flatpak-build io.github.rcalixte.libqt6zig-demo.yml
flatpak run --user --device=dri --filesystem=home --share=ipc --socket=session-bus --socket=fallback-x11 --socket=wayland io.github.rcalixte.libqt6zig-demo
```

These commands do not require any of the additional steps described below.

---

### macOS (native)

To install the Qt 6 dependency using [Homebrew](https://brew.sh/):

```bash
brew install qt6
```

If using this installation method, no further steps are required.

> [!IMPORTANT]
> In recent versions of Qt 6, auxiliary symlinks are not created at the time of installation and must be created manually for each framework if `pkgconf` is not available and configured correctly. This can be done with commands similar to the following commands but for the appropriate framework:
>
> ```bash
> ln -s /opt/homebrew/lib/QtCore.framework/Headers /opt/homebrew/include/QtCore
> ln -s /opt/homebrew/lib/QtGui.framework/Headers /opt/homebrew/include/QtGui
> ln -s /opt/homebrew/lib/QtWidgets.framework/Headers /opt/homebrew/include/QtWidgets
> ```

The official Qt installer is supported but will require manually creating the symlinks as above and using the `extra-paths` option described below, using the root of the include directory as the path value.

> [!NOTE]
> The `zig` package will need to be downloaded and installed separately if the latest stable version is not available via Homebrew.

---

### Windows (native)

For Windows, use the official Qt installer and install a Qt version built with LLVM-MinGW.

> [!NOTE]
> The `zig` package will need to be downloaded and installed separately.

---

Once the required packages are installed, the demo application can be built from the root of the repository:

```bash
zig build
```

To build and run the demo application:

```bash
zig build run
```

In the event that another system library path is needed, e.g. a different Qt installation path, the `extra-paths` option supports this use case:

```bash
zig build -Dextra-paths="C:/Qt/6/llvm-mingw_64"
```

or

```bash
zig build -Dextra-paths="/opt/qt6" -Dextra-paths="/opt/lib/qt6"
```

For Windows hosts, there is an additional option to specify the Qt installation directory. This is only required if passing in an alternate extra library path meant to override the default Qt library path:

```bash
zig build -Dextra-paths="C:/Qt/6/llvm-mingw_64" -DQTDIR="C:/Qt/6/llvm-mingw_64"
```

The demo application can be installed to the system in a non-default location by adding the `--prefix-exe-dir` option to the build command:

```bash
sudo zig build --prefix-exe-dir /usr/local/bin # creates /usr/local/bin/mdoutliner
```

The source code for the demo application can be found in the `src` directory of the repository.

Screenshots
-----------

<table align="center">
  <tr style="border: 3px solid lightgray;"><td align="center"><img alt="CachyOS + KDE" src="assets/cachy_kde.png"><b>CachyOS + KDE</b></td></tr>
  <tr style="border: 3px solid lightgray;"><td align="center"><img alt="Fedora + KDE" src="assets/fedora_kde.png"><b>Fedora + KDE</b></td></tr>
  <tr style="border: 3px solid lightgray;"><td align="center"><img alt="FreeBSD + Xfce" src="assets/freebsd_xfce.png"><b>FreeBSD + Xfce</b></td></tr>
  <tr style="border: 3px solid lightgray;"><td align="center"><img alt="Linux Mint + Cinnamon" src="assets/mint_cinnamon.png"><b>Linux Mint + Cinnamon</b></td></tr>
  <tr style="border: 3px solid lightgray;"><td align="center"><img alt="macOS" src="assets/macos.png"><b>macOS</b></td></tr>
  <tr style="border: 3px solid lightgray;"><td align="center"><img alt="Windows" src="assets/windows.png"><b>Windows</b></td></tr>
</table>

FAQ
---

### Q1. How long does it take to compile the demo application?

The first compilation should take less than a minute, far less on more recent or capable hardware.

### Q2. What build modes are supported by the demo application?

Currently, `debug`, `fast`, `safe`, and `small` are supported. The default build mode is `debug`. To change the build mode:

```bash
zig build -Doptimize=small
```

or

```bash
zig build --release=small
```

Special Thanks
--------------

- [@mappu](https://github.com/mappu) for the [MIQT](https://github.com/mappu/miqt) bindings that provided the phenomenal foundation for this project

- [@arnetheduck](https://github.com/arnetheduck) for proving the value of collaboration on the back-end of the library while working across different target languages
