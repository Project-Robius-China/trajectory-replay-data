# trajectory-replay-data

Project-Robius-China 旗下的轨迹回放 demo 数据仓库, 服务于 Makepad Android trajectory replay engine。
本仓库**只提供数据**, 不含任何渲染 / 解析代码; app 端通过 GitHub REST Contents API 读取 `manifest.json` 与默认数据。

App 端契约见 [Project-Robius-China/makepad-trajectory-replay-demo](https://github.com/Project-Robius-China/makepad-trajectory-replay-demo) (`prd.md` §2.3 / §4.1, `spec.spec.md` 数据层场景)。

## 目录结构

```
.
├── manifest.json          # 数据集索引, app 启动时第一个拉取的文件
├── cycling/
│   └── bikeride.gpx       # 默认 hero 数据 — 加州 Big Sur Ragged Point → Carmel
└── README.md
```

> **首版范围**: 当前只交付 `cycling` profile 一份默认数据。`prd.md` §2.4 列出的 7 类 profile (cycling / running / hiking / walking / transit / travel / flight) 与 `spec.spec.md` §343-347 中"7 个数据集"场景留给社区在后续 PR 中补齐。

## 默认数据集 — `cycling/bikeride.gpx`

| 项 | 值 |
|---|---|
| 路线名 | 2019 BP USA #60 Ragged Point - Carmel |
| 地区 | 加州 Big Sur 太平洋海岸 1 号公路段 |
| 大小 | 3,390,855 bytes (≈3.23 MiB) / 8234 trkpt |
| 时间范围 | 2019-10-22T14:36:00Z → 2019-10-23T01:27:08Z (≈10h51m, 跨夜) |
| 海拔范围 | -79.8 m ~ 299.4 m |
| 派生最大速度 | ≈ 11.7 m/s |
| HR 字段覆盖 | 8195 / 8234 (39 个 trkpt 缺失) |
| Cadence 字段覆盖 | 8211 / 8234 (23 个 trkpt 缺失) |
| Power 字段覆盖 | 0 (整段缺失) |
| TrackPointExtension 命名空间 | Garmin v1 (`http://www.garmin.com/xmlschemas/TrackPointExtension/v1`, prefix `ns3:`) |
| sha256 | `8f7e19b1b0d0dea0217950d2318e12c25811760430513c2153d27d25af375547` |
| upstream 来源 | [gpx-animator/gpx-animator `src/test/resources/gpx/bikeride.gpx`](https://raw.githubusercontent.com/gpx-animator/gpx-animator/master/src/test/resources/gpx/bikeride.gpx) |
| 录制来源 | Garmin Connect 用户记录, cycling type |

App 在解析时:
- HR / Cadence 缺失字段以 `Option::None` 表示, HUD 隐藏对应通道。
- Power 整段缺失, HUD 不显示功率行。
- TrackPointExtension 按 namespace URI 匹配, 不按 prefix。

## 字段契约

manifest.json `datasets[i].fields.required` 中声明的字段必须在数据文件中可被解析; `optional` 字段允许稀疏或全缺。
field_coverage 是数据**内**字段的稀疏度统计, 用于 app 端 spec 验证 (例如 `test_gpx_per_trkpt_hr_sparse` 断言 39 个 trkpt 缺 hr)。

## App 端读取协议

```
GET https://api.github.com/repos/Project-Robius-China/trajectory-replay-data/contents/manifest.json?ref=main
GET https://api.github.com/repos/Project-Robius-China/trajectory-replay-data/contents/cycling/bikeride.gpx?ref=main
    Accept: application/vnd.github.raw+json
```

公开仓库可无 token 访问; 遇到 rate limit / 403 / 404 / timeout 时, app 退回到包内 bundled fallback (`assets/cycling-track.gpx`)。
fetch 到的数据**不写磁盘 cache**, 每次启动都重新拉取, 便于 review 时验证联网状态机。

## 许可与归因

- **`cycling/bikeride.gpx`**: 直接复制自 `gpx-animator/gpx-animator` 项目的测试夹具, upstream 项目使用 GPL-3.0。轨迹本身由 Garmin Connect 用户在 2019 年记录上传至 upstream 测试集; 本仓库以**测试/演示夹具**形式 verbatim 转载, 保留 upstream 授权条件。如下游使用脱离 demo 范围, 请先回 upstream 确认许可。
- **`manifest.json` / `README.md` / 本仓库脚手架**: 由 Project-Robius-China community 编写, 视为 CC0-1.0 范围的轻量元数据, 可自由重用。

## 验证

```bash
# 验证 GPX sha256
shasum -a 256 cycling/bikeride.gpx
# 预期: 8f7e19b1b0d0dea0217950d2318e12c25811760430513c2153d27d25af375547

# 验证 trkpt 数
grep -c '<trkpt ' cycling/bikeride.gpx
# 预期: 8234

# 验证 hr 字段稀疏度
grep -c ':hr>' cycling/bikeride.gpx
# 预期: 8195 (即 8234 - 39)
```

## 后续 PR 欢迎补齐

1. `running/` `hiking/` `walking/` `transit/` profile 的 GPX 样例
2. `travel/` profile 的 GeoJSON 时间线样例
3. `flight/` profile 的航线 polyline 样例 (静态 / ADS-B 风格采样)
4. 可选的 `normalized/*.json`: 用于隔离 parser / renderer 的 normalized 形式
5. `manifest.geo_labels[]`: 4-10 条地名标签, 配合 app 端地名层渲染
