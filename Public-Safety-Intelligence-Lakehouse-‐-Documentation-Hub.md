Welcome to the official technical documentation wiki for the **Public-Safety-Intelligence-Lakehouse** project. This space provides an in-depth breakdown of the architecture, data modeling decisions, engineering challenges resolved, and the comprehensive data dictionary.


## Navigation & Core Sections

* **[Architecture Overview](#architecture-overview)**: Deep dive into the Medallion Architecture and Delta Lake implementation.
* **[Data Modeling & Star Schema](#data-modeling--star-schema)**: Dimensional design principles and entity relationships.
* **[Key Engineering Solutions](#key-engineering-solutions)**: Resolving homonym collisions and Delta metadata management.
* **[Data Dictionary](#data-dictionary)**: Detailed specifications of the Gold analytical tables.


## Architecture Overview

The pipeline leverages a modern **Lakehouse architecture** implemented on **Databricks**, ensuring reliable ACID transactions, scalable processing via Apache Spark, and optimized analytical querying.

1. **Bronze Layer (Ingestion):** Raw data ingestion from multiple heterogeneous public endpoints (SINESP crime records, IBGE demographics/GDP, SENATRAN vehicle fleet, and UNDP/Ipea IDH metrics) preserving original formats with zero early transformations.
2. **Silver Layer (Sanitization & Standardization):** 
   - Strict string sanitization and text normalization.
   - Elimination of trailing whitespaces, special characters, and lowercase/uppercase inconsistencies.
   - Robust composite key formation to guarantee referential integrity.
3. **Gold Layer (Analytical Intelligence):**
   - **`gold_public_safety_macro`**: Fact table aggregating normalized rates per 100k inhabitants and fleet units.
   - **`gold_advanced_analytics_intelligence`**: Machine learning and statistical engine calculating Z-Scores, Social & Criminal Vulnerability Indexes (IVSC), and economic tiers.


## Data Modeling & Star Schema

The consumption layer is modeled around a **Star Schema** to optimize reporting performance in tools like Power BI:
- **Dimension Tables:** Municipalities, states, economic tiers, and demographic profiles.
- **Fact Tables:** Centralized safety metrics (`total_occurrences`, `crime_rate_per_100k`, `theft_rate_per_1k_fleet`) linked directly to dimensional keys.


## Key Engineering Solutions

### 1. Resolving Homonym Collisions (Composite Keys)
* **The Challenge:** Multiple Brazilian municipalities share identical names across different states (e.g., *Paraíba do Sul* in RJ vs. generic naming conflicts). Standard grouping by municipal name alone introduces severe cartesian product inflation and data duplication during multi-source joins (IBGE vs. SINESP).
* **The Solution:** Implementation of a strict composite key structure combining `municipality_name_clean` and `state_code` across all Silver and Gold pipelines, guaranteeing absolute uniqueness and flawless integration.

### 2. Handling Delta Metadata Mismatches
* **The Challenge:** Schema evolution and table overwrites in Delta Lake frequently trigger `[DELTA_METADATA_MISMATCH]` errors when column definitions shift across iterative pipeline runs.
* **The Solution:** Implemented controlled table drops (`DROP TABLE IF EXISTS`) combined with clean `.mode("overwrite").saveAsTable()` executions to refresh Delta metadata safely.


## Data Dictionary

### Table: `gold_public_safety_macro`
| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `municipality_name_clean` | String | Sanitized municipal name (uppercase, unaccented). |
| `state_code` | String | Two-letter state abbreviation (UF). |
| `total_occurrences` | Long | Aggregated sum of public safety incidents. |
| `crime_rate_per_100k` | Float | Normalized crime rate per 100,000 inhabitants. |
| `theft_rate_per_1k_fleet` | Float | Vehicle theft rate normalized per 1,000 fleet units. |

### Table: `gold_advanced_analytics_intelligence`
| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `crime_z_score` | Float | Statistical anomaly score relative to state-level crime variance. |
| `ivsc_score` | Float | Social & Criminal Vulnerability Index (weighted crime + inverted IDH). |
| `economic_tier` | String | Categorical economic segmentation (`High`, `Medium`, `Emerging`). |