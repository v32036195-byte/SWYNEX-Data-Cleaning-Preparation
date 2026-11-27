# SWYNEX Data Cleaning & Preparation – Google Play Store Apps

**Microsoft Excel · Power Query · Data Quality Reporting**

| | |
|---|---|
| **Company** | SWYNEX Technologies |
| **Role** | Data Analyst Intern (Data & AI domain) |
| **Task** | Task 1 – Data Cleaning & Preparation |
| **Tools** | Microsoft Excel (Excel Tables, formulas, conditional formatting) and Power Query |

---

## 1. Project overview

Raw data scraped from the Google Play Store is messy: numbers are stored as text (`"10,000+"`, `"$4.99"`, `"19M"`), missing values appear as the text `NaN`, the same app was captured several times, and one record is shifted by a column. This project turns the raw file into an analysis-ready dataset. Every step is documented, the original data is left untouched, and the cleaning is a **refreshable Power Query** that can be re-run with one click.

## 2. Objectives

- Find and measure missing values, duplicate records, wrong data types and inconsistent values.
- Clean the data in Excel and Power Query only. No Python or SQL is used in the cleaning workflow.
- Keep the raw data unchanged and make every change traceable.
- Produce a data quality report and a before-and-after comparison that use live Excel formulas.

## 3. Dataset

- **Name:** Google Play Store Apps (`googleplaystore.csv`)
- **Source:** Kaggle – https://www.kaggle.com/datasets/lava18/google-play-store-apps
- **Licence / attribution:** see [`DATA_SOURCE.md`](DATA_SOURCE.md)
- **Size:** 10,841 rows × 13 columns (one row per app listing, scraped in 2018)

| Column | Meaning (raw format) |
|---|---|
| App | App name |
| Category | Store category code, e.g. `ART_AND_DESIGN` |
| Rating | Average user rating, 1–5 (text, `NaN` when missing) |
| Reviews | Number of reviews (text) |
| Size | App size, e.g. `19M`, `201k`, `Varies with device` |
| Installs | Install band, e.g. `10,000+` |
| Type | `Free` / `Paid` |
| Price | e.g. `0`, `$4.99` |
| Content Rating | Age rating, e.g. `Everyone`, `Teen` |
| Genres | One or two genres separated by `;` |
| Last Updated | e.g. `January 7, 2018` |
| Current Ver | App version |
| Android Ver | Minimum Android version |

## 4. Data quality issues found

| Issue | Count (raw data) |
|---|---|
| Missing cells (blank or `NaN`) | **1,487** (Rating 1,474 · Current Ver 8 · Android Ver 3 · Type 1 · Content Rating 1) |
| Exact duplicate rows | **483** |
| Near-duplicates (same App + Category, scraped more than once) | **613** (found after the exact duplicates were removed) |
| Rows sharing an app name with another row | 1,181 |
| Corrupted, column-shifted row (`Life Made WI-Fi Touchscreen Photo Frame`: Category `1.9`, Rating `19`, Installs `Free`) | 1 row (8 invalid cells) |
| `Education;Education` repeated genre token | 50 |
| App name with a trailing space | 1 |
| Columns stored as text that should be numbers or dates | Rating, Reviews, Size, Installs, Price, Last Updated |
| Unreadable category codes (`ART_AND_DESIGN`) | 33 categories |

## 5. Cleaning operations (in order)

1. **Imported** the CSV and stored it untouched in `Raw_Data` as the Excel Table `tbl_Raw`, with every value kept as text exactly as in the file.
2. **Profiled** every column with Power Query's *Column quality*, *Column distribution* and *Column profile* views.
3. **Removed 483 exact duplicate rows** (Remove Duplicates on all 13 columns).
4. **Removed 1 corrupted row** whose values were shifted one column to the left. Its true category can't be recovered.
5. **Turned the text `NaN` and empty strings into real blanks**, so that COUNTBLANK and AVERAGE treat them correctly.
6. **Applied TRIM and CLEAN** to all text (1 app name had a trailing space).
7. **Relabelled categories**: `ART_AND_DESIGN` → `Art & Design`, matching the Genres naming style.
8. **Fixed genres**: `Education;Education` → `Education`.
9. **Filled 1 missing `Type`** with `Free`, because that app's price is 0.
10. **Converted data types**: Rating → decimal, Reviews → whole number, Installs → whole number (minimum installs, with `,` and `+` removed), Price → `Price_USD` (with `$` removed), Last Updated → date (locale English-US).
11. **Standardised Size** to `Size_MB` (kB ÷ 1024). `Varies with device` becomes a blank `Size_MB` plus `Size_Varies_With_Device = Yes`.
12. **Filled missing versions** with `Unknown` (10 cells).
13. **Removed 613 near-duplicates**: for the same App + Category, the row with the most reviews (the latest snapshot) is kept.
14. **Split Genres** into `Primary_Genre` and `Secondary_Genre`.
15. **Loaded** the result to `Cleaned_Data` and exported `data/cleaned_googleplaystore.csv`.

## 6. Missing value treatment

