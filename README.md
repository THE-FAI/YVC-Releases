# YVC · Your Virtual Companion

YVC 帮你把群通知、校园活动和学习复测整理成提醒。冬琴是首位虚拟伙伴。

[查看公开测试版与更新说明](https://github.com/THE-FAI/YVC-Releases/releases)

如果列表为空，表示还没有对外发布的版本。请从发布页的 **Assets** 里选择安装包。自动生成的 Source code 压缩包只含仓库说明，无法安装应用。

| 设备 | 选择文件 | 使用方法 |
| --- | --- | --- |
| Windows x64 | YVC-Windows-x64-版本号.zip | 完整解压到新文件夹，运行 YVC.exe |
| Android 8 及以上 | YVC-Android-版本号-test.apk | 先备份，再用同签名 APK 覆盖安装 |

### 更新与校验

- Windows 从「设置 → YVC 通用」检查更新，Android 从「备份」检查更新。可以开启每 24 小时检查一次，默认关闭。
- 下载前请确认仓库为 THE-FAI/YVC-Releases。Windows 可在 PowerShell 运行 `Get-FileHash -Algorithm SHA256 "下载文件路径"`，与同名 .sha256 文件对照。
- Windows 测试版暂未做发布者代码签名。Android 使用测试签名，如果系统提示签名冲突，请保留旧应用和备份。

### 测试反馈

欢迎在 [Issues](https://github.com/THE-FAI/YVC-Releases/issues) 提交设备型号、系统版本、YVC 版本和复现步骤。请用虚构通知复现，勿上传真实聊天、备份、密钥或配对文件。重要日程请保留备用提醒。
