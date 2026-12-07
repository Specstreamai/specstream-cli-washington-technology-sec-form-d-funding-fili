# Washington Technology SEC Form D Funding Filings CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US SEC Form D Startup Funding v2 Directory** (789,425 total rows across US SEC Form D private placement funding lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Washington Technology SEC Form D Funding Filings"
```

## Sample Schema

Columns: `issuer_name`, `cik`, `filing_date`, `industry_group`, `entity_type`, `city`, `state_name`, `total_offering`, `amount_sold`, `exemptions`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-sec-funding-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
