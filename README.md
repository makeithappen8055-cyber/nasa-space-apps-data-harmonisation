# NASA Space Apps — Data Harmonisation & Cleaning Pipeline

## Context
Data engineering and harmonisation module built as part of the **NASA Space Apps Challenge** team project.  
🔗 **Full Team Repository:** [Link to your team leader's repo]  
👤 **My Role:** Data Lead — designed the harmonisation method, cleaned the multi-source datasets, and built the final analysis-ready schema.

## The Problem
Raw multi-source datasets from [mention your sources, e.g., satellite feeds / CSV logs] suffered from:
- Mismatched schemas / column naming and inconsistent units
- Missing timestamps / null values
- Noisy outliers and formatting discrepancies

## Harmonisation Methodology
1. **Schema Standardization:** Unified column names, data types, and units across all source files.
2. **Temporal / Key Alignment:** [Briefly state how you aligned rows/timestamps—e.g., resampling, interpolation, or key joins using Pandas/NumPy].
3. **Noise Filtering & Imputation:** [Briefly state how you handled missing/noisy values—e.g., thresholds, interpolation, or SciPy filtering].
4. **Validation:** Automated checks ensuring no unexpected nulls, duplicate keys, or unit mismatches remain.

## Before vs. After Results
| Metric | Raw Data | Harmonised Data |
| :--- | :--- | :--- |
| Total Records | `[X]` | `[Y]` |
| Missing Values (%) | `[X%]` | `[0% / Y%]` |
| Schema / Unit Consistency | Mixed | Standardized |

![Before vs After Harmonisation](assets/before_after_plot.png)

## Tech Stack
- **Python** (`NumPy`, `Pandas`, `SciPy`, `Matplotlib`)

## How to Run
```bash
git clone [https://github.com/](https://github.com/)<your-username>/nasa-space-apps-data-harmonisation.git
cd nasa-space-apps-data-harmonisation
pip install -r requirements.txt
python src/harmonise.py
