# 实验室看板 · 下载

[下载最新版本](https://github.com/yinkalario/lab-dashboard-releases/releases/latest) · [历史版本](https://github.com/yinkalario/lab-dashboard-releases/releases)

打开版本页，在 **Assets** 中选择与你电脑匹配的文件。

| 系统 | 文件 | 启动方式 |
| --- | --- | --- |
| Windows 11 x64 | `lab-dashboard-windows-x64.zip` | 完整解压，打开 `LabDashboard.exe` |
| Mac（Apple 芯片） | `lab-dashboard-macos-arm64.zip` | 解压后打开 `LabDashboard.app` |
| Mac（Intel） | `lab-dashboard-macos-intel.zip` | 解压后打开 `LabDashboard.app` |
| Ubuntu 24.04 x64 | `lab-dashboard-linux-x64.tar.gz` | 解压后运行目录中的 `LabDashboard` |

Mac 用户可在苹果菜单的「关于本机」查看芯片或处理器。每个版本均附 `SHA256SUMS.txt`，可用于核对下载文件。

打开程序后，点「GPU 看板」查看显卡占用，点「管理页面」进入 Grafana。实验室内网可直连。外网使用前，请按实验室学生手册配置本人的 SSH 登录，并在终端运行 `ssh ioalogin hostname` 确认能连接。

## Mac 首次打开时提示 “LabDashboard” Not Opened

v0.1.0 未经 Apple 公证。如果你使用的是实验室发布的下载包，双击解压后的 `LabDashboard.app` 时看到「Apple 无法验证」的提示，可按以下步骤单独允许这个 App 运行。[实验室 v0.1.0 下载页](https://github.com/yinkalario/lab-dashboard-releases/releases/tag/v0.1.0)

1. 在弹窗底部点 **完成（Done）**，保留 App。
2. 从左上角苹果菜单打开 **系统设置（System Settings）→ 隐私与安全性（Privacy & Security）**。向下滚动到 **安全性（Security）**，找到提到 **LabDashboard** 的提示，点 **仍要打开（Open Anyway）**。
3. 按系统提示用 Touch ID 或 Mac 登录密码确认，再确认打开。以后通常可以直接双击同一份 App。

如果找不到「仍要打开」，再双击一次 App，点「完成」，随后返回「隐私与安全性」查看。[Apple 官方说明](https://support.apple.com/zh-cn/102445)
