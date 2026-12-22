# USBDesk 安装包

用一根 USB 数据线，把 Android 平板用作 Ubuntu X11 桌面的屏幕、键盘和触摸板。

**[查看发布版本和下载附件](https://github.com/ye-yeee/USBDesk-Releases/releases)**

| 设备 | 要下载的文件 |
| --- | --- |
| Android 平板 | `usbdesk-android.apk` |
| Ubuntu 22.04 · Intel / AMD | `usbdesk-host-amd64.deb` |
| Ubuntu 22.04 · ARM64 | `usbdesk-host-arm64.deb` |

首次使用请在各自设备上安装对应的包。平板开启 USB 调试，只授权可信电脑。Ubuntu 端需要已登录且解锁的 X11 桌面。日常投屏无需联网。

从 0.4.1 起，平板可在等待页或投屏设置右上角点「检查更新」，下载后按系统提示确认。Ubuntu 在应用菜单点「USBDesk 更新」，只更新本机。两个入口均可免登录检查含试用版在内的公开发布。

离线升级主机时，下载同一版本的 DEB、`SHA256SUMS` 和 `SHA256SUMS.sig`，放在同一目录后用更新程序选择 DEB。GitHub 自动生成的源码包只包含本下载页。
