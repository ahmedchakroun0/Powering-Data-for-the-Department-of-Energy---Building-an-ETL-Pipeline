# Electricity Data Pipeline

An automated ETL (Extract, Transform, Load) pipeline for processing electricity sales and capability data. This pipeline streamlines the quarterly data processing workflow, reducing manual effort from days to minutes.

## 🎯 Project Overview

This data pipeline automates the extraction, transformation, and loading of electricity market data, specifically focusing on:
- **Electricity Sales Data**: Price and volume information across different sectors and states
- **Electricity Capability Data**: Infrastructure and capacity metrics from nested JSON sources

The pipeline enables rapid monthly insights and frees up analyst time by automating previously manual data processing tasks.

## 📋 Features

- **Multi-format Support**: Handles CSV, Parquet, and nested JSON data sources
- **Data Validation**: Automatic handling of missing values and data type conversions
- **Sector Filtering**: Focuses analysis on residential and transportation sectors
- **Temporal Feature Engineering**: Extracts year and month components for time-series analysis
- **Flexible Output**: Exports processed data in CSV or Parquet formats
- **Error Handling**: Comprehensive validation and informative error messages

## 🏗️ Architecture

The pipeline follows a modular ETL design pattern:

```
Extract → Transform → Load
   ↓          ↓         ↓
 JSON      Filter    CSV/
 CSV       Clean    Parquet
 Parquet   Enrich
```

## 🚀 Quick Start

### Basic Usage

```python
# Extract data
raw_capability = extract_json_data("electricity_capability_nested.json")
raw_sales = extract_tabular_data("electricity_sales.csv")

# Transform data
cleaned_sales = transform_electricity_sales_data(raw_sales)

# Load data
load(raw_capability, "output_capability.parquet")
load(cleaned_sales, "output_sales.csv")
```

## 📊 Data Schema

### Input: Electricity Sales (CSV)

| Field | Type | Description |
|-------|------|-------------|
| period | str | Time period identifier |
| stateid | str | State identifier code |
| stateDescription | str | Full state name |
| sectorid | str | Sector identifier code |
| sectorName | str | Sector name (e.g., residential, transportation) |
| price | float | Electricity price |
| price-units | str | Unit of measurement |

### Output: Cleaned Sales Data

| Field | Type | Description |
|-------|------|-------------|
| year | str | Extracted year (2 digits) |
| month | str | Extracted month (4 chars) |
| stateid | str | State identifier code |
| price | float | Electricity price (NA values removed) |
| price-units | str | Unit of measurement |

**Filters Applied:**
- Only `residential` and `transportation` sectors
- Records with valid price values only

## 🔧 Function Reference

### `extract_tabular_data(file_path)`
Extracts data from CSV or Parquet files.

**Parameters:**
- `file_path` (str): Path to the data file

**Returns:**
- `pd.DataFrame`: Extracted data

**Supported Formats:** `.csv`, `.parquet`

---

### `extract_json_data(file_path)`
Extracts and flattens nested JSON data.

**Parameters:**
- `file_path` (str): Path to the JSON file

**Returns:**
- `pd.DataFrame`: Flattened JSON data

---

### `transform_electricity_sales_data(raw_data)`
Cleans and transforms electricity sales data for residential and transportation sector analysis.

**Parameters:**
- `raw_data` (pd.DataFrame): Raw electricity sales data

**Returns:**
- `pd.DataFrame`: Transformed data with selected columns

**Transformations:**
- Removes records with missing prices
- Filters to residential and transportation sectors
- Extracts temporal features (year, month)
- Selects relevant columns for analysis

---

### `load(dataframe, file_path)`
Saves a DataFrame to CSV or Parquet format.

**Parameters:**
- `dataframe` (pd.DataFrame): Data to save
- `file_path` (str): Destination path with extension

**Supported Formats:** `.csv`, `.parquet`

## 📁 Project Structure

```
electricity-pipeline/
│
├── electricity_pipeline.py          # Main pipeline script
├── electricity_sales.csv            # Input: Sales data
├── electricity_capability_nested.json  # Input: Capability data
├── loaded__electricity_capability.parquet  # Output: Processed capability
├── loaded__electricity_sales.csv    # Output: Cleaned sales
└── README.md                        # This file
```

## 🐛 Troubleshooting

### Common Issues

**Issue:** `ValueError: Warning: Invalid file extension`
- **Solution:** Ensure input files have `.csv`, `.parquet`, or `.json` extensions

**Issue:** `FileNotFoundError`
- **Solution:** Verify file paths are correct and files exist in the specified location

**Issue:** `ParserError` when reading CSV
- **Solution:** Check CSV file encoding and delimiter format

