# 360 Chrome X Portable

Windows portable build of 360 极速浏览器 X (360 Chrome X), produced with the [ChromiumPortable](https://github.com/Piracola/ChromiumPortable) builder.

- Package source: the official installer pointed at by the winget manifest [360.360Chrome.X](https://github.com/microsoft/winget-pkgs/tree/master/manifests/3/360/360Chrome/X)
- Targets: `cse360_stable` (x64)
- 360 publishes no checksum, and the manifest lags by days to weeks; grab the official installer and build locally if you need the newest version
- Chrome++ integrated; profile and cache live in `Data` and `Cache` next to the app
- Downloads and notes: <https://piracola.github.io/ChromiumPortable/cse360/>

## Build

```powershell
$env:GITHUB_TOKEN = (gh auth token)
$exe = ..\ChromiumPortable\target\release\portable-builder.exe
& $exe --config browser.json --workdir . build-targets cse360_stable
```

See [ChromiumPortable/docs/DEVELOPMENT.md](https://github.com/Piracola/ChromiumPortable/blob/main/docs/DEVELOPMENT.md) for the builder itself.
360 Chrome X is copyright Qihoo 360. This repository only holds build configuration and scripts, MIT licensed.
