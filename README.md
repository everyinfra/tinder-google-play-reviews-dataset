# Tinder Google Play Store Reviews & Ratings Dataset (600K+ Reviews)

> Large-scale Google Play Store user reviews, app versions, thumbs-up counts, and scores for Tinder — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-681,847-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`681,847` total rows, `38.8 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/tinder-google-play-reviews-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `tinder_google_play_reviews.parquet` | 681,847 | 38.76 MB | [Download Parquet](https://github.com/everyinfra/tinder-google-play-reviews-dataset/releas |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `tinder_google_play_reviews.parquet` | 681,847 | 38.76 MB | reviewId, userName, userImage, content, score |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/tinder-google-play-reviews-dataset/releases/download/v2026.12/tinder_google_play_reviews.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("tinder_google_play_reviews.parquet")
```

## Schema Preview (`tinder_google_play_reviews.parquet`)

| Column | Parquet Type |
| --- | --- |
| `reviewId` | `VARCHAR` |
| `userName` | `VARCHAR` |
| `userImage` | `VARCHAR` |
| `content` | `VARCHAR` |
| `score` | `VARCHAR` |
| `thumbsUpCount` | `VARCHAR` |
| `reviewCreatedVersion` | `VARCHAR` |
| `at` | `VARCHAR` |
| `replyContent` | `VARCHAR` |
| `repliedAt` | `VARCHAR` |
| `appVersion` | `VARCHAR` |
| `column11` | `VARCHAR` |
| `column12` | `VARCHAR` |
| `column13` | `VARCHAR` |
| `column14` | `VARCHAR` |
| `column15` | `VARCHAR` |
| `column16` | `VARCHAR` |

## Query Live Updates Directly from AI Agents & API

Use these Parquet files for historical baselines, and query today's live incremental records straight via [EveryInfra Unified Data API & MCP](https://everyinfra.com/?ref=g3-gh-tinder-b&utm_source=github&utm_medium=dataset&utm_campaign=tinder-google-play-reviews-dataset) — Stream live Google Play & Apple App Store reviews via EveryInfra unified API.

```bash
export EVERYINFRA_API_KEY="your_key"
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset shivkumarganesh/tinder-google-play-store-review and original public platform records) and enriched with reproducible refresh tooling._
