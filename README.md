# 静写 QuietWrite

静写是一款面向中文网文作者的 Windows 本地写作工具。它提供卷章管理、专注写作、自动保存、历史快照、草稿恢复、词库预检和 TXT 导出。核心功能可离线使用，无需账号。正文以 UTF-8 Markdown 保存在你选择的项目目录。

## 下载

前往 [GitHub Releases](https://github.com/Lizard-m/Quietwrite/releases)，在版本页面的 **Assets** 中选择安装版或免安装版。0.7.0 为公开预发布，提供 Windows x64 构建，已在 Windows 11 x64 上实测。

| 附件 | 用法 |
| --- | --- |
| `QuietWrite-0.7.0-win-x64-setup.exe` | 打开安装向导并选择目录。 |
| `QuietWrite-0.7.0-win-x64.zip` | 完整解压到本机文件夹，再运行 `QuietWrite.exe`。 |
| `SHA256SUMS.txt` | 核对两个下载文件的 SHA-256。 |

## 使用

- 首次启动时选择一个空文件夹创建写作项目。之后可从最近项目进入写作。
- 点击窗口关闭按钮会将静写收至系统托盘。双击托盘图标恢复窗口。要退出时，右键点击托盘图标并选择「关闭程序」。
- 更新前请从托盘退出。安装版可覆盖原安装目录，免安装版可解压到新的程序目录。两种构建均使用当前 Windows 用户的静写数据目录，项目正文仍位于你选择的项目文件夹。

0.7.0 为未签名构建，Windows 可能提示 SmartScreen。请以此仓库的 Releases 为下载来源，核对文件哈希，并遵循设备的安全策略。[Microsoft SmartScreen 说明](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation)

第三方许可随构建分发，见程序目录的 `THIRD-PARTY-NOTICES.md`、`LICENSE.electron.txt` 和 `LICENSES.chromium.html`。
