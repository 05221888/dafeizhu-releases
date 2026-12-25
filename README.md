# 大肥猪 · 更新发布仓

`com.wuwu.dafeizhu.browser`（大肥猪手机版）的应用内更新清单与发布文件，配合 1.1.27+ 客厅「设置 → 应用更新」使用。本仓库只放 `update.json`、Release 分卷与增量补丁，不放应用源码、账号或本机数据。

- `update.json`：当前稳定版清单（package / versionCode / versionName / size / sha256 / parts / notes / publishedAt，以及 1.1.29+ 的 `patches`）。`size` 与 `sha256` 是完整 APK 的值。
- 当前版本 **1.1.33（versionCode 37）**：Gitee Release `v1.1.33` 的完整包分为 `dafeizhu-1.1.33.apk.001` … `.004`（每卷 ≤90,000,000 字节，合计 296,640,174 字节，整包 SHA-256 `1e70c100634d7340829cf8655706f328036cf0c7e0b6c9f8f12e164bedb7d2a6`），`parts` 数组按序给出每卷的 `url/size/sha256`。
- 增量补丁：`patches` 项含 `fromVersionCode/fromVersionName/fromSha256/url/size/sha256`。`v1.1.33` 带有 `dafeizhu-1.1.32-to-1.1.33.dfzpatch`（2,612,162 字节，SHA-256 `1fbc55eeac977f71ceba4b0eacb104e981e6ed338cd22e10e29994b1d16ee835`），只用于 `versionCode=36`（1.1.32，已装 APK SHA-256 `3d823b2989966f8bc3b11650a30376f59a8796bc92b57c835967be9cbc9a7594`）。应用内更新器优先下载匹配补丁、校验基准并合成整包，再验整包 SHA-256/包名/版本/签名；合成失败回退完整分卷。
- Gitee 仓库附件配额 1 GB，当前保留最近三个 Release：`v1.1.31`、`v1.1.32`、`v1.1.33`；`v1.1.28`/`v1.1.29`/`v1.1.30` 已在备份后清理。当前清单仅带 `1.1.32→1.1.33` 补丁，其它已装版本走完整分卷；1.1.29 起支持增量。
- 完整包：逐卷校验、按序拼回完整 APK，再校验整包 SHA-256、包名、版本号、versionName 与签名证书；全部通过才调起 Android 系统安装界面（不会静默安装）。1.1.29+ 的系统确认页由透明中转 Activity 打开，等待安装时客厅更新卡提供「重新打开」按钮。
- 主清单：<https://gitee.com/wushenghuang/dafeizhu-releases/raw/main/update.json>
- GitHub 镜像清单：<https://raw.githubusercontent.com/05221888/dafeizhu-releases/main/update.json>（分卷与补丁 URL 仍指向 Gitee Release 附件）

更新流程：打开客厅时自动检查一次，也可在设置里手动检查；发现新版本后顶栏出现向下箭头。首次使用需在系统设置允许「大肥猪」安装未知应用；在系统安装确认里点「更新」。
