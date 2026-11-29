# 360 极速浏览器 X 便携版

360 极速浏览器 X 的 Windows 便携版构建，基于 [ChromiumPortable](https://github.com/Piracola/ChromiumPortable) 构建核心。

- 安装包来源：winget 清单 [360.360Chrome.X](https://github.com/microsoft/winget-pkgs/tree/master/manifests/3/360/360Chrome/X) 指向的官方安装包
- 目标：`cse360_stable`（x64）
- 360 不提供官方校验和，清单更新也会滞后数天到数周；要最新版就下载官方安装包后用构建核心自行打包
- 集成 Chrome++，用户数据保存在解压根目录的 `Data`、`Cache`
- 下载与说明：<https://piracola.github.io/ChromiumPortable/cse360/>

## 构建

```powershell
$env:GITHUB_TOKEN = (gh auth token)
$exe = ..\ChromiumPortable\target\release\portable-builder.exe
& $exe --config browser.json --workdir . build-targets cse360_stable
```

构建核心的使用方法见 [ChromiumPortable/docs/DEVELOPMENT.md](https://github.com/Piracola/ChromiumPortable/blob/main/docs/DEVELOPMENT.md)。
360 极速浏览器版权归北京奇虎科技所有，本仓库只包含构建配置与脚本，遵循 MIT 许可证。
