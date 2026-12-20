# BccUnLi

为 Bluetooth Codec Changer（com.amrg.bluetooth_codec_converter）解锁终身 Premium 的 LSPosed 模块。

纯 hook 实现：拦截目标应用的权益读取方法，将本地 Premium 标志（isPremium）强制置为 true，并清除宽限期计数（notPurchasedEventCount），从而解锁全部 Premium 功能。

## 特性

- 现代 Xposed API 102（libxposed）
- 纯 hook，不修改原 APK，不碰存档与购买流程
- 无界面、无桌面图标
- 一次性解锁全部 Premium 功能

## 工作原理

目标应用把 Premium 权益作为一个本地布尔标志存储，所有读取都经过混淆类 `j2` 的 `getValue()` 方法。本模块 hook 该方法，按设置键名强制返回值：

- `isPremium` → true
- `notPurchasedEventCount` → 0

## 使用

1. 安装本模块
2. LSPosed → 模块 → 启用 BccUnLi
3. 作用域勾选 Bluetooth Codec Changer
4. 重启目标应用

## 注意

- 仅用于自己已获授权的应用
- 模块与目标应用版本绑定，目标应用更新后可能失效
- 非真实购买，仅本地解锁功能

## 免责声明

本模块仅供学习与研究使用。请勿用于任何未获授权的用途。
