# Monetary Policy Interest Rate Correlation for Metal Commodities and Semiconductor Supply Chains Modelling

**Live:** [mp-commodities-corr.web.app](https://mp-commodities-corr.web.app)

A serverless GCP application that (i) ingests and tags monetary-policy and commodity news for every economy, and (ii) estimates lagged partial correlations and OLS fits between policy-rate changes (nominal and real) and sector valuations. Controls are selected empirically per pair. Tagging is rules-first, with batched LLM refinement. The system runs entirely within GCP's Always Free tier.

| Scope | Value |
| --- | --- |
| Sectors | copper, lithium, nickel, rare earths, cobalt, semiconductors (industrial/supply-chain; precious metals excluded as safe-haven assets with different transmission) |
| Countries | 218 economies (World Bank list + Taiwan) for news and macro controls; 59 with a BIS policy-rate series (38 BIS areas + 21 euro members) |
| Country/sector pairs | 1,308 (all × all); 351 with estimable results; 13 featured producer pairs (e.g. CL/copper, CD/cobalt, TW/semiconductors) |
| Candidate controls | 7 (FDI, CPI, GDP growth, unemployment, trade balance, REER, gov. debt % GDP) |
| Lag sweep | t, t+1, t+2, t+3 (monthly) |
| Active RSS feeds | 11 verified (central banks, commodity and semiconductor trade press) |
| Specifications per batch | 1,308 pairs × 2 rate bases × 2 targets → 940 estimable results (production) |

---

## Stack

| Layer | Tools |
| --- | --- |
| Ingestion | `feedparser`, BIS / World Bank WDI / FRED / Pink Sheet APIs, `yfinance`; Cloud Functions + Cloud Scheduler |
| NLP tagging | Deterministic dictionary tagger (`etl/rule_tagger.py`) for every article; Gemini Flash batch refinement: `gemini-flash-latest`, falling back to `gemini-flash-lite-latest` (20 articles/call, `response_schema`-constrained JSON, temperature 0.1). Panel interpretations also use `gemini-flash-latest`. Both are Google's rolling aliases, so newer Flash versions arrive without code changes (two weeks' notice), on the free tier |
| Statistics | Two engines via `STATS_ENGINE`: NumPy/SciPy closed-form kernels (default) or Pingouin (reference); identical to 3.1e-15 across 928 local results |
| ML (notebooks) | scikit-learn: ridge, lasso, elastic net, SVR/SVC, k-NN, random forest, histogram gradient boosting, MLP, logistic regression, Gaussian naive Bayes |
| Distributed (opt-in) | Apache Spark 3.5 (`groupBy().applyInPandas`) |
| Storage | BigQuery star schema (prod) / DuckDB, same DDL and SQL (dev); GCS raw cache, 30-day lifecycle |
| Serving | FastAPI on Cloud Run (main + separate export service: CSV/XLSX/PDF via `openpyxl`, `reportlab`) |
| Frontend | Single static page, no CSS framework: light overview dashboard in Google Sans with square-edged panels (trend panels with KPI tiles and hand-drawn SVG step charts, a tab rail, ranked lists sliceable by commodity, a findings card), native `<dialog>`, Leaflet world map (all 218 economies; correlation or hike-probability layer), Firebase Hosting |
| IaC / CI | Terraform, Cloud Build, GitHub Actions |

---

