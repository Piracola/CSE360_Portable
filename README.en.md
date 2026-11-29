<div align="center">

# 360 Extreme Explorer X Portable

Portable 360 Extreme Explorer X with Chrome++ integrated, built automatically by GitHub Actions for Windows x64.

[![Latest release][badge-release]][link-release]
[![Total downloads][badge-downloads]][link-release]
[![Build status][badge-build]][link-actions]
[![License][badge-license]][link-license]

**Language / 语言:** [简体中文](README.md) · **English**

**[⬇ Download the latest release][link-release]** · **[📖 Usage guide & FAQ][link-site]**

</div>

## About

[ChromiumPortable](https://github.com/Piracola/ChromiumPortable)'s `watch-upstream` workflow queries the `360.360Chrome.X` manifest folder in [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs) every day and builds the official download URL `https://sedl.360tpcdn.com/cse/360csex_<version>.exe` from the version listed there; GitHub Actions then downloads it, integrates Chrome++ and repackages the result as a portable build.

360 offers no public version API and no checksum files, so the version can only follow the winget manifest — expect a lag of days to weeks after an official release. The SHA256 in the release notes only covers the archives this repository produces, not the upstream installer.

Every upstream version gets its own GitHub Release, so upgrading never overwrites the download links of older versions. Only x64 is available: upstream ships no ARM64 installer.

The build system is provided by [ChromiumPortable](https://github.com/Piracola/ChromiumPortable); this repository only holds the build configuration. For a local build, see the core repository's [development docs](https://github.com/Piracola/ChromiumPortable/blob/main/docs/DEVELOPMENT.md).

## Quick start

1. Download `360csex_Portable_...7z` from [Releases](https://github.com/Piracola/CSE360_Portable/releases/latest) and extract it anywhere.
2. Run `开始.bat` to create the `360ChromeX.lnk` shortcut inside the extraction folder, then launch from that shortcut.

<details>
<summary>Archive and program folder</summary>

| Architecture | Archive | Program folder |
| --- | --- | --- |
| Windows x64 | `360csex_Portable_<version>_<date>.7z` | `360ChromeX\360ChromeX.exe` |

After extraction the `360ChromeX` folder is the browser itself; `开始.bat` searches for `360ChromeX.exe` level by level before creating the shortcut, so renaming the folder does not break it.

</details>

## Updating

1. Close the browser.
2. Delete the `360ChromeX` folder, or rename it to `360ChromeX old` if you want a rollback option.
3. Extract the `360ChromeX` folder from the new archive and leave `Data` and `Cache` alone.

## Features

Everything below is included and enabled by default unless noted; adjust or switch it off in `chrome++.ini`:

- Profile data and cache live in the `Data` and `Cache` folders next to `360ChromeX` (at the extraction root)
- Double-click a tab to close it; the last tab stays open
- Scroll the mouse wheel over the tab strip to switch tabs
- Open whatever sits in the address bar, or a bookmark, in a new foreground tab
- View saved passwords without going through the Windows sign-in prompt
- Optional extras: close tabs with the right mouse button, boss key, translate shortcut, key remapping, start/exit hooks and more (off by default; see `chrome++.ini`)
- More enhancements are documented in `chrome++.ini`

<details>
<summary>Changing the data directory</summary>

The location is set by the `data_dir` and `cache_dir` lines in `360ChromeX\chrome++.ini`. Defaults are `%app%\..\Data` and `%app%\..\Cache`, where `%app%` is the folder holding `360ChromeX.exe`, so data lands next to `360ChromeX`. Absolute paths are accepted and directories are created as needed. Note that the file is **UTF-16 encoded** (pick "Unicode" when saving from Notepad).

Because the defaults are relative to the program folder, moving the whole tree needs no edits. Switch to an absolute path if you want data stored outside the program folder.

</details>

## Uninstalling

Delete the extraction root. The portable build writes nothing to the registry.

## Related projects

- [ChromiumPortable](https://github.com/Piracola/ChromiumPortable): shared build core — the Chrome++ component ships with the engine bundle from its `setdll/` folder, and the daily upstream check runs there too
- [Chrome-Portable](https://github.com/Piracola/Chrome-Portable): the Google Chrome portable build
- [Edge_Portable](https://github.com/Piracola/Edge_Portable): the Microsoft Edge portable build
- [Helium_Portable](https://github.com/Piracola/Helium_Portable): the Helium portable build
- [Brave_Portable](https://github.com/Piracola/Brave_Portable): the Brave portable build
- [Vivaldi_Portable](https://github.com/Piracola/Vivaldi_Portable): the Vivaldi portable build
- [Thorium_Portable](https://github.com/Piracola/Thorium_Portable): the Thorium portable build
- [Opera_Portable](https://github.com/Piracola/Opera_Portable): the Opera portable build
- [Download site](https://piracola.github.io/ChromiumPortable/en/): download entry point and documentation for every portable build

<details>
<summary>Credits</summary>

| Project | Role |
| --- | --- |
| [Bush2021/chrome\_plus](https://github.com/Bush2021/chrome_plus) | Core portability components (Chrome++ / version.dll / setdll) |
| [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs) | Supplies the `360.360Chrome.X` version (upstream has no version API) |
| 360 official CDN (`sedl.360tpcdn.com`) | 360 Extreme Explorer X installers |

</details>

## License

Source in this repository is MIT licensed.

- 360 Extreme Explorer X is copyright Beijing Qihu Technology Co., Ltd.

---

<div align="center">

<sub>Built and maintained by</sub>

**Piracola**

</div>

<!-- Badge labels: percent-encode spaces, otherwise shields.io cannot parse the URL. -->
[badge-release]: https://img.shields.io/github/v/release/Piracola/CSE360_Portable?display_name=tag&style=flat-square&color=1ea34a&label=latest%20release
[badge-downloads]: https://img.shields.io/github/downloads/Piracola/CSE360_Portable/total?style=flat-square&color=2ea043&label=total%20downloads
[badge-build]: https://img.shields.io/github/actions/workflow/status/Piracola/CSE360_Portable/build.yml?branch=main&style=flat-square&label=build%20status
[badge-license]: https://img.shields.io/github/license/Piracola/CSE360_Portable?style=flat-square&color=6e7681&label=license

[link-release]: https://github.com/Piracola/CSE360_Portable/releases/latest
[link-site]: https://piracola.github.io/ChromiumPortable/en/cse360/
[link-actions]: https://github.com/Piracola/CSE360_Portable/actions/workflows/build.yml
[link-license]: https://github.com/Piracola/CSE360_Portable/blob/main/LICENSE
