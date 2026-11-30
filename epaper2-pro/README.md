# epaper2-pro 设备专属目录

本目录是 EPaper2pro 设备在 `kilosulfur/epaper-gallery` 仓库中的**完整隔离包**。
所有资源收拢在此，与其他设备零共享。设备侧读取路径需在固件中同步改为 `epaper2-pro/` 前缀。

## 目录结构

```
epaper2-pro/
├── config.json              # 远程配置（schema 2，sources 主源 pin 到不可变 tag）
├── manifest.json            # OTA 清单（version + sha256 + size）
├── firmware/
│   ├── v1.0.0.bin           # 版本化固件（永不覆盖）
│   └── latest.json          # 版本指路牌（当前版本 + 哈希 + 大小）
├── gallery/
│   ├── manifest.json        # 图包清单（供管理页/人工查阅）
│   ├── index.txt            # 图包索引（设备实际读这个）
│   └── bundle_0002.bin      # 图包 bundle（B 槽，165 帧）
├── notes.json               # 备忘 / 待办
├── memo.json                # 同上（兼容旧字段名）
├── utility.json             # 水电燃气
└── README.md                # 本文件
```

## 关键约定

| 项 | 值 |
|---|---|
| 主源 | jsDelivr，pin 到 `@epaper2-pro-v1.0.0`（不可变 tag，非 `@main`） |
| 备份源 | U3 自托管，路径前缀 `epaper2-pro/` |
| 固件读取 | `config.ota.firmware` = `firmware/v1.0.0.bin` |
| 图包读取 | `config.gallery.index` = `gallery/index.txt` |
| 备忘读取 | `config.memo.file` = `notes.json` |
| 配置协议 | schema 2：多源回退 + NVS 兜底 |

## 为什么主源用 tag 而不是 commit SHA

`config.json` 里若 pin 到 commit SHA，每次更新 config 都会产生新 commit，SHA 永远追不上自己。
改用不可变 tag `epaper2-pro-v1.0.0` 指向发布时的 commit，即可自洽闭环。
后续发版：更新文件 → 把 tag 移到新 commit → 设备下轮拉到新 config（仍 pin 同一 tag 名）。

> 注意：移动 tag 属于"改指向"，jsDelivr 对 tag 的缓存按 tag 名。发版后需用 purge 刷新 `@epaper2-pro-v1.0.0/<file>`，或换用新 tag 名（如 v1.1.0）以彻底隔离缓存。后者更稳。

## 设备侧需改的路径（本次由设备项目负责）

- `SRC_PRIMARY` → `https://cdn.jsdelivr.net/gh/kilosulfur/epaper-gallery@epaper2-pro-v1.0.0/epaper2-pro`
- `SRC_SECONDARY` → `https://<host>/epaper2-pro`
- `IMAGE_INDEX_URL` → `.../epaper2-pro/gallery/index.txt`
- `IMAGE_BUNDLE_BASE` → `.../epaper2-pro/gallery`
- `config.ota.firmware` → `firmware/v1.0.0.bin`（已在 config 中，无需改代码）
- NVS 命名空间建议从 `epaper2` 改为 `epaper2-pro`（避免与旧设备数据串味）
