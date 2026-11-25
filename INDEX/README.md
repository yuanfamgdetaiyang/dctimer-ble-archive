# INDEX

## 归档进度

| 批次 | 状态 | 数量 | 体积 |
|---|---|---:|---:|
| **untagged**（无 tag、不可再生） | ✅ 2026-11-25 完成 | 111 / 111 | 2,348.61 MB |
| milestones | 未开始 | — | — |
| remainder | 未开始 | — | — |

- Release：`archive-untagged`（tag 与 release 同名），111 个附件全部 `state=uploaded`，服务端 size 与本地逐一比对一致
- 上传链路：本机 → 豆包 CDN → 云主机 `curl` 下载 → `sha256sum -c` 全通过 → `gh release upload`
- 校验清单：根目录 `SHA256SUMS-untagged.txt`（`sha256sum -c` 直接可用）、`INDEX/untagged-2026-11-25.tsv`（name / size / sha256）

## 归档规模（2026-11-25 实测）

| 项 | 数量 | 体积 |
|---|---:|---:|
| 版本文件合计 | 345 | 4,286 MB |
| APK | 200 | 970 MB |
| 源码包 `*-src.zip` | 145 | 3,355 MB |
| **无 tag、不可再生** | **111**（源码包 51 + APK 60） | **2,349 MB** |

“无 tag”指本地 git 仓库里没有对应的 `v2.10.<versionCode>` 标签，删掉就没有第二份来源。其余 234 个文件可由 tag 归档或重新构建恢复。

## 批次计划

1. **untagged**：111 个无 tag 文件，2,349 MB —— 优先上传
2. **milestones**：2.10.239–250 全量 + 2.10.207 / 2.10.188 里程碑
3. **remainder**：其余有 tag 的历史包，按需补

## 校验

- `SHA256SUMS-untagged.txt` / `SHA256SUMS-all.txt` 随对应批次上传
- 单文件 SHA-256 与 `_archive/data/deliver-manifest-2026-11-25.csv` 一致

## 命名与对应关系

- `DCTimer-BLE-v2.10.<code>.apk` ≤2.10.<code>`
- 版本号 = `app/build.gradle` 的 `appVersionCode`

## 网络前置（重要）

本机（Windows）到 `github.com` / `uploads.github.com` / `codeload.github.com` 均超时，仅 `api.github.com` 可达；二进制附件必须经云主机上传。详见工作区 `_archive/docs/WORKSPACE-CLEANUP-2026-11-25.md`。
