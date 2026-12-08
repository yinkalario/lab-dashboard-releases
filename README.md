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
