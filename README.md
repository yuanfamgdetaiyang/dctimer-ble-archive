# dctimer-ble-archive

DCTimer-BLE（Android 魔方计时器）历史交付归档。**仓库内只放索引，二进制走 Release 附件。**

## 为什么要这个仓库

Gitee 社区版单仓库附件总容量 1 GB，装不下 145 个源码包 + 200 个 APK（合计 4.2 GB）。GitHub Release 附件单个上限 2 GB、无仓库总量配额，同样的东西可以全放进来。

## 存放规则

| 内容 | 位置 | 理由 |
|---|---|---|
| 历史 APK / 源码包 | Release 附件，按版本分组 | 单个 2 GB 上限，无总量配额 |
| 索引 / 哈希 / 版本映射 | 仓库内 `INDEX/` 目录 | 纯文本，便于检索与校验 |
| 项目源码本身 | 不在此仓库 | 源码树在 Gitee `chunbuhuanqiubuyin/dctimer-ble` |

**不把二进制提交进 Git 历史**：GitHub 单文件硬上限 100 MiB，仓库体积建议 <1 GB，且历史一旦写入无法回收。

## 版本命名

- APK：`DCTimer-BLE-v<versionName>.apk`
- 源码包：`DCTimer-BLE-v<versionName>-src.zip`
- 版本号 `2.10.<versionCode>`，与 `app/build.gradle` 的 `appVersionCode` 一一对应

## 校验

每个 Release 附件都附 `SHA256SUMS.txt`；完整清单见 `INDEX/deliver-manifest.csv`（版本、类型、文件名、字节数、SHA-256、是否有对应 git tag）。

生成时间：2026-11-25
