# termux-app-build

自动从 [termux/termux-app](https://github.com/termux/termux-app) 最新 `master` 构建 Termux APK。

- 每次 push / 手动运行 / 每天定时拉取上游最新提交
- 需要 Android SDK 36、NDK 29.0.14206865、JDK 17（工作流内自动安装）
- 产物：universal 与 arm64-v8a APK，附 sha256sums
- 发布到 [Releases](../../releases)，tag 为 `termux-master-<sha>`

## 安装说明

构建使用 Termux 仓库自带的 debug 签名（`testkey_untrusted.jks`）。与 F-Droid 或官方 release 签名不同的旧版，需要先备份 `$HOME`、`$PREFIX` 数据再卸载重装。
