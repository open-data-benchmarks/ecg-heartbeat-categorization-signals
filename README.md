# ECG Heartbeat Categorization Time-Series Signals Dataset (MIT-BIH / PTB)

> Preprocessed electrocardiogram heartbeat waveform signals and arrhythmia class labels — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-123,994-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`123,994` total rows, `116.4 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/ecg-heartbeat-categorization-signals/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `mitbih_train.parquet` | 87,553 | 76.59 MB | [Download Parquet](https://github.com/open-data-benchmarks/ecg-heartbeat-categorization-si |
| `mitbih_test.parquet` | 21,891 | 21.86 MB | [Download Parquet](https://github.com/open-data-benchmarks/ecg-heartbeat-categorization-si |
| `ptbdb_abnormal.parquet` | 10,505 | 12.44 MB | [Download Parquet](https://github.com/open-data-benchmarks/ecg-heartbeat-categorization-si |
| `ptbdb_normal.parquet` | 4,045 | 5.54 MB | [Download Parquet](https://github.com/open-data-benchmarks/ecg-heartbeat-categorization-si |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `mitbih_train.parquet` | 87,553 | 76.59 MB | 9.779411554336547852e-01, 9.264705777168273926e-01, 6.813725233078002930e-01, 2.4509803950 |
| `mitbih_test.parquet` | 21,891 | 21.86 MB | 1.000000000000000000e+00, 7.582644820213317871e-01, 1.115702465176582336e-01, 0.0000000000 |
| `ptbdb_abnormal.parquet` | 10,505 | 12.44 MB | 9.322328567504882812e-01, 8.696785569190979004e-01, 8.861859440803527832e-01, 9.2962640523 |
| `ptbdb_normal.parquet` | 4,045 | 5.54 MB | 1.000000000000000000e+00, 9.003241658210754395e-01, 3.585899472236633301e-01, 5.1458671689 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/ecg-heartbeat-categorization-signals/releases/download/v2026.12/mitbih_train.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("mitbih_train.parquet")
```

## Schema Preview (`mitbih_train.parquet`)

| Column | Parquet Type |
| --- | --- |
| `9.779411554336547852e-01` | `VARCHAR` |
| `9.264705777168273926e-01` | `VARCHAR` |
| `6.813725233078002930e-01` | `VARCHAR` |
| `2.450980395078659058e-01` | `VARCHAR` |
| `1.544117629528045654e-01` | `VARCHAR` |
| `1.911764740943908691e-01` | `VARCHAR` |
| `1.519607901573181152e-01` | `VARCHAR` |
| `8.578431606292724609e-02` | `VARCHAR` |
| `5.882352963089942932e-02` | `VARCHAR` |
| `4.901960864663124084e-02` | `VARCHAR` |
| `4.411764815449714661e-02` | `VARCHAR` |
| `6.127450987696647644e-02` | `VARCHAR` |
| `6.617647409439086914e-02` | `VARCHAR` |
| `6.127450987696647644e-02_1` | `VARCHAR` |
| `4.901960864663124084e-02_1` | `VARCHAR` |
| `7.352941483259201050e-02` | `VARCHAR` |
| `6.127450987696647644e-02_2` | `VARCHAR` |
| `6.127450987696647644e-02_3` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-ecgbeat-d&utm_source=github&utm_medium=dataset&utm_campaign=ecg-heartbeat-categorization-signals) for structured `google_scholar` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset shayanfazeli/heartbeat and original public platform records) and enriched with reproducible refresh tooling._
