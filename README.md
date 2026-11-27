# Data cleaner (ShipmentETL)

**A command-line tool that turns a messy shipments CSV into a clean one the same way every time: on the sample it removes 4 duplicates and 41 incomplete rows and standardizes the rest into 110 clean shipments.**

[![License: MIT](https://img.shields.io/badge/license-MIT-teal.svg)](LICENSE) · [On kevinyy.com](https://www.kevinyy.com/#p-data-cleaner)

<p align="center"><img src="demo.gif" alt="Terminal demo of the cleaner running on the sample file" width="680"></p>

## What it shows
- **The problem:** exported shipment files arrive with mixed date formats, stray spaces, currency symbols and duplicates, and every analyst fixes them by hand.
- **The approach:** one Click CLI with explicit, ordered rules.
- **The result:** a reusable cleaning step with the same output for the same input.

## Run it
```bash
uv venv && uv pip install -r requirements.txt
uv run python cleaner.py --input messy_shipments.csv --output clean_shipments.csv
```

## How it works
1. Drop exact duplicate rows.
2. Trim and upper-case text fields (ports, carriers, status).
3. Parse `YYYY-MM-DD`, `MM/DD/YYYY` and `Month Day, YYYY` into `YYYY-MM-DD`.
4. Strip `$` and commas from `cost` and make it numeric.
5. Drop rows still missing a value.

## Data
`messy_shipments.csv` is a synthetic sample with the problems above built in.

## Limits and next steps
- **Step 5 deletes a quarter of the file.** 41 rows disappear without a trace. A production version should write them to a rejects file with the reason, so the counts reconcile: rows in = rows out + rows rejected.
- **Rules are hard-coded** to this file's columns.

MIT licensed. By [Kevin Y](https://www.kevinyy.com/).
