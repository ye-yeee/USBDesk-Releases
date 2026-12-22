# USBDesk 安装包

用一根 USB 数据线，把 Android 手机或平板用作 Ubuntu X11 桌面的屏幕、键盘和触摸板。日常投屏无需联网。

**[查看发布版本和下载附件](https://github.com/ye-yeee/USBDesk-Releases/releases)**

| 设备 | 安装包 |
| --- | --- |
| Android 10 及以上的手机或平板 | `usbdesk-android.apk` |
| Ubuntu 22.04 / 24.04 · Intel / AMD | `usbdesk-host-amd64.deb` |
| Ubuntu 22.04 / 24.04 · ARM64 | `usbdesk-host-arm64.deb` |

## 首次连接

1. Ubuntu 需要已登录且解锁的 X11 桌面。若使用 Wayland，请保存工作并注销，在登录界面选中用户名，点齿轮选择「Ubuntu on Xorg」。在下载目录运行 `sudo apt install "./usbdesk-host-$(dpkg --print-architecture).deb"`。
2. 手机或平板安装 APK，开启 USB 调试，只授权可信电脑。单独接入目标设备，保持解锁。在 Ubuntu 弹窗中核对型号，点「连接并记住」。没看到提示时可执行 `usbdesk pair`。从 0.5.1 起可以记住多台设备，之前的绑定会保留。换设备时只接入要使用的那台。
3. 新设备默认按主屏、安卓窗口和编解码能力自动调整画质。旧版手动画质会保留。点左侧把手 →「显示与画质」，选「自动」并点「应用并重连」。

首次找不到「USB 调试」时，可参看[小米开发者选项](https://www.mi.com/global/support/faq/details/KA-168765/)和[vivo、iQOO 的 USB 调试说明](https://kefu.vivo.com.cn/robot/imgmsgData/67fca86fd49e4fe5939635d83c1bb116/index_1.html)。这里只需开启 USB 调试并授权自己的电脑。无需开启 USB 网络共享。若没有自动进入投屏，请保持解锁，手动打开 USBDesk，再在 Ubuntu 运行 `usbdesk status`。机型和系统版本可能影响自动启动。

## 手机上放大画面

- 双指张开可放大至 4 倍。放大后双指平移，单指点按或拖动，捏合或点右上角「还原」复位。原始大小下双指可以滚动。
- 先点要操作的窗口，再点左侧把手 →「显示与画质」→「最大化窗口」。再按一次还原，需要桌面支持 Alt + F10。
- 默认「自适应」显示完整桌面，屏幕比例不同时保留黑边。想用满手机屏幕，可选「铺满」并点「应用并重连」。上下拖动左侧把手能查看裁掉的边缘。各设备分别记住选择。

## 检查更新

从 0.4.1 起，安卓端在等待页或投屏设置右上角点「检查更新」，下载后按系统提示确认。Ubuntu 在应用菜单点「USBDesk 更新」，只更新本机。两个入口均可免登录检查含试用版在内的公开发布。

离线升级主机时，下载同一版本的 DEB、`SHA256SUMS` 和 `SHA256SUMS.sig`，放在同一目录后用更新程序选择 DEB。GitHub 自动生成的源码包只包含本下载页。
