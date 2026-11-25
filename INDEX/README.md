# INDEX

## 归档进度（2026-11-25 全部完成）

| 批次 | Release | 状态 | 数量 | 体积 |
|---|---|---|---:|---:|
| untagged（无 tag、不可再生） | `archive-untagged` | ✅ | 111 | 2,348.61 MB |
| tagged（有 tag、可由历史重建） | `archive-tagged` | ✅ | 234 | 1,937.43 MB |
| pre-2.10（2.9.37–2.9.86 本地遗留） | `archive-pre-210` | ✅ | 89 | 711.03 MB |
| **合计** | — | — | **434** | **4,997.07 MB** |

三条 release 的服务端 `state=uploaded`，size 与本地清单逐一比对：0 缺失、0 尺寸不一致。

## 索引文件

| 文件 | 内容 |
|---|---|
| `untagged-2026-11-25.tsv` | 111 行，name / sizeBytes / sha256 |
| `tagged-2026-11-25.tsv` | 234 行，同上 |
| `pre210-2026-11-25.tsv` | 89 行，同上 |
| `SHA256SUMS-untagged.txt`（根目录） / `SHA256SUMS-tagged.txt` / `SHA256SUMS-pre210.txt`（均在本目录） | 可直接 `sha256sum -c` 校验 |

## 归档规模（2026-11-25 实测）

| 项 | 数量 | 体积 |
|---|---:|---:|
| 版本文件合计（2.10.0–2.10.250） | 345 | 4,286 MB |
| 2.9.37–2.9.86 遗留包 | 89 | 711 MB |
| APK | 200 + 89 | 约 1,681 MB |
| 源码包 `*-src.zip` | 145 | 3,355 MB |

“无 tag”指本地 git 仓库里没有对应的 `v2.10.<versionCode>` 标签，删掉就没有第二份来源。

## 本地对应状态

- 本机 `D:\dp\deliver` 顶层只保留 `2.10.250.apk`（625 构建）、`2.10.249.apk`、`2.10.249-src.zip` 与 40 个非版本文件，共 43 个 / 136.9 MB
- `D:\dp\_archive\artifacts` 下 2.9.x 的 89 个包已删，副本在本仓 `archive-pre-210`；目录仅留 `ARCHIVE-NOTICE.md` 与 `MANIFEST.csv`
- `D:\dp\uiopt` 的 B1b–B4 四个工作树已删（537.8 MB / 42,630 文件），全分支历史存 `_archive/backup/uiopt-2026-11-25.bundle`（9.5 MB，`git bundle verify` 通过）

## 命名与版本

- `DCTimer-BLE-v2.10.<code>.apk` ≤ `2.10.<code>`；版本号 = `app/build.gradle` 的 `appVersionCode`
- 2.9.x 旧包命名含里程碑后缀（`-S39`…`-S86`），与 `versionName` 后段对应

## 网络前置（已变化）

2026-11-25 16:00 后本机 `github.com` / `uploads.github.com` 恢复可达，全部为**本机直传**（约 2 MB/s）；早先的「本机不可达、经云主机中转」结论已作废。过程记录见工作区 `_archive/docs/WORKSPACE-CLEANUP-2026-11-25.md`。
