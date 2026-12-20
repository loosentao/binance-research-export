# Binance 1m K 线研究导出（QBARS-1）

Binance 的历史 1 分钟 K 线离线导出，按月切片，共 59 个数据分片 + 1 个目录包。时间范围 **2025-12-01 ~ 2026-11-30**，**890 个交易对**，**377,700,426 行**。

导出的目的只有一个：让历史行情可以在本地反复回测，不必每次回源站拉取。所有数值以**定点整数 + 十进制标度**编码，保留原始精度，没有四舍五入、没有重采样、没有去重、没有按行过滤。

## 仓库内容与获取方式

目录包和全部 59 个数据分片都在本仓库里，合计约 4.36 GB：

| 内容 | 文件数 | 大小 |
| --- | --- | --- |
| `00_catalog.zip` | 1 | 1.49 MB |
| `research_YYYY-MM_NNN.zip` | 59 | 4.24 GB（单片 0.5 ~ 83.7 MB） |

仓库整体偏大，直接全量克隆要下 4.3 GB。只想拿某几个月的数据，用稀疏检出，只拉需要的分片：

```bash
git clone --filter=blob:none --no-checkout https://github.com/loosentao/binance-research-export.git
cd binance-research-export
git sparse-checkout set --no-cone '00_catalog.zip' 'research_2025-12_*.zip' 'README.md'
git checkout main
```

全量要的话（会拉完整历史，约 4.3 GB）：

```bash
git clone --depth 1 https://github.com/loosentao/binance-research-export.git
```

不想装 git 也行：网页上点进任意一个 `research_*.zip`，右上角 Download 原文件。这样拿到的文件和解压 `parts.json` 里记录的哈希一致，可用下面的 sha256 校验。

## 数据概况

| 项目 | 值 |
| --- | --- |
| 格式 | `QBARS-1` |
| 周期 | `1m` |
| 起止 | 2025-12-01 ~ 2026-11-30 |
| 交易对 | 890 |
| 总行数 | 377,700,426 |
| 原始 ZIP 总量 | 10,202,539,683 字节（9.50 GiB） |
| 导出后数据量 | 4,548,881,289 字节（4.24 GiB） |
| 压缩收益 | 55.4% |
| 数据分片 | 59 个 `research_YYYY-MM_NNN.zip` |
| 覆盖归档 | 8,847 个（与 manifest 完全一致，`complete_full_manifest: true`） |
| manifest SHA256 | `872bb135846a9a410eff405608ff38b0f286c0d31fa69fd876c437eda9e10575` |

## `00_catalog.zip` 内容

| 文件 | 说明 |
| --- | --- |
| `report.json` | 导出参数、总量统计、已知限制（warnings），机器可读 |
| `parts.json` | 59 个分片的清单：文件名、所属月份、字节数、归档数、行数、SHA256 |
| `archive_index.csv` | 8,847 条归档级索引（3.3 MB），每行指向某个 `blocks/*.qkb.zstd` |
| `00_manifest_original.zip` | 导出时使用的原始 manifest 快照，用于追溯覆盖范围 |
| `read_qbars.py` | 读取单个分片的脚本，Python 3.9+ |

`archive_index.csv` 的列：

```text
id, symbol, period, source, source_path, source_zip_bytes, source_zip_sha256,
source_csv_sha256, format, codec, rows, payload_bytes, payload_sha256,
fallback_reason, member, part
```

其中 `member` 是块在分片内的路径，`part` 是它所在的分片文件名——这两列足够把任意一个交易对定位到具体的 zip 和 zip 内的条目。

## 单个分片的结构

```text
research_2026-01_001.zip
├── part_manifest.json          # 本分片覆盖的归档列表
├── read_qbars.py               # 同上的读取脚本
└── blocks/
    ├── 2178105715e9d6c04e8b4520.qkb.zstd
    ├── 9893da644a53ddced64aae04.qkb.zstd
    └── ...                     # 每个归档一个块，文件名 = archive_index 的 id
```

