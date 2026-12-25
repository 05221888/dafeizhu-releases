# 大肥猪 · 更新发布仓

`com.wuwu.dafeizhu.browser`（大肥猪手机版）的应用内更新清单与 APK 发布文件，配合 1.1.27+ 客厅「设置 → 应用更新」使用。本仓库只放 `update.json` 与 Release 分卷，不放应用源码、账号或本机数据。

- `update.json`：当前稳定版清单（package / versionCode / versionName / size / sha256 / parts / notes / publishedAt）。`size` 与 `sha256` 是完整 APK 的值。
- Gitee 对发行版附件单文件限制 100 MB，完整 APK 约 283 MB：Release `v1.1.28` 的附件被切成 `dafeizhu-1.1.28.apk.001` … `.004`（每卷 ≤90,000,000 字节），`parts` 数组按序给出每卷的 `url/size/sha256`。
- 应用内更新器逐卷校验、按序拼回完整 APK，再校验整包 SHA-256、包名、版本号、versionName 与签名证书；全部通过才调起 Android 系统安装界面（不会静默安装）。
- 主清单：<https://gitee.com/wushenghuang/dafeizhu-releases/raw/main/update.json>
- GitHub 镜像清单：<https://raw.githubusercontent.com/05221888/dafeizhu-releases/main/update.json>（分卷 URL 仍指向 Gitee Release 附件）

更新流程：打开客厅时自动检查一次，也可在设置里手动检查；发现新版本后顶栏出现向下箭头。首次使用需在系统设置允许「大肥猪」安装未知应用；系统安装确认里点「更新」。