## Architecture

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'curve': 'step'}, 'themeVariables': {'primaryColor': '#ffffff', 'primaryBorderColor': '#000000', 'primaryTextColor': '#000000', 'lineColor': '#000000', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#000000', 'clusterBkg': '#ffffff', 'clusterBorder': '#000000', 'edgeLabelBackground': '#ffffff', 'attributeBackgroundColorOdd': '#ffffff', 'attributeBackgroundColorEven': '#ffffff'}}}%%
flowchart TD
    A1["Article RSS feeds<br/>central banks, trade press"]
    A2["Macro indicator sources<br/>BIS, World Bank WDI, FRED"]
    A3["Market data<br/>World Bank Pink Sheet, Yahoo Finance"]
    B["Cloud Scheduler"]
    C1["Cloud Functions<br/>ingest_feeds.py"]
    C2["Cloud Functions<br/>ingest_macro_indicators.py"]
    C3["Cloud Functions<br/>ingest_market_data.py"]
    D["Cloud Storage<br/>raw JSON cache"]
    E["Cloud Functions<br/>extract_and_tag.py: rules, then Gemini batches"]
    F["BigQuery<br/>star schema"]
    G["Cloud Run job<br/>correlation_regression.py"]
    H["Cloud Run API<br/>aggregates and correlation results"]
    I["Firebase Hosting<br/>map and correlation panel"]

    A1 --> B
    A2 --> B
    A3 --> B
    B --> C1 --> D --> E --> F
    B --> C2 --> D
    B --> C3 --> D
    F --> G --> F
    F --> H --> I
```

| Job | Trigger | Output |
| --- | --- | --- |
| `etl/ingest_feeds.py` | Scheduler, 3×/day | Feeds fetched concurrently (8 threads), SHA-256(URL)-deduplicated raw JSON → GCS |
| `etl/extract_and_tag.py` | GCS object-finalize | Pass 1: every article rule-tagged and written (`tagger='rules'`). Pass 2: queued articles refined newest-first by Gemini, 20 per call, ≤15 calls/day, overwriting with `tagger='llm'` |
| `etl/ingest_macro_indicators.py` | (bundled below) | 12 bulk requests cover all countries: BIS ×3, WDI ×6, FRED ×3 (daily series fetched as monthly averages). The latest finished month comes provisionally from BIS daily policy rates (flagged `is_interpolated`) until the monthly figure is published |
| `etl/ingest_macro_indicators.py` + `ingest_market_data.py` | Scheduler, monthly (one combined function, which keeps the job count within the 3-job free tier) | `fact_macro_indicator`, `fact_commodity_price`, `fact_equity_valuation` |
| `analysis/correlation_regression.py` → `analysis/forecast.py` | Scheduler, monthly (one Cloud Run job, 2 vCPU / 2 GiB) | Append-only `fact_correlation_result` with BH *q*-values, then `fact_hike_forecast` (per-country next-month hike probability) |

**Feed reliability.** Production stored 0 articles from launch to 2026-10-19, with 5,350 queued. Three causes:
- Every Gemini call failed with `503 UNAVAILABLE` (free-tier overload), and failed attempts still consumed the 15-call daily budget.
- Extraction made one call per article, while ingest fetches ~445 a day.
- RFC-822 `published` strings ("Thu, 16 Jul 2026 …") were invalid for the `TIMESTAMP` column, and `date_key = published[:10]` produced "Thu, 16 Ju".

The fix: rules-first tagging so no article waits on quota, 20-article batches with model fallback, and ISO-8601 normalization at ingest and write. On 20 LLM-refined articles the rules agree on 100% of categories, 100% of country overlaps and 90% of sector sets.

**Coverage gaps (logged and skipped, never imputed):** Pink Sheet has spot prices only for copper and nickel among the six sectors. 159 economies (including TW, ZM, CD) have no BIS policy-rate series; they get macro controls and news tagging but no rate correlation. The euro-area ECB rate (BIS `XM`) is spliced onto each member from its adoption month, after its national central bank's series. Two feed categories (`world_bank_group`, `mnc_bank`) have no working public RSS and are marked `needs_research` in `etl/feeds.yaml`. `etl/mock_rss_server.py` simulates them for local volume testing.

---

## Data Model

Long-format `fact_macro_indicator` typed by `dim_indicator` means adding a control is a row insert plus a source adapter, with no schema migration. Multi-valued article→country/sector tags use bridge tables. `real_interest_rate` is derived (`policy_rate − cpi_inflation`). WDI annual series are forward-filled to monthly and flagged `is_interpolated`.

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'curve': 'step'}, 'themeVariables': {'primaryColor': '#ffffff', 'primaryBorderColor': '#000000', 'primaryTextColor': '#000000', 'lineColor': '#000000', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#000000', 'clusterBkg': '#ffffff', 'clusterBorder': '#000000', 'edgeLabelBackground': '#ffffff', 'attributeBackgroundColorOdd': '#ffffff', 'attributeBackgroundColorEven': '#ffffff'}}}%%
erDiagram
  DIM_SOURCE ||--o{ FACT_ARTICLE : publishes
  DIM_DATE ||--o{ FACT_ARTICLE : occurs_on
  DIM_DATE ||--o{ FACT_MACRO_INDICATOR : occurs_on
  DIM_DATE ||--o{ FACT_COMMODITY_PRICE : occurs_on
  DIM_DATE ||--o{ FACT_EQUITY_VALUATION : occurs_on
  DIM_INDICATOR ||--o{ FACT_MACRO_INDICATOR : types
  DIM_COUNTRY ||--o{ FACT_MACRO_INDICATOR : reports
  DIM_COUNTRY ||--o{ BRIDGE_ARTICLE_COUNTRY : maps
  DIM_SECTOR ||--o{ FACT_COMMODITY_PRICE : prices
  DIM_SECTOR ||--o{ FACT_EQUITY_VALUATION : values
  DIM_SECTOR ||--o{ BRIDGE_ARTICLE_SECTOR : maps
  DIM_SECTOR ||--o{ FACT_CORRELATION_RESULT : concerns
  DIM_COUNTRY ||--o{ FACT_CORRELATION_RESULT : concerns
  DIM_COUNTRY ||--o{ FACT_HIKE_FORECAST : forecasts
  FACT_ARTICLE ||--o{ BRIDGE_ARTICLE_COUNTRY : tagged
  FACT_ARTICLE ||--o{ BRIDGE_ARTICLE_SECTOR : tagged

  DIM_SOURCE {
    string source_id PK
    string source_name
    string source_type
    string home_country_code
  }
  DIM_COUNTRY {
    string country_code PK
    string country_name
    string region
  }
  DIM_SECTOR {
    string sector_id PK
    string sector_name
    string sector_category
  }
  DIM_DATE {
    string date_key PK
    date full_date
    int year
    int month
    int quarter
  }
  DIM_INDICATOR {
    string indicator_id PK
    string indicator_name
    string unit
    string source_name
    boolean is_derived
  }
  FACT_ARTICLE {
    string article_id PK
    string date_key FK
    string source_id FK
    string article_category
    string policy_subtype
    float sentiment_score
    string sentiment_target
    string source_url
    string policy_stance
    string tagger
  }
  FACT_INTERPRETATION {
    string cache_key PK
    string country_code
    string sector_id
    string rate_basis
    string target_variable
    string control_used
    string interpretation_text
    string model
    string source
    timestamp created_at
  }
  FACT_MACRO_INDICATOR {
    string record_id PK
    string date_key FK
    string country_code FK
    string indicator_id FK
    float value
    float value_change
  }
  FACT_COMMODITY_PRICE {
    string price_id PK
    string date_key FK
    string sector_id FK
    float price_index
    float price_change
    float production_volume_change
  }
  FACT_EQUITY_VALUATION {
    string valuation_id PK
    string date_key FK
    string sector_id FK
    float valuation_index
    float valuation_change
    string instrument_type
  }
  FACT_CORRELATION_RESULT {
    string result_id PK
    string country_code FK
    string sector_id FK
    string rate_basis
    string target_variable
    string control_set
    date date_range_start
    date date_range_end
    int lag
    float pearson_r
    float partial_r
    float p_value
    float r_squared
    float q_value_bh
    timestamp computed_at
  }
  FACT_HIKE_FORECAST {
    string forecast_id PK
    string run_id
    string country_code FK
    string as_of_month
    string target_month
    float hike_probability
    string model
    float cv_roc_auc
    float base_rate
    string drivers
    timestamp computed_at
  }
  BRIDGE_ARTICLE_COUNTRY {
    string article_id FK
    string country_code FK
  }
  BRIDGE_ARTICLE_SECTOR {
    string article_id FK
    string sector_id FK
  }
```

`fact_correlation_result` is append-only (`computed_at`), so estimates form a time series and exports are reproducible snapshots; `q_value_bh` is the Benjamini–Hochberg *q* within the run that produced the row. `fact_hike_forecast` stores one row per country per monthly run, repeating run-level quality metrics (walk-forward ROC-AUC, base rate, JSON drivers). `fact_interpretation` caches LLM output keyed by SHA-256 of all inputs.

---

## Methodology

### Specification

For pair *(c, s)*, rate basis *b* ∈ {nominal, real}, target *y* ∈ {equity valuation Δ, commodity price Δ} and lag *ℓ* ∈ {0..3}:

- **Baseline:** Pearson *r*(Δrate*ₜ*, Δy*ₜ₊ℓ*).
- **Control selection:** for each candidate *z*, the first-order partial correlation *r*<sub>xy·z</sub> = (*r*<sub>xy</sub> − *r*<sub>xz</sub>*r*<sub>yz</sub>) / √((1−*r*<sub>xz</sub>²)(1−*r*<sub>yz</sub>²)) is computed in O(*n*). The argmax |*r*<sub>xy·z</sub>| wins (ties → lower *p*). Zero-variance controls (undefined *r*<sub>xy·z</sub>) are excluded.
- **Reported partial *r*:** conditioned on {*z*\*, linear time trend}, from the precision matrix *P* = Σ⁺: *r* = −*P*<sub>xy</sub> / √(*P*<sub>xx</sub>*P*<sub>yy</sub>).
- **Fit:** OLS Δy ~ 1 + Δrate + *z*\*, reporting *R*².
- **Hypotheses:** H₀: ρ<sub>xy·z,trend</sub> = 0 against H₁: ρ ≠ 0 for every specification; α = 0.05 per test (`ALPHA`), Benjamini–Hochberg FDR at *q* < 0.05 across each batch run (`FDR_Q`). Parameters are named constants in `analysis/correlation_regression.py` and are documented in notebooks 02 and 03, whose forecasting hypotheses are Diebold–Mariano for magnitude and ROC-AUC against 0.5 and persistence for direction.
- **Inference:** two-sided *t*-test, *t* = *r*√(dof / (1−*r*²)), dof = *n* − *k* − 2.
- **Lag selection:** the ℓ maximizing |Pearson *r*|, with `MIN_OBS = 8`.

`/api/correlation` runs the same `run_one()` synchronously on any date window (≤ a few hundred rows). The optional `control` parameter pins *z*.

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'curve': 'step'}, 'themeVariables': {'primaryColor': '#ffffff', 'primaryBorderColor': '#000000', 'primaryTextColor': '#000000', 'lineColor': '#000000', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#000000', 'clusterBkg': '#ffffff', 'clusterBorder': '#000000', 'edgeLabelBackground': '#ffffff', 'attributeBackgroundColorOdd': '#ffffff', 'attributeBackgroundColorEven': '#ffffff'}}}%%
flowchart LR
    A["BigQuery<br/>macro + commodity price + equity valuation"]
    B["Bulk fetch (3 queries)<br/>pivot + join on date_key"]
    C["Control selection<br/>argmax |partial r| over 7 candidates"]
    D["Partial r (precision matrix)<br/>OLS R², t-test p"]
    E["Lag sweep<br/>t, t+1, t+2, t+3"]
    F["Best-fit result<br/>per pair / basis / target"]
    G["Append to<br/>fact_correlation_result"]

    A --> B --> C --> D --> E --> F --> G
```

### Identification notes

- **Nominal vs. real rate** are separate regressors. Schischke & Rathgeber (2025) document a sign reversal in the rate–commodity response between the pre-2008 and ZLB regimes. In a ZLB regime the nominal rate is near-constant while the real rate varies. Date-window filtering supports split-sample (pre/post-2008) tests directly.
- **Transmission channels** are tagged per article by the extractor (`mechanisms`). Each has a proxy regressor: cost of carry → `real_interest_rate`; USD channel → `usd_index`; portfolio substitution → `treasury_yield_10y`; extraction incentives → `production_volume_change` (metals only, currently NULL pending USGS ingest).
- **Caveats:** associations are not causal. The control/lag search over 7 × 4 specifications is a specification search, and *R*² values are in-sample. FRED global series (`country_code IS NULL`) do not enter country panels.
- **Multiplicity:** of 940 specifications (production batch), 248 (26.4%) have *p* < 0.05 against ~5% expected under the null. 53 survive Benjamini–Hochberg FDR at 5%, and 11 survive Bonferroni. Each result stores its q-value, and the panel badge reports FDR-robustness (`notebooks/02`, `pg.multicomp`). Most BH survivors are *real rate → nickel price at t+2* across euro members, which share one ECB rate, so they are not independent findings.

### Representative results (local warehouse, current batch)

| Pair | Basis → target | Control | Lag | *r* | partial *r* | *p* | *R*² |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PE/copper | real → equity | REER | t+1 | −0.249 | −0.254 | 0.006 | 0.063 |
| PE/copper | nominal → commodity | gov. debt | t+3 | −0.167 | −0.194 | 0.008 | 0.099 |
| CL/copper | real → equity | GDP growth | t+1 | −0.206 | −0.235 | 0.025 | 0.076 |
| JP/semis | real → equity | GDP growth | t+3 | 0.226 | 0.235 | 0.015 | 0.056 |
| AU/lithium | nominal → equity | gov. debt | t+3 | −0.181 | −0.186 | 0.049 | 0.079 |

Effect sizes are weak (|*r*| < 0.26). For AU/lithium, empirical control selection raises in-sample *R*² from 0.040 (FDI fixed) to 0.079.

### LLM layer

- **Rule tagger (all articles):** dictionary classifier (Loughran & McDonald, 2011; Apel & Blix Grimaldi, 2014). Countries are matched case-sensitively, longest first, over 218 names plus central banks, capitals and sector companies, with exclusion sentinels ("Latin America", "Bank of America"). Sector lexicons are atomized per commodity. Stance is hawkish − dovish term count; sentiment is (pos − neg)/(pos + neg). It tags 445 articles in ~0.4 s. Its main precision limit is generic policy vocabulary: tech-trade headlines mentioning "restrictions" can be tagged *market regulation*. LLM refinement corrects these, and the UI badges refined articles `LLM`.
- **LLM extraction (refinement):** category-first multi-label classification. `article_category` ∈ {monetary_policy, commodity_stocks} gates which fields are populated: `policy_subtype` for policy articles, atomized `sector_tags` for commodity articles. Also extracted: `country_codes`, `sentiment_score` ∈ [−1, 1], `policy_stance` ∈ {contractionary, expansionary, neutral} and `mechanisms`. Free-tier prompts may be used by Google for training; inputs are public news.
- **Interpretation (`/api/interpret`):** Gemini paraphrases only the active result's statistics (direction, |partial *r*| band 0.3/0.5, *p* vs 0.05, *R*², lag). Responses are SHA-256-cached. On failure the endpoint returns `503` and the frontend falls back to a deterministic rule-based summary.

### ML models (`notebooks/03_ml_forecasting.ipynb`)

Pooled panel: 9,117 country-months, 39 countries (euro area counted once), 42 features (6 lags × 7 indicator changes including FRED globals), 2006-07 to 2026-08. Validation is 5-fold walk-forward; hyperparameters come from an inner 3-fold `TimeSeriesSplit` grid.

| Task | Best | Benchmark | Others |
| --- | --- | --- | --- |
| Δpolicy-rate magnitude (RMSE) | random forest 0.908 (−1.5%; Diebold–Mariano *p* = 0.03, but MAE 0.178 vs 0.148) | no-change 0.922 | k-NN −0.3%, SVR +0.1%, HistGBM +0.1%, lasso +0.3%, ridge +9.1%, MLP +12.1% |
| Next-month hike (ROC-AUC; base rate 11.4%) | random forest 0.833 (bal. acc. 0.777) | persistence 0.625 | HistGBM 0.819, RBF-SVC 0.695, logistic 0.679, k-NN 0.599, naive Bayes 0.550 |

**In production:** the hike classifier runs monthly (`analysis/forecast.py`, after the correlation batch). It uses the same random forest with publication-lag-aware features (REER enters one month later, matching its BIS release) and stores per-country probabilities, the run's walk-forward ROC-AUC, the base rate and permutation-importance drivers in `fact_hike_forecast`. The UI shows these as a map layer and a panel section. scikit-learn ships only in the analysis image.

Policy direction is forecastable; magnitude is not, beyond a marginal gain. Tree ensembles dominate because rate cycles are regime-like and non-linear. SVMs cost the most compute (O(n²)) for less accuracy, and k-NN and naive Bayes fail on correlated, non-stationary lags. The MLP overfits, and LSTMs are not identifiable at *n* ≈ 230 months per country. Reinforcement learning has no applicable action/reward formulation. VAR/SVAR and local projections are the recommended next step for causal identification. `notebooks/02` also holds `LassoCV` joint control selection (α by `TimeSeriesSplit`).

---

## Performance & Cost

| Change | Effect (1,308 pairs unless noted) |
| --- | --- |
| Pingouin → closed-form NumPy/SciPy kernels (Pingouin kept as `STATS_ENGINE=pingouin`) | Compute 63.5 s → 17.7 s (3.6×), identical to 3.1e-15. Zero-variance controls are now excluded under both engines; Pingouin's pseudo-inverse had returned the raw *r* for them, letting a constant "control" win selection |
| Control selection: per-candidate `DataFrame.dropna` → NumPy masks over arrays extracted once per lag | Batch 9.2 s → 4.5 s (2.0×), bit-identical results; profiling showed 72% of runtime in pandas overhead and 11% in the maths, so C++ or GPU kernels would not help (the maths already runs in OpenBLAS, and scikit-learn's forests in Cython/C++) |
| API cold start: startup CPU boost, request-based CPU, `scipy.special` instead of `scipy.stats`, one-instance wake-up before parallel fetches; loading skeletons in place of a wait notice | First response after idle 13–17 s → 9.5–11.2 s (production logs); the remainder is container start for the 270 MB image |
| BigQuery reads via the Storage Read API (`google-cloud-bigquery-storage`, Arrow streams) instead of paginated REST JSON | Full macro table (528,877 rows) 15.7 s → 2.3 s (6.8×) |
| Analysis job reads the macro table once and shares it between the correlation batch and the forecast; remaining queries run concurrently on threads | One full-table read per run instead of two, with identical results |
| Analysis image installs only what the job imports (`requirements-analysis.txt`: no API server, feed/LLM/export libraries or DuckDB) | Dependencies 74 → 42 packages (635 MB → 527 MB); image 287 MB → 215 MB. With the two rows above, the production job runs in 142 s instead of 197–248 s (correlation phase 49 s → 16 s) |
| Feed ingest fetches the 11 feeds concurrently (threads; each fetch is a network wait) | 8.3 s → 1.2 s |
| Per-pair queries → one bulk fetch, pivot per country | 3 warehouse queries per batch instead of 3 per pair; panel build 25.2 s → 1.9 s |
| Macro ingest: per-country → bulk all-country requests | ~120 → 11 HTTP requests; 504k rows across 216 countries in 6.6 s; vectorized annual→monthly expansion (`merge_asof`) |
| Article tagging: 1 LLM call/article → rules + 20-article batches | 15 → 300 LLM-refined articles/day within the same quota; 100% of articles tagged immediately |
| API TTL caches (`PANEL_CACHE_TTL_S`, 3600 s) on panels and `/api/pairs` | Repeat requests skip the warehouse (local: 71 ms → 20 ms) |
| `requirements-notebooks.txt` split | Pingouin, statsmodels, scikit-learn, matplotlib, seaborn and JupyterLab stay out of Cloud Run images and Cloud Function packages (Artifact Registry free tier: 0.5 GB) |
| Spark runner (`analysis/spark_job.py`, opt-in) | Identical results; 12.7 s on `local[*]` (8 cores) vs 18.4 s pandas. A 1-vCPU Cloud Run job gains nothing, so Spark pays off only on a multi-core cluster (Dataproc Serverless, which is billed) |

### Cost model: what is hardcoded, what is fitted, what runs where

| Layer | Approach | Why | GCP cost |
| --- | --- | --- | --- |
| Article tagging | Hardcoded lexicons (rules) first; LLM refines | Deterministic, auditable, zero marginal cost; the LLM adds nuance only where quota allows | Gemini free tier (≤15 calls/day); Cloud Functions free tier. At current volume (~3M input / 1.4M output tokens a month), paid Flash would cost about $7.50/month ($15 from 2027) and Pro, which has no free tier, about $23 (Google pricing, Nov 2026) |
| Statistical inference | Closed-form estimators, no tuning; only lag (0–3) and one control selected empirically | Small monthly samples favour low-variance estimators; closed forms are exact and cheap | One monthly Cloud Run job (seconds of vCPU) |
| Forecasting / classification | Fitted models with time-series-CV hyperparameter search | Only where it measurably beats a benchmark (direction: AUC 0.83 vs 0.63); magnitude models stay notebook-only | Hike classifier: one monthly fit in the existing analysis job (~1 min of 2 vCPU, inside Cloud Run's free tier); scikit-learn only in the analysis image |
| Constants | Hardcoded: `MIN_OBS = 8`, \|r\| bands 0.3/0.5, α = 0.05, budget 15/day, batch 20, TTL 3600 s | Conventions or quota arithmetic, not learnable from the data | None |
| Storage / serving | BigQuery (partitioned `fact_article`), bulk MERGE, API TTL caches, Firebase static hosting | Fewer queries; static assets off Cloud Run | Within 10 GB storage / 1 TB query / 2M Cloud Run requests free quotas |

Free-tier constraints honoured: 3 Scheduler jobs, 120 Cloud Build min/day, 10 GB BigQuery storage, 0.5 GB Artifact Registry (slim multi-stage images, cleanup policy), and the Gemini daily quota.

---

## API

| Endpoint | Parameters | Returns |
| --- | --- | --- |
| `GET /api/countries` | `start_date`, `end_date` | Per-country article count and mean sentiment (choropleth) |
| `GET /api/correlation` | `country`, `sector`, `rate_basis`, `target`, `control?`, `start_date`, `end_date` | *r*, partial *r*, *p*, BH *q* (request swapped into the batch family), *R*², lag, control used |
| `GET /api/interpret` | correlation inputs + statistics | Cached LLM interpretation, or `503` |
| `GET /api/articles` | `country`, `sector`, `article_category`, dates | Tagged articles incl. `tagger` (`rules`/`llm`); the UI falls back to worldwide when a country has none |
| `GET /api/pairs` | None | Pairs with results and their latest *r*/*p* per basis × target (map colouring) |
| `GET /api/geo` | None | Name, region, coordinates for all 218 economies |
| `GET /api/series` | `country`, `sector` | Monthly levels for the trend charts: nominal policy rate, real interest rate, sector equity-valuation and commodity-price indexes |
| `GET /api/forecast` | None | Latest hike-probability run: per-country *P*(hike next month), walk-forward ROC-AUC, base rate, drivers |
| `GET /api/export` | `scope`, `format` ∈ {csv, xlsx, pdf}, filters | File of the current filtered view (separate Cloud Run service) |

A four-step guide opens on a first visit and from the **Guide** switch in the title bar (`?guide=off` skips it). Frontend deep links: `?country=US&sector=semiconductors` opens a pair, `?layer=hike` opens the forecast map layer, and `?api=` overrides the backend.

All query values are allowlist-validated before reaching SQL. Empty states render "No results found." without exposing internals.

---

## Running Locally

```
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements-notebooks.txt   # runtime + notebook deps (make setup)
cp .env.example .env                         # GEMINI_API_KEY optional (rules-only without it); FRED_API_KEY optional

make seed ingest-feeds extract ingest-macro ingest-market analyze   # or: make all-local
STATS_ENGINE=pingouin make analyze           # same batch on the Pingouin reference engine
make api            # :8000
make export-api     # :8001
make frontend       # :5500 (?api= overrides backend URL)
make forecast       # hike probabilities only (make analyze runs it after the batch)

make mock-rss && make ingest-feeds-local     # synthetic RSS volume (USE_LOCAL_FEEDS=true; never in prod)
pip install -r requirements-spark.txt && make analyze-spark   # opt-in Spark path; needs JDK 17
```

`DB_BACKEND=duckdb` (default, `data/warehouse.duckdb`) or `bigquery` (+ `GOOGLE_CLOUD_PROJECT`, `BQ_DATASET`).

---

## Project Structure

```
common/     schema.py (DDL + migrations), db.py (DuckDB/BigQuery switch), countries.py (218 economies, euro dates),
            seed.py (dimensions, all pairs, 13 featured)
etl/        feeds.yaml, ingest_feeds.py, rule_tagger.py, extract_and_tag.py, ingest_macro_indicators.py,
            ingest_market_data.py, mock_rss_server.py, feeds.local.yaml
analysis/   correlation_regression.py (batch + kernels + BH q-values), forecast.py (hike classifier), spark_job.py (opt-in Spark),
            interpret.py (LLM interpretation + cache), Dockerfile
api/        main.py (FastAPI), export.py (CSV/XLSX/PDF service), Dockerfile, Dockerfile.export
frontend/   index.html (Leaflet world map with correlation / hike layers, findings, forecast, article feed)
images/     README demo screenshots (production data)
infra/      Terraform (BigQuery, Functions, Cloud Run, Scheduler, Firebase, budget), Cloud Build
notebooks/  01_etl_pipeline.ipynb (ingest, tagging, rules-vs-LLM agreement)
            02_correlation_regression.ipynb (engines cross-check, diagnostics, Lasso, FDR correction)
            03_ml_forecasting.ipynb (model zoo, Diebold–Mariano, sentiment classifier, production forecaster)
```

Production inference and tagging live in `.py` modules, because Cloud Functions and Cloud Run jobs execute modules, not notebooks. Notebooks import those modules and add the exploratory ML models. Each notebook ends with APA 7 references.

---

## Demo

Screenshots of [mp-commodities-corr.web.app](https://mp-commodities-corr.web.app), taken 2026-12-30 against production data. Desktop views at 1440 px, the mobile view at a true 390 px viewport.

**Dashboard: US/semiconductors** ([`?country=US&sector=semiconductors`](https://mp-commodities-corr.web.app/?country=US&sector=semiconductors)). Two trend panels, each with KPI tiles and a 24-month step chart against the year before (dashed): the policy rate (nominal or real) with its 12-month change and next-month hike probability, and the sector index (equity or commodity) with partial *r*, *q* and its 12-month change. Below, a tab rail (Correlation, Hike probability), a ranked list with commodity chips and the world map, then the Findings card and the news section. Markers cover all 218 economies; colour is the sign of *r* for the active basis × target, and size is tagged-article volume.

![Dashboard overview](images/01-dashboard-overview.png)

**Hike probability** ([`?layer=hike`](https://mp-commodities-corr.web.app/?layer=hike)). Top 10 *P*(policy-rate hike in Dec 2026) from the random-forest classifier, on a single-hue map ramp; euro members share the ECB forecast, so they form one row. With **All**, the right column is the multiple of the 11% base rate; with a commodity chip (copper shown), it is that commodity's *r* with the policy rate in each country (member mean for the euro row). The correlation list slices the same way.

![Hike-probability view](images/02-hike-probability-map.png)

**Trend panels.** KPI tiles over 24-month step charts; the dashed line is the same months a year earlier.

![Trend panels](images/04-hike-forecast.png)

**Findings.** A separate card for the selected pair: *r*, partial *r*, *p*, Benjamini–Hochberg *q* across 940 tests, *R*² and best-fit lag beside the Gemini interpretation, with CSV, XLSX and PDF downloads.

![Findings](images/03-correlation-panel.png)

**News.** A separate section below the location row: monetary-policy articles for the selected country and commodity-stock articles for the selected country and sector (each tab falls back to worldwide when none are tagged), each showing only the publisher and publication date under the title.

![News section](images/05-news-feed.png)

**Onboarding guide.** Four steps open on a first visit; the **Guide** switch at the top right shows or hides it.

![Onboarding guide](images/07-onboarding-guide.png)

<p align="center"><img src="images/06-mobile.png" alt="Mobile view at 390 px" width="320"><br><em>Mobile (390 px): panels stack, the tab rail scrolls sideways</em></p>

---

## Technical Contributions

- **Data engineering.** Built a serverless GCP ETL (Cloud Functions, Cloud Scheduler, Cloud Storage → BigQuery star schema, DuckDB for local dev) covering **218 economies**. Macro ingestion was refactored from ~120 per-country calls to **12 bulk API requests** (BIS, World Bank WDI, FRED), holding **529K deduplicated indicator rows**. Policy-rate coverage grew from 11 to **59 countries** (38 BIS policy-rate areas, with the ECB rate spliced onto euro members from each adoption date), and BIS daily rates fill the latest month before the monthly series is published.
- **NLP pipeline.** Restored a news feed that had stored **0 of 5,350** queued articles with a rules-first dictionary tagger plus batched Gemini refinement (20 articles/call, model fallback). Result: **6,977 articles tagged across 103 countries** (4,060 refined by Gemini, newest first) and **20× LLM throughput** (15 → 300 articles/day) within the same free quota. Rules agree with the LLM on 100% of categories and 90% of sector sets.
- **Statistical inference.** Tests whether policy-rate changes predict sector valuations: H₀ of zero partial correlation for each of **940 specifications** (1,308 country × sector pairs, lags t to t+3, empirically selected macro control), with α = 0.05 and Benjamini–Hochberg FDR at *q* < 0.05 defined as named parameters in code and documented in the notebooks. Closed-form NumPy kernels are **3.6× faster** than Pingouin with 3.1e-15 parity, panel construction is **13× faster** (25.2 s → 1.9 s), and profiling then showed 72% of batch runtime in pandas overhead and 11% in the maths, which already runs in OpenBLAS (scikit-learn's forests in Cython/C++), so vectorizing control selection with NumPy masks, rather than adding C++ or GPU kernels, halved the batch again (9.2 s → 4.5 s, identical results). Benjamini–Hochberg FDR correction, now surfaced in the UI, shows only **53 of 940** specifications survive versus 248 at raw *p* < 0.05.
- **Machine learning.** Benchmarked 10 algorithms (regularized regression, SVM, k-NN, random forest, gradient boosting, MLP, logistic regression, naive Bayes) under walk-forward validation, with Diebold–Mariano tests. Deployed a random-forest next-month rate-hike classifier for **57 countries**: out-of-sample **ROC-AUC 0.83 vs 0.63** for persistence. It uses publication-lag-aware features, and permutation-importance drivers are shown in the UI.
- **Platform and delivery.** FastAPI on Cloud Run with TTL caching, Terraform IaC with **zero plan drift**, canary-tested deploys, and a framework-free overview dashboard on Firebase Hosting. The frontend has a world map plotting **all 218 economies** across every continent, a hike-probability layer, deep links (`?country=`, `?sector=`, `?layer=hike`), a four-step onboarding guide and CSV/XLSX/PDF export. Startup CPU boost, request-based CPU and a single-instance wake-up cut cold starts from 13–17 s to **9.5–11.2 s**. The whole system runs within GCP's Always Free tier.
- **Production reliability.** Diagnosed and fixed four latent failures that surfaced on the first full production run:
  - a dependency incompatibility (pyarrow 26 requires NumPy 2) that broke BigQuery DataFrame I/O; rolled back within minutes, then pinned and redeployed via canary;
  - an invalid BigQuery `MERGE` for key-only bridge tables;
  - an out-of-memory monthly ingest (546 MiB of 512 MiB), resized to 1 GiB / 1 vCPU within the free tier;
  - a timezone error that made XLSX export fail.
- **Upstream resilience.** On 2026-12-03 the World Bank API timed out, the monthly ingest hit its 540 s limit before any write, and the hike forecast stayed on October data. BIS policy rates are now written before the slower pulls, the six WDI requests run in parallel with bounded retries (a World Bank outage now costs about 2 min, not 18), and the function and scheduler deadlines are 30 min. The re-run took **53 s** and moved the forecast to December. Panel interpretations also fall back from Gemini Flash to Flash-Lite when Flash returns 503 (high demand).

---

## References

1. Google Cloud (2026). *Google Cloud Free Program*. <https://cloud.google.com/free>
2. Google AI for Developers (2026). *Gemini API pricing and rate limits*. <https://ai.google.dev/gemini-api/docs/pricing>
3. Vallat, R. (2018). Pingouin: statistics in Python. *JOSS*, 3(31), 1026. <https://doi.org/10.21105/joss.01026>
4. BIS. *Policy Rate & Effective Exchange Rate Statistics*. <https://www.bis.org/statistics/cbpol.htm>
5. World Bank. *World Development Indicators*. <https://databank.worldbank.org/source/world-development-indicators>
6. World Bank. *Commodity Markets ("Pink Sheet")*. <https://www.worldbank.org/en/research/commodity-markets>
7. UNCTAD. *FDI statistics*. <https://unctad.org/topic/investment/investment-statistics-and-trends>
8. Federal Reserve Bank of St. Louis. *FRED*. <https://fred.stlouisfed.org>
9. Natural Earth. <https://www.naturalearthdata.com>
10. OpenStreetMap Foundation. <https://www.openstreetmap.org>
11. Google Cloud (2026). *Artifact Registry pricing*. <https://cloud.google.com/artifact-registry/pricing>
12. USGS. *Mineral Commodity Summaries*. <https://www.usgs.gov/centers/national-minerals-information-center/mineral-commodity-summaries>
13. Frankel, J. A. (2006). *The effect of monetary policy on real commodity prices* (NBER Working Paper No. 12713). <https://doi.org/10.3386/w12713>
14. Schischke, A., & Rathgeber, A. (2025). Commodities and monetary policy—the role of interest rates revisited. *J. Int. Money Finance*, 158. <https://doi.org/10.1016/j.jimonfin.2025.103416>
15. Zaharia, M. et al. (2016). Apache Spark: a unified engine for big data processing. *CACM*, 59(11). <https://doi.org/10.1145/2934664>
16. Loughran, T., & McDonald, B. (2011). When is a liability not a liability? *Journal of Finance*, 66(1), 35–65. <https://doi.org/10.1111/j.1540-6261.2010.01625.x>
17. Apel, M., & Blix Grimaldi, M. (2014). How informative are central bank minutes? *Review of Economics*, 65(1), 53–76. <https://doi.org/10.1515/roe-2014-0104>
18. Benjamini, Y., & Hochberg, Y. (1995). Controlling the false discovery rate. *JRSS B*, 57(1), 289–300. <https://doi.org/10.1111/j.2517-6161.1995.tb02031.x>
19. Diebold, F. X., & Mariano, R. S. (1995). Comparing predictive accuracy. *JBES*, 13(3), 253–263. <https://doi.org/10.1080/07350015.1995.10524599>
20. Breiman, L. (2001). Random forests. *Machine Learning*, 45(1), 5–32. <https://doi.org/10.1023/A:1010933404324>
