# World Nations Dataset - SQL Analysis

## Overview

Exploration of language diversity, economic growth, and demographic trends using a normalized world-nations dataset. The schema used:

- **continents**(continent_id, name)  
- **regions**(region_id, name, continent_id)  
- **region_areas**(region_name, region_area)  
- **countries**(country_id, name, area, national_day, country_code2, country_code3, region_id)  
- **languages**(language_id, language)  
- **country_languages**(country_id, language_id, official)  
- **country_stats**(country_id, year, population, gdp)

> All queries for this project live in a single notebook: **World_nations_dataset.ipynb**.

## Business Questions

**1. Language Diversity:** Which countries have the most spoken and official languages?

**2. GDP Growth by Country:** Which countries experienced the largest and smallest GDP growth over time?

**3. Population Growth:** Which countries show the strongest and weakest population growth?

## Clean Up Data

🖥️ **Query:** [World_nations_dataset.ipynb](SQL_world_nations_dataset/World_nations_dataset.ipynb)

- Cast `country_stats.gdp` and `country_stats.population` to numeric (handle text inputs with thousand separators if present)
- Validate one row per `(country_id, year)` in `country_stats`
- Create **`vw_country_profile`** (countries → regions → continents; optional LEFT JOIN to `region_areas` on `regions.name = region_areas.region_name`)
- Create **`vw_language_counts`** per country using `country_languages` (counts for `spoken_count` and `official_count` where `official = TRUE` / `1`)
- Create **`vw_country_timeseries`** joining countries with yearly `population` and `gdp`
- Add helpful indexes on `(country_id)`, `(year)`, and `(country_id, year)` as needed

## Analysis

### 1. Language Diversity (Spoken & Official)

🖥️ **Query:** [World_nations_dataset.ipynb](SQL_world_nations_dataset/World_nations_dataset.ipynb)

- Count total **spoken languages** per country via `country_languages`
- Count **official languages** using `official` flag
- Output ranked table with `spoken_count`, `official_count`, plus region and continent context (uses `languages.language`)

📊 **Key Findings:**

- Some countries have many spoken languages but relatively few official ones
- Multilingual markets cluster in specific regions/continents
- The gap between spoken and official counts can guide localization priorities

---

### 2. GDP Growth by Country

🖥️ **Query:** [World_nations_dataset.ipynb](SQL_world_nations_dataset/World_nations_dataset.ipynb)

- Use window functions to compute **first/last GDP** per country across available years
- Calculate **absolute** and **percentage** growth; rank countries top ↔ bottom
- Provide optional continent/region rollups using `vw_country_profile`

📊 **Key Findings:**

- Clear separation between sustained high-growth and low/negative-growth countries
- Growth ranks are sensitive to start/end coverage and data quality
- Region-level aggregation reveals clusters of economic momentum

---

### 3. Population Growth

🖥️ **Query:** [World_nations_dataset.ipynb](SQL_world_nations_dataset/World_nations_dataset.ipynb)

- Compute **first/last population** per country via window functions
- Derive **absolute** and **percentage** change; produce top/bottom rankings
- Optional normalization by area (`population / area`) to surface density trends

📊 **Key Findings:**

- High population growth concentrates in specific regions and regional-area bands
- Slow/negative growth often aligns with aging populations and migration dynamics
- Divergence from GDP growth highlights per-capita changes and market maturity


## Notes & Assumptions

- **SQL dialect:** Queries are written to be friendly to PostgreSQL and most ANSI-SQL engines.
  - If you use MySQL/MariaDB, window functions require 8.0+ (MySQL) / 10.2+ (MariaDB) and `DECIMAL(p,s)` casts are supported.
  - For PostgreSQL, `NUMERIC`/`DECIMAL` is standard; you can also use `::numeric` casting if you prefer.
- **Window functions:** Growth queries rely on:
  - `first_value(...) OVER (PARTITION BY country ORDER BY year ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)`
  - `last_value(...) OVER (...)`
- **Data quality:** If numeric fields arrived as strings with thousands separators (e.g., `"1,102"`), strip commas first:
  ```sql
  REPLACE(gdp_text, ',', '')::numeric
  ```
  or
  ```sql
  CAST(REPLACE(gdp_text, ',', '') AS DECIMAL(38,6))
  ```

## Technical Details

- **Database:** PostgreSQL (ANSI-SQL friendly; works with MySQL 8.0+/MariaDB 10.2+ and SQLite 3.25+ with minor changes)
- **Analysis Tools:** PostgreSQL, DBeaver / DataGrip, Jupyter (optional)