一个分片通常 150~220 个归档、约 87 MB。个别月份最后一片很小（比如 `research_2026-10_006.zip` 只有 803 KB、2 个归档）。

## 分片清单

分片都在仓库根目录，命名 `research_<YYYY-MM>_<NNN>.zip`。要确认清单和本地文件对得上，先解压 `00_catalog.zip`，读 `parts.json`：

```json
{"part":"research_2025-12_001.zip","month":"2025-12","bytes":87490457,
 "archives":149,"known_rows":6564960,"unknown_row_archives":0,
 "sha256":"3c46405140adedebd683e17d7542791cb24dbb9c00ac5e1cb314c0987ff1d253"}
```

`parts.json` 里的 `bytes` 和 `sha256` 是权威的：文件名相同但字节数或哈希不同，说明文件被改动或下载不完整。下载完逐个比对（见下），不一致就重新取，不要将就用。

## 校验

```bash
# 单个
sha256sum research_2025-12_001.zip
# 期望：3c46405140adedebd683e17d7542791cb24dbb9c00ac5e1cb314c0987ff1d253

# 批量：从 parts.json 生成校验清单
python - <<'PY'
import json
d = json.load(open("parts.json", encoding="utf-8"))
with open("SHA256SUMS", "w", encoding="utf-8") as f:
    for p in d:
        f.write(f'{p["sha256"]}  {p["part"]}\n')
PY

sha256sum -c SHA256SUMS
```

PowerShell 等价：

```powershell
$parts = Get-Content parts.json -Raw | ConvertFrom-Json
$parts | ForEach-Object {
  $h = (Get-FileHash $_.part -Algorithm SHA256).Hash.ToLower()
  "{0}  {1}" -f $(if ($h -eq $_.sha256) {'OK  '} else {'FAIL'}), $_.part
}
```

## 读取

`read_qbars.py` 需要 Python 3.9+ 和 NumPy；zstd 块解压优先用 `zstandard` 包，没有则回落到系统 `zstd` 命令。

```bash
pip install numpy zstandard

# 概览 + 按条件筛选（不落盘）
python read_qbars.py research_2025-12_001.zip --month 2025-12 --list
python read_qbars.py research_2025-12_001.zip --symbol BTCUSDT --list

# 导出成精确数值 CSV
python read_qbars.py research_2025-12_001.zip --symbol BTCUSDT --csv-dir out/
```

导出的 CSV 列顺序固定为：

```text
open_time, open, high, low, close, volume, close_time,
quote_volume, trades, taker_buy_base_volume, taker_buy_quote_volume, ignore
```

`read_qbars.py` 的 `decode_scaled()` 返回的是 **int64 尾数 + 十进制标度**，不是 float。要还原成十进制数就用标度做除法，或者直接用 CSV 导出——CSV 是精确数值，不是浮点近似。这样设计是为了在回测里避开 `0.1 + 0.2` 这类累计误差。

## 已知限制

导出报告里列出的原话，照搬：

- 保留了全部原始数值列，没有过滤、重采样、四舍五入或去重。
- 十进制编码保留的是数值，不是转换块原始文本的格式（前导零、指数写法可能变化）。
- 数值布局异常或压缩没有收益的块，直接保留原始 ZIP（`fallback_reason` 非空的那些）。
- 不承诺超出 manifest 记录范围的数据连续性。
- **没有订单簿、资金费率、标记价格、历史合约元数据，也没有真实成交明细**——只有 K 线。

`unknown_row_archives` 在所有分片里都是 0，也就是说行数全部可解析，不存在"格式不认识所以没算出多少行"的块。

## 数据来源与使用

原始数据来自 Binance 公开的历史行情归档。重新分发前请自行确认符合 Binance 的数据使用条款；本仓库只做离线索引与转码，不包含任何账号、密钥或私有成交信息。
