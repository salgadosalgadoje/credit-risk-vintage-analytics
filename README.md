# Credit Risk & Vintage Analysis Pipeline

End-to-end credit risk analytics for consumer origination: a Kimball star schema, quarterly cohort vintage modeling, and an executive BI layer that turns historical loan performance into origination, loss, and return decisions.

![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Polars](https://img.shields.io/badge/Polars-2.2-CD7925?logo=polars&logoColor=white)
![Pydantic v2](https://img.shields.io/badge/Pydantic-v2-E92063?logo=pydantic&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-DAX-F2C811?logo=powerbi&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

## Executive Overview & Business Problem

Consumer credit portfolios fail quietly when origination quality is judged on volume and coupon, and loss is measured only after the fact. This pipeline converts more than 2.2 million historical LendingClub loans (`2007–2018Q4`) into a governed warehouse so risk and finance can answer five questions on the same grain:

- **Origination quality.** Which grades, terms, and vintages entered the book, and at what exposure.
- **Default Rate / Charge-Off.** How often a cohort reaches default or charge-off as months on book increase.
- **Loss given default (LGD).** How much of the defaulted balance is not recovered.
- **Net return (ROI).** Whether the yield collected still covers credit loss for that cohort.
- **Vintage deterioration.** How quarterly origination cohorts age, so a weakening book is visible before it dominates the portfolio.

The LendingClub extract stays local. It is larger than 1.5 GB and is excluded from Git. Only the dimensional model, the KPI contract, and the BI definitions are versioned.

## Executive Findings & Key Portfolio Metrics

The warehouse and Power BI report cover `2,260,668` LendingClub loans originated from `2007–2018Q4`, including `1,348,099` matured loans and `$34.00B` in total funded volume. The matured portfolio is evaluated using the shared Fully Paid, Charged Off, and Default status definition.

### Baseline Matured Portfolio (0.0% Shock)

| Matured Default Rate | LGD | Matured ROI | Matured Expected Loss |
| ---: | ---: | ---: | ---: |
| 19.98% | 64.03% | 2.58% | $2.48B |

Expected Loss is computed on matured funded volume (Matured Funded × Matured Default Rate × LGD), not on the `$34.00B` total funded volume. With PostgreSQL unavailable, Matured Funded is estimated at `~$19.40B` (`$500.55M` Matured Net Profit ÷ `2.58%` Matured ROI).

### Risk Segmentation

Loan counts below cover the full portfolio; risk and return rates are weighted matured metrics.

| Risk segment | Loans | Matured Default Rate | LGD | Matured ROI |
| --- | ---: | ---: | ---: | ---: |
| Prime (A–B) | 1,096,584 | 10.64% | 56.29% | 5.20% |
| Near-Prime (C–D) | 974,477 | 25.18% | 64.00% | 1.61% |
| Subprime (E–G) | 189,607 | 40.80% | 70.90% | -3.10% |

### Statistical Validation

The [src/risk_stats.py](src/risk_stats.py) chi-square test across `1,348,099` matured loans confirms that risk tier significantly discriminates default (`p < 0.001`, Cramér's V = `0.245`).

The script also implements Welch's t-test and Mann–Whitney U for defaults versus fully paid loans, one-way ANOVA and Kruskal–Wallis tests across grades A–G, and 95% Wilson confidence intervals for matured default rates by risk segment.

### Vintage Cohort Integrity

The warehouse vintage matrix contains `161` strictly monotonic cohorts and `9,821` cohort × months-on-book rows, representing `2.23M` initial cohort loans. Cumulative default reaches `5.13%` at MOB 12, `9.53%` at MOB 24, and `11.44%` at MOB 36; cumulative loss reaches `7.66%` at MOB 36.

### What-If Stress Scenario

At a `+25.0%` Default Rate Shock and `+10.0%` LGD Shock, Stressed Default Rate rises to `24.98%` and Stressed LGD to `70.43%`. Expected Loss increases from `$2.48B` to `$3.41B`, while Projected ROI falls from `2.58%` to `-2.22%`, pushing Grade C into negative ROI.

## Architecture & Tech Stack

| Layer | Responsibility | Stack |
| --- | --- | --- |
| Data warehouse | Conformed dimensions and a loan-performance fact on PostgreSQL, isolated per environment | PostgreSQL 16 on Docker, database `credit_risk_dw` |
| Ingestion and data contracts | Columnar read of the raw extract, row-level validation, and an idempotent load path | Polars, Pydantic v2, SQLAlchemy 2, psycopg 3 |
| Statistical analytics | Cohort curves, default and charge-off rates, and tests that the vintage matrix is internally consistent | SciPy, NumPy |
| Executive BI | Measures, scenario levers, and row-level access for risk and finance audiences | Power BI with DAX, What-If parameters, and RLS |

```text
accepted_2007_to_2018Q4.csv          local only, not in Git
        │
        ▼
Polars + Pydantic v2                contract checks before any write
        │
        ▼
PostgreSQL 16 (Docker)              Kimball star schema
        ├── KPI views               Default Rate, Charge-Off, LGD, ROI
        └── Vintage matrix          quarterly cohort × months on book
                │
                ├── SciPy           statistical tests on cohort curves
                └── Power BI        DAX measures, What-If, RLS
```

[`src/config.py`](src/config.py) is the only configuration entry point. Pydantic Settings reads `.env` and builds a `postgresql+psycopg` SQLAlchemy URI.

## Power BI Dashboard & Semantic Model

The interactive report is in [powerbi/Credit_Risk_Analytics.pbix](powerbi/Credit_Risk_Analytics.pbix); its DAX measures, What-If parameters, and RLS definitions are documented in [powerbi/dax_measures.md](powerbi/dax_measures.md).

### 1. Executive Portfolio Overview

Portfolio scale, matured risk and return, and headline exposure metrics provide an executive view of the historical book.

![Executive Portfolio Overview](docs/screenshots/01_executive_overview.png)

### 2. Vintage Cohort Analysis (MOB 0–60)

Quarterly cohort curves show cumulative defaults and loss by months on book, making deterioration visible as vintages mature.

![Vintage Cohort Analysis](docs/screenshots/02_vintage_cohort_analysis.png)

### 3. Borrower Risk Profile & What-If Stress Simulator

Fact-backed visuals support RLS across `Regional_Analyst`, `Prime_Portfolio_Manager`, and `Subprime_Portfolio_Manager`; the unsegmented `vw_borrower_risk_profile` view is excluded to avoid exposing data outside the secured grain.

![Borrower Risk Profile and What-If Stress Simulator](docs/screenshots/03_stress_testing_rls.png)

### 4. Kimball Star Schema & Semantic Model

The model uses active `issue_date_key` and inactive `last_pymnt_date_key` role-playing date relationships, with hidden `risk_segment_order` / `income_tier_order` sort keys, an isolated pre-aggregated `vw_vintage_cohort_matrix`, a dedicated `_Measures` table, and disconnected What-If parameter tables.

![Kimball Star Schema Model](docs/screenshots/04_star_schema_model.png)

## Repository Structure

```text
credit-risk-vintage-analytics/
├── data/
│   └── raw/
│       └── .gitkeep                 # keeps the folder; the LendingClub CSV is gitignored
├── sql/
│   ├── 01_ddl_star_schema.sql       # Kimball star schema DDL
│   ├── 02_kpi_views.sql             # portfolio KPI views
│   └── 03_vintage_analysis.sql      # quarterly vintage / months-on-book matrix
├── src/
│   ├── __init__.py
│   ├── config.py                    # Pydantic v2 settings and SQLAlchemy URI
│   ├── download_data.py             # idempotent LendingClub download via kagglehub
│   ├── etl_load.py                  # idempotent load with Pydantic contracts
│   └── risk_stats.py                # cohort loss and vintage statistics
├── powerbi/
│   ├── Credit_Risk_Analytics.pbix   # executive Power BI dashboard and semantic model
│   └── dax_measures.md              # DAX, What-If, and RLS semantic layer
├── docs/
│   ├── data_dictionary.md           # grain, keys, and KPI definitions
│   └── screenshots/
│       ├── 01_executive_overview.png
│       ├── 02_vintage_cohort_analysis.png
│       ├── 03_stress_testing_rls.png
│       └── 04_star_schema_model.png
├── tests/
│   ├── __init__.py
│   └── test_data_integrity.py       # grain, contracts, and vintage consistency
├── .env.example                     # PostgreSQL and raw-path contract
├── .gitignore                       # blocks .env, the raw extract, and local caches
├── .gitattributes                   # routes the Power BI workbook through Git LFS
├── docker-compose.yml               # PostgreSQL 16 with a persistent volume
├── LICENSE                          # MIT License
├── requirements.txt
└── README.md
```

## Quickstart Guide (Local Setup)

Requirements: Git, Git LFS, Docker, Python 3.11 or newer, and Power BI Desktop for the final step.

1. Clone the repository and enter it.

   ```powershell
   git clone https://github.com/salgadosalgadoje/credit-risk-vintage-analytics.git
   cd credit-risk-vintage-analytics
   git lfs pull
   ```

   `powerbi/Credit_Risk_Analytics.pbix` is tracked with Git LFS. Without Git LFS, the checkout contains a small pointer file instead of the Power BI workbook.

2. Create the local environment file from the template. Set a real PostgreSQL password and `KAGGLE_API_TOKEN` (from [Kaggle API settings](https://www.kaggle.com/settings/api)) before the first download.

   ```powershell
   Copy-Item .env.example .env
   ```

3. Start PostgreSQL 16. The service listens on `localhost:5432`, creates `credit_risk_dw`, and stores data in the `postgres_data` volume. It is ready when `pg_isready` reports healthy.

   ```powershell
   docker compose up -d
   docker compose ps
   ```

4. Create the virtual environment and install dependencies.

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

5. Download the LendingClub extract. The command is idempotent: when `data/raw/accepted_2007_to_2018Q4.csv` already exists and is larger than 100 MB, it exits without calling Kaggle.

   ```powershell
   python -m src.download_data
   ```

   The CSV stays on disk only. `.gitignore` ignores `data/raw/*` and keeps `data/raw/.gitkeep`.

6. Apply the star-schema DDL to the `credit_risk_dw` database in the `postgres` Compose service.

   ```powershell
   Get-Content -Raw -Encoding UTF8 .\sql\01_ddl_star_schema.sql | docker compose exec -T postgres sh -c 'psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
   ```

7. Load the downloaded CSV into the warehouse. The ETL load is idempotent.

   ```powershell
   python -m src.etl_load
   ```

8. Create the analytical KPI views and the vintage cohort matrix.

   ```powershell
   Get-Content -Raw -Encoding UTF8 .\sql\02_kpi_views.sql | docker compose exec -T postgres sh -c 'psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
   Get-Content -Raw -Encoding UTF8 .\sql\03_vintage_analysis.sql | docker compose exec -T postgres sh -c 'psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
   ```

9. Run the statistical report and the automated integrity tests.

   ```powershell
   python -m src.risk_stats
   pytest -v
   ```

10. Open the Power BI report in Power BI Desktop.

   ```powershell
   Start-Process .\powerbi\Credit_Risk_Analytics.pbix
   ```

   The report uses Import mode and opens with its embedded snapshot once the workbook has been fetched through Git LFS. Select **Refresh** in Power BI Desktop to reload data from the local `credit_risk_dw` instance. Power BI Desktop is Windows-only; macOS/Linux users need a Windows environment to open the report.

On macOS or Linux, replace the copy and activation commands with `cp .env.example .env` and `source .venv/bin/activate`. For each SQL file above, feed the file to `psql` through the Compose service using bash redirection; for example:

```bash
docker compose exec -T postgres sh -c 'psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"' < sql/01_ddl_star_schema.sql
```

Use the same command with `sql/02_kpi_views.sql` and `sql/03_vintage_analysis.sql` for step 8.

## Implementation Roadmap

- [x] **Phase 1: Infrastructure & Data Governance [Completed]** — Dockerized PostgreSQL 16, secret and raw-data git rules, Pydantic settings, and the project scaffold.
- [x] **Phase 2: Kimball Star Schema DDL [Completed]** — conformed dimensions and the loan-performance fact in [sql/01_ddl_star_schema.sql](sql/01_ddl_star_schema.sql).
- [x] **Phase 3: Idempotent ETL & Pydantic Validation [Completed]** — Polars extract, loan-level contracts, and a repeatable load into `credit_risk_dw`.
- [x] **Phase 4: KPI Views & Vintage Cohort SQL [Completed]** — Default Rate, Charge-Off, LGD, ROI, and the quarterly vintage matrix in [sql/02_kpi_views.sql](sql/02_kpi_views.sql) and [sql/03_vintage_analysis.sql](sql/03_vintage_analysis.sql).
- [x] **Phase 5A: Statistical Testing & Power BI Semantic Layer [Completed]** — SciPy hypothesis tests, automated PostgreSQL integrity tests, the [docs/data_dictionary.md](docs/data_dictionary.md), DAX measures, What-If scenarios, and RLS definitions.
- [x] **Phase 5B: Power BI Executive Dashboard, What-If & RLS [Completed]** — Publish-ready executive report pages, stress simulator, RLS-aware visuals, and the documented Kimball semantic model.

All implementation phases are complete.

## Phase 5A: Statistical Findings

The following results are from the deployed warehouse (`2,260,668` total loans) and the `1,348,099` loans with matured performance statuses. They are descriptive and inferential findings on the historical LendingClub portfolio, not causal estimates.

- **Risk segment and default are associated:** Pearson's chi-square is `80,967.18` with 2 degrees of freedom (`p < 0.001`); Cramér's V is `0.245`.
- **Matured default rates rise by segment:** Prime `10.64%` (95% Wilson CI `10.57%–10.72%`, n=`628,295`), Near-Prime `25.18%` (`25.07%–25.30%`, n=`583,980`), and Subprime `40.80%` (`40.54%–41.06%`, n=`135,824`).
- **Loss severity also rises by segment:** portfolio LGD is Prime `56.29%`, Near-Prime `64.00%`, and Subprime `70.90%`.
- **The tested distributions differ across outcomes and grades:** Welch/Mann–Whitney comparisons of FICO, DTI, and interest rate between defaults and fully paid loans, and ANOVA/Kruskal–Wallis comparisons of DTI and interest rate across grades A–G, all return `p < 0.001`.

Run the statistical report with `python -m src.risk_stats`. Run the PostgreSQL 16 integration suite with `pytest -v`; [tests/test_data_integrity.py](tests/test_data_integrity.py) checks the deployed schema, loan volume and ranges, segment risk ordering, vintage monotonicity, and the statistical report's p-values and Wilson intervals.

## License

This project is licensed under the [MIT License](LICENSE).
