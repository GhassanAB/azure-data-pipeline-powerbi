# Azure Data Pipeline

Portfolio-ready project that ingests CSV data, cleans and transforms it, generates KPIs, and can optionally upload raw/transformed files to Azure Blob Storage.

## Architecture
CSV/API -> Python ETL -> Azure Blob Storage -> SQL Database -> Power BI

## Features
- Data cleaning and transformation with pandas
- KPI generation
- Optional Azure Blob upload
- SQL schema for Azure SQL / SQL Server
- GitHub Actions workflow for CI lint/test placeholder

## Run locally
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python src/etl_pipeline.py --input data/sales_raw.csv --output sample_output
```

## Environment variables
- `AZURE_STORAGE_CONNECTION_STRING`
- `AZURE_STORAGE_CONTAINER`

## Suggested GitHub repo name
`azure-data-pipeline-powerbi`