| Column | Missing | Decision | Why |
|---|---|---|---|
| Rating | 1,474 raw → 1,464 after de-duplication | **Kept blank** | 15% of apps. Deleting them loses a lot of data, and filling them with an average invents ratings. Excel's AVERAGE ignores blanks. 593 of these apps have 0 reviews, so they can't have a rating yet. |
| Type | 1 | Filled with `Free` | Its price is 0 |
| Current Ver / Android Ver | 8 / 3 | `Unknown` | A version can't be inferred |
| Content Rating | 1 | Removed with its row | It belonged to the corrupted row |
| Size (`Varies with device`) | 1,250 in the cleaned data | Blank `Size_MB` plus a Yes flag | Not missing: Google shows no single size for these apps |

## 7. Duplicate removal: duplicate rows vs repeated app names

- **Duplicate row** means all 13 values are identical. The same record was scraped twice. **483 were removed.**
- **Repeated app name** means the same name appears on more than one row. This can be:
  - the same listing captured at different times (same App and Category, but the review count differs). **613 were removed**, keeping the row with the most reviews.
  - an app listed in more than one category, or different apps with the same name (e.g. two different apps called *Calculator*). **These 85 rows were kept**, because the dataset has no unique app ID that would prove two rows are the same app.
- Matching is **case-sensitive**. Names that differ only in capitals (e.g. *Photo frame* vs *Photo Frame*) turned out to be different apps, with different sizes, installs and update dates, so they were kept. Note that Excel's Remove Duplicates ignores case and would flag these 14 pairs.

## 8. Data type corrections

| Column | Before | After |
|---|---|---|
| Rating | Text (`"4.1"`, `"NaN"`) | Decimal number |
| Reviews | Text | Whole number |
| Size | Text (`"19M"`, `"201k"`) | `Size_MB` (decimal) + `Size_Varies_With_Device` |
| Installs | Text (`"10,000+"`) | Whole number (minimum installs) |
| Price | Text (`"$4.99"`) | `Price_USD` (currency) |
| Last Updated | Text (`"January 7, 2018"`) | Date |

## 9. Before-and-after comparison

| Metric | Before Cleaning | After Cleaning |
|---|---|---|
| Total Rows | 10,841 | 9,744 |
| Total Columns | 13 | 16 |
| Missing Values (cells) | 1,487 | 1,464 (Rating, kept on purpose) |
| Duplicate Records | 1,096 (483 exact + 613 near) | 0 |
| Invalid Values (cells) | 59 | 0 |

**Final data quality status: PASS – ready for analysis.**
All of these values are live formulas in the `Data_Quality` and `Cleaning_Summary` sheets.

**Retained after checking (genuine, not errors):** 20 apps priced above $100, 11 apps whose review count exceeds the minimum install band, and 593 apps with 0 reviews.

## 10. Screenshots

| Raw data | Cleaned data |
|---|---|
| ![Raw data](screenshots/raw_data.png) | ![Cleaned data](screenshots/cleaned_data.png) |

| Data quality report | Cleaning summary |
|---|---|
| ![Data quality](screenshots/data_quality.png) | ![Cleaning summary](screenshots/cleaning_summary.png) |

Power Query steps: ![Power Query](screenshots/power_query_steps.png)

_Power Query editor with Applied Steps:_ ![Power Query editor](screenshots/power_query.png)

## 11. Project structure

```
SWYNEX-Data-Cleaning-Preparation/
├── SWYNEX_Data_Cleaning.xlsx          # Raw_Data, Cleaned_Data, Data_Quality, Cleaning_Summary, Power_Query_Steps
├── data/
│   ├── googleplaystore_raw.csv        # original Kaggle file (see DATA_SOURCE.md)
│   └── cleaned_googleplaystore.csv    # final cleaned dataset (9,744 × 16)
├── power_query/
│   └── PowerQuery_Clean_GooglePlay.m  # full M script of the cleaning query
├── screenshots/
├── DATA_SOURCE.md
└── README.md
```

## 12. How to use the workbook

1. Open `SWYNEX_Data_Cleaning.xlsx` and click **Enable Editing** if Excel asks.
2. `Raw_Data` holds the original values. Missing and `NaN` cells are highlighted in red.
3. `Cleaned_Data` holds the final table. Blank ratings are shaded yellow and blank sizes (`Varies with device`) are shaded grey.
4. `Data_Quality` and `Cleaning_Summary` recalculate automatically from the two tables.
5. To re-run the cleaning: **Data > Queries & Connections**, then right-click **Cleaned_Data_PQ** and choose **Refresh**. You can also use **Data > Refresh All**.

## 13. Key learnings

- Profile before you clean. Power Query's column quality view showed that "missing" values were really the text `NaN`, which COUNTBLANK can't see.
- A duplicate row and a repeated name are different things. Without a unique ID, de-duplicating by name alone would have deleted real apps.
- Not every blank should be filled. Leaving 1,464 ratings blank is more honest than inventing them.
- Type conversion depends on locale. Dates must be converted with *Using Locale → English (United States)*.
- A refreshable query is better than manual edits: every step is recorded and repeatable.

## 14. Conclusion

The dataset went from **10,841 messy rows to 9,744 clean, correctly typed rows**. All duplicates and invalid values were removed or corrected, and every remaining blank is deliberate and documented. It is now ready for analysis and dashboards in Excel or Power BI.

---
*Data Analyst Intern, SWYNEX Technologies – Task 1*
