# Sky Music Automation · 光遇转谱与演奏工具

[**下载 Windows x64 最新版**](https://github.com/seakoa/sky-music-automation-releases/releases/latest) · [历史版本与更新说明](https://github.com/seakoa/sky-music-automation-releases/releases) · [反馈问题](https://github.com/seakoa/sky-music-automation-releases/issues/new) · QQ 交流群：`1139582021`

Sky Music Automation 可以把 MIDI 文件转成 PC 版《Sky 光·遇》的谱面，也能导入 Sky Studio 曲谱。你可以在应用内试听、分段练习、导出简谱，或在游戏中演奏。

## 下载与安装

在发布页展开 **Assets**，下载文件名以 `x64-setup.exe` 结尾的安装包，双击后按提示安装。桌面版无需下载其他文件。

| 文件 | 用途 |
| --- | --- |
| `sky-music-desktop_版本号_x64-setup.exe` | Windows 64 位桌面版安装包 |
| `skytool.exe` | 独立命令行工具。在 PowerShell 中运行 `.\skytool.exe --help` 查看用法 |
| `OFL.txt` | 内置字体的许可说明 |

本仓库只提供发布文件和更新说明。GitHub 自动生成的 `Source code` 压缩包不含应用程序。已安装桌面版的用户可以在 `⋯` 菜单中选择“检查更新”。

## 第一次试听

- **MIDI 文件**：打开 `⋯` → “从 MIDI 转谱”，选择文件和音轨。转换后可直接试听，满意再保存。离线转谱无需 API Key，AI 编曲可选。
- **Sky Studio 曲谱**：把 `.json` 或 `.txt` 原始谱放在同一文件夹的根目录。点击播放器顶部的谱面标题，选择这个文件夹，再点击曲名导入。
- **已转换的谱面**：点击谱面标题，选择“打开文件…”，载入单个谱面。批量管理时，把谱面放到谱面文件夹的 `charts/` 子目录。

点击“试听”只在应用内播放，不会发送按键。想练习某一段，可以在时间线上拖选区间，双击清除。应用会在本机记住区间，不修改原谱。

要打印或对照原曲，打开 `⋯` → “导出简谱 / PDF”。你可以导出文本简谱、PDF 简谱、原曲与转谱结果的对比 PDF，或预览用的 MIDI 文件。

## 游戏内演奏

> [!WARNING]
> “游戏内演奏”会向前台窗口发送真实按键。自动输入可能违反游戏规则，带来账号处罚风险。请先了解游戏规则，确认是否使用。

1. 在游戏中打开乐器，确认游戏键位与 `⋯` → “按键映射”一致。
2. 点击“游戏内演奏”，在倒计时结束前切回游戏窗口。演奏时请保持游戏窗口在前台。
3. 按 **F9** 停止演奏。如果应用提示全局快捷键注册失败，请点击浮窗或主窗口里的停止按钮。

如果试听正常，但游戏收不到按键，请检查窗口焦点和权限。启动时拒绝 Windows 管理员权限请求后，仍可转谱和试听。如果游戏以管理员身份运行，演奏工具也需要相同权限。

## 交流与反馈

使用问题可以在 QQ 群讨论。报告故障请[提交 Issue](https://github.com/seakoa/sky-music-automation-releases/issues/new)，附上应用版本、Windows 版本、复现步骤和报错信息。提交前请遮住截图或日志中的 API Key 和个人信息。
