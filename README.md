# MouseBridge 下载与更新

MouseBridge 是适用于 macOS 和 Windows 的轻量原生鼠标工具，支持按键映射、滚轮控制和部分 Logitech 鼠标的硬件 DPI 调节。

[项目主页](https://github.com/gmch1/mousebridge) · [所有版本](https://github.com/gmch1/mousebridge-releases/releases)

## Windows

[下载 Windows x64 免安装版](https://github.com/gmch1/mousebridge-releases/releases/download/windows-v0.2.2/MouseBridge-v0.2.2-win-x64.zip) · [安装与设置](https://github.com/gmch1/mousebridge/blob/main/platforms/windows/README.md)

Windows 10 22H2 和 Windows 11 x64 用户可解压后运行 `MouseBridge.exe`。新版采用 Rust 和原生 Win32 控件，无需安装 .NET。关闭窗口后，点击托盘中的蓝底白鼠标图标或再次启动程序即可打开设置。界面默认跟随系统，可在“界面语言”中切换简体中文和英文。如需自启动，请勾选“登录时自动启动（仅驻留托盘）”后保存。M750 L 蓝牙输入和 DPI 尚待 Windows 实机验证。

## macOS

[下载 macOS 版](https://github.com/gmch1/mousebridge-releases/releases) · [安装与设置](https://github.com/gmch1/mousebridge/blob/main/README.zh-CN.md)

- 支持 macOS 13 及以上，当前发布的应用针对 Apple Silicon。
- 将滚轮中键设为 `cmd+left click`，即可模拟 Command + 左键点击链接。
- 从 0.2.5 开始，菜单栏提供“检查更新…”及“自动检查更新”。更早版本需要先手动安装一次。
- 没有 Apple 公证的版本标为预发布版，首次运行可能需要在系统设置中允许打开。

## 更新与源码

请从带版本号的 Release 下载安装 ZIP。应用通过 Ed25519 签名验证更新，Windows 和 macOS 客户端分别使用 `windows-appcast` 和 `appcast`。

应用采用 GPL-3.0-or-later。每个版本的完整对应源码包含构建脚本和许可证。请下载同一 Release 中的源码附件，Windows 为 `MouseBridge-v<版本>-win-source.zip`，macOS 为 `MouseBridge-v<版本>-source.zip`。GitHub 自动生成的源码归档只包含此下载仓库的文件。
