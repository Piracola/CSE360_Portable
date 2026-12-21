<div align="center">

# 360 极速浏览器 X 便携版

集成 Chrome++ 的 360 极速浏览器 X 便携版，由 GitHub Actions 自动构建，提供 Windows x64 压缩包。

[![最新版本][badge-release]][link-release]
[![总下载量][badge-downloads]][link-release]
[![构建状态][badge-build]][link-actions]
[![许可证][badge-license]][link-license]

**语言 / Language:** **简体中文** · [English](README.en.md)

**[⬇ 下载最新版本][link-release]** · **[📖 使用说明与常见问题][link-site]**

</div>

## 项目简介

本项目由 [ChromiumPortable](https://github.com/Piracola/ChromiumPortable) 的 `watch-upstream` 工作流每日查询 [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs) 里 `360.360Chrome.X` 的清单目录，用清单中的版本号拼出官方下载直链 `https://sedl.360tpcdn.com/cse/360csex_<版本>.exe`，下载后集成 Chrome++ 封装为便携版。

360 官方不提供版本查询接口，也不提供校验和文件：版本号只能跟着 winget 清单走，所以官方发版后通常要等几天到几周才会在这里出现；发行说明里的 SHA256 只对应本仓库产出的压缩包，不对上游安装包做比对。

每个上游版本发布一个独立的 GitHub Release，升级不会覆盖旧版本的下载链接。目前只提供 x64 版本，官方没有 ARM64 安装包。

## 快速开始

1. 从 [Releases](https://github.com/Piracola/CSE360_Portable/releases/latest) 下载 `360csex_Portable_...7z`，解压到任意位置。
2. 运行 `开始.bat` 在解压根目录生成 `360ChromeX.lnk` 快捷方式，之后从快捷方式启动。

<details>
<summary>压缩包与程序目录</summary>

| 系统架构 | 压缩包 | 程序目录 |
| --- | --- | --- |
| Windows x64 | `360csex_Portable_<版本>_<日期>.7z` | `360ChromeX\360ChromeX.exe` |

解压后 `360ChromeX` 文件夹就是浏览器本体，`开始.bat` 会逐层找 `360ChromeX.exe` 再建快捷方式，所以重命名文件夹也不会失效。

</details>

## 更新

1. 关闭浏览器。
2. 删除 `360ChromeX` 文件夹或重命名为 `360ChromeX old` 以便回退版本。
3. 解压新版压缩包内的 `360ChromeX` 文件夹，`Data`、`Cache` 保持不动。

## 功能特性

以下增强均已集成，除注明外默认启用，可在 `chrome++.ini` 中调整或关闭：

- 用户数据及缓存均存储于与 `360ChromeX` 文件夹同级的 `Data` 和 `Cache` 文件夹（解压根目录下）
- 双击关闭标签页、保留最后一个标签页
- 悬停标签栏时滚轮切换标签页
- 新建前台标签页打开地址栏内容或书签
- 免验证系统登录密码即可查看已保存密码
- 支持右键关闭标签、老板键、翻译快捷键、按键映射、启动/退出钩子等扩展（默认未启用，详见 `chrome++.ini`）
- 更多增强功能请查看 `chrome++.ini`

<details>
<summary>更改数据目录位置</summary>

数据目录的位置由 `360ChromeX\chrome++.ini` 里的 `data_dir` 和 `cache_dir` 两行决定，默认值是 `%app%\..\Data` 和 `%app%\..\Cache`（`%app%` 代表 `360ChromeX.exe` 所在目录，所以默认落在 `360ChromeX` 文件夹旁边）。值支持绝对路径，目录会自动创建。注意这个文件是 **UTF-16 编码**（记事本另存时选「Unicode」）。

默认路径相对于主程序目录，移动整个文件夹不需要修改。需要将数据存放到程序目录之外时，可改用绝对路径。

</details>

## 卸载

删除解压根目录即可，便携版不写注册表。

## 相关项目

<details>
<summary>全部渠道</summary>

| 项目 | 仓库 |
| --- | --- |
| **构建核心** | [ChromiumPortable](https://github.com/Piracola/ChromiumPortable) |
| **Google Chrome 便携版** | [Chrome-Portable](https://github.com/Piracola/Chrome-Portable) |
| **Microsoft Edge 便携版** | [Edge_Portable](https://github.com/Piracola/Edge_Portable) |
| **Helium 便携版** | [Helium_Portable](https://github.com/Piracola/Helium_Portable) |
| **Brave 便携版** | [Brave_Portable](https://github.com/Piracola/Brave_Portable) |
| **Vivaldi 便携版** | [Vivaldi_Portable](https://github.com/Piracola/Vivaldi_Portable) |
| **Thorium 便携版** | [Thorium_Portable](https://github.com/Piracola/Thorium_Portable) |
| **Opera 便携版** | [Opera_Portable](https://github.com/Piracola/Opera_Portable) |
| **下载站** | [piracola.github.io/ChromiumPortable](https://piracola.github.io/ChromiumPortable/) |

</details>

<details>
<summary>致谢</summary>

构建系统由 [ChromiumPortable](https://github.com/Piracola/ChromiumPortable) 提供，本仓库只保存构建配置；本地构建步骤见核心仓的[开发文档](https://github.com/Piracola/ChromiumPortable/blob/main/docs/DEVELOPMENT.md)。

本项目使用以下开源项目与上游服务：

| 项目 | 说明 |
| --- | --- |
| [Bush2021/chrome\_plus](https://github.com/Bush2021/chrome_plus) | 提供核心便携化组件（Chrome++ / version.dll / setdll） |
| [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs) | 提供 `360.360Chrome.X` 的版本号（官方无版本查询接口） |
| 360 官方下载 CDN（`sedl.360tpcdn.com`） | 360 极速浏览器 X 安装包 |

</details>

## 许可证

本项目源码遵循 MIT 许可证。

- 360 极速浏览器 X 版权归北京奇虎科技有限公司所有

---

<div align="center">

<sub>Built and maintained by</sub>

**Piracola**

</div>

<!-- 徽标定义：中文标签需 percent-encode，否则 shields.io 无法解析。 -->
<!-- 修改标签文字时请一并更新编码，例如 最新版本 -> %E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC -->
[badge-release]: https://img.shields.io/github/v/release/Piracola/CSE360_Portable?display_name=tag&style=flat-square&color=1ea34a&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC
[badge-downloads]: https://img.shields.io/endpoint?url=https%3A%2F%2Fpiracola.github.io%2FChromiumPortable%2Fdata%2Fdownloads%2Fcse360.json&style=flat-square&color=2ea043&label=%E6%80%BB%E4%B8%8B%E8%BD%BD%E9%87%8F
[badge-build]: https://img.shields.io/github/actions/workflow/status/Piracola/CSE360_Portable/build.yml?branch=main&style=flat-square&label=%E6%9E%84%E5%BB%BA%E7%8A%B6%E6%80%81
[badge-license]: https://img.shields.io/github/license/Piracola/CSE360_Portable?style=flat-square&color=6e7681&label=%E8%AE%B8%E5%8F%AF%E8%AF%81

[link-release]: https://github.com/Piracola/CSE360_Portable/releases/latest
[link-site]: https://piracola.github.io/ChromiumPortable/cse360/
[link-actions]: https://github.com/Piracola/CSE360_Portable/actions/workflows/build.yml
[link-license]: https://github.com/Piracola/CSE360_Portable/blob/main/LICENSE
