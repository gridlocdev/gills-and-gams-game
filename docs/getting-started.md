# Getting started

You can download Gills & Gams for macOS, Windows or Linux, or run it from source.

## What you need

- macOS 12 or later, Windows x64 or Linux x64.
- A keyboard, or Xbox, PlayStation or Switch-style controllers.
- To run it from source: the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0). [just](https://github.com/casey/just) is optional but handy.

## Download

Get the latest version from the [Releases](https://github.com/gridlocdev/gills-and-gams-game/releases/latest) page. All builds are self-contained, so you don't need .NET installed.

| Download                                       | How to run it |
| ---------------------------------------------- | ------------- |
| `gills-and-gams-<version>-macos-universal.zip` | Unzip and open **Gills & Gams.app**. It isn't notarized, so the first time, right-click it and choose **Open**, or run `xattr -dr com.apple.quarantine "Gills & Gams.app"`. |
| `gills-and-gams-<version>-linux-x64.tar.gz`    | Extract it and run `./gills-and-gams/FishLegsSoccer`. |
| `gills-and-gams-<version>-win-x64.zip`         | Extract it and run `gills-and-gams\FishLegsSoccer.exe`. It isn't code-signed, so SmartScreen may warn you: choose **More info**, then **Run anyway**. |

## Supported platforms

| Platform             | Status |
| -------------------- | ------ |
| macOS, Apple Silicon | Supported and tested. Can be packaged as a `.app`. |
| macOS, Intel         | Builds as part of the universal `.app`, not yet tested on Intel hardware. |
| Linux x64            | Packaged as a self-contained tarball, but untested. |
| Windows x64          | Packaged as a self-contained zip, but untested. |

## Run it from source

```bash
git clone https://github.com/gridlocdev/gills-and-gams-game.git
cd gills-and-gams-game
dotnet run   # or: just run
```

## Install as a macOS app

```bash
just install-macos    # build "Gills & Gams.app" and move it into ~/Applications
just uninstall-macos  # move it to the Trash again
```

`just build-macos` builds the app into `dist/` without installing it, and `just build-macos-universal` builds one that runs on both Apple Silicon and Intel Macs. The bundle is self-contained, so the Mac running it doesn't need .NET installed.

## First run

The title screen plays a CPU-vs-CPU match in the background. Pick a mode, or try the **Training Room** to learn the movement tech. If you have controllers, see [Controls](controls.md) for how they are given to players, and [Controllers on macOS](controls.md#controllers-on-macos) if one isn't working.
