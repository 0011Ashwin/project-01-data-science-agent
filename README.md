# Project 1: Agents for Data Scientists on Gemini (BigQuery & Colab Enterprise)

> **Part 1 of the 5-Part Enterprise Agentic Data Science Series on Google Cloud**
>
> **Series Arc:**
> **Part 1: Gemini Data Science Agent (This Repo)** → Part 2: Knowledge Catalog & Context Sets → Part 3: Borderless Lakehouse (Iceberg) → Part 4: AlloyDB Lakehouse Federation & Sync → Part 5: ADK + MCP Toolbox (Java) Multi-Agent Research Graph

![Gemini Data Science Agent Architecture](docs/images/architecture_diagram.jpg)

## Overview

This repository provides a **complete, reproducible, end-to-end implementation** demonstrating a *day in the life* of a Data Scientist using Google Cloud’s **Gemini Data Science Agent** inside **BigQuery Studio** and **Colab Enterprise** (default model: **Gemini 3.0 Flash**).

Using a realistic omnichannel retail domain (**AuraRetail** — 5,000 customers, orders, support tickets, web events, and a local marketing campaigns CSV with deliberate real-world data hygiene and semantic traps), you will explore multiple execution engines through natural language prompts and executable code:

| Time of Day | Stage | Surface / Engine | DSA Prompt Keyword |
|---|---|---|---|
| **9:00 AM** | Visual Discovery & Join Prototyping | BigQuery Data Canvas (DAG) | Natural Language SQL |
| **10:30 AM** | EDA, Null/Outlier Audit & CSV Merge | Python Runtime (`pandas`, `seaborn`) | *(Default)* |
| **12:30 PM** | Zero-Copy Feature Engineering & ML | BigQuery DataFrames 2.0 (`bigframes`) | `"BigFrames"` / `"BigQuery DataFrames"` |
| **2:30 PM** | Persistent ML, Shapley XAI & Forecasting | BigQuery ML (`BOOSTED_TREE`, `ARIMA_PLUS`) | `"SQL"` / `"BigQuery ML"` |
| **4:00 PM** | Distributed Behavioral Segmentation | Managed Service for Apache Spark 4.0 | `"PySpark"` / `"Apache Spark"` |
| **5:00 PM** | The Semantic Gap Audit | `INFORMATION_SCHEMA` Diagnostic | *Sets up Part 2 (Knowledge Catalog)* |

![Day in the Life Workflow](docs/images/day_in_the_life_workflow.jpg)

## What This Repository Delivers

This is a hands-on demonstration of an agent-assisted data science workflow, not a production churn system. It brings together:

- **Reproducible sample data:** a seeded Python generator creates the AuraRetail tables and campaign CSV, including intentional missing values, outliers, imbalanced churn labels, and undocumented legacy codes.
- **A BigQuery analytics foundation:** setup scripts load the sample tables and create customer-feature and regional-revenue views.
- **A multi-engine walkthrough:** a notebook and prompt playbook demonstrate Python EDA, BigQuery DataFrames, BigQuery ML explainability and forecasting, and Spark customer segmentation.
- **An explicit semantic challenge:** the final exercise shows how unclear column meanings and business policy can make a business question ambiguous, setting up the next project in the series.
- **Local validation:** a validator checks generated data, notebook syntax, shell scripts, SQL templates, required documentation, and secret patterns without connecting to a live GCP project.

The sample data is synthetic. Model results and forecasts are for learning and demonstration; they are not validated business predictions.

## What to Build Next

These are proposed follow-ups, **not features implemented in this repository yet**:

1. **Add a business semantics layer (recommended next project).** Document the meanings of `cust_tier_cd`, `rev_adj_flg`, and `chnl_src_id`; define canonical metrics such as net revenue; and make relevant policy definitions available to the agent. Evaluate whether it answers the ambiguous refund-policy question using those definitions instead of guessing.
2. **Strengthen evaluation and scale behavior.** Keep notebook EDA reads bounded, report the classification metrics promised by the walkthrough, and add time-based validation for churn and historical backtesting for revenue forecasts.
3. **Build a human-reviewed decision workflow.** Present at-risk customers with their explanations and business context in a review queue, then track approved actions and later outcomes before considering automation.

This separation makes clear what the walkthrough demonstrates today and what would need to be designed and validated next.

---

## Repository Structure

```text
project-01-data-science-agent/
├── .agents/skills/auraretail-dsa-lab/          # Interactive, stage-by-stage guided lab
├── config/
│   └── custom_instructions.md                  # Gemini instructions for the walkthrough
├── data/
│   ├── generate_auraretail_data.py             # Standard-library synthetic data generator
│   └── sample_marketing_campaigns.csv          # Sample campaign data for upload and joining
├── infra/
│   ├── 01_enable_apis_and_iam.sh               # Enables APIs and grants project IAM roles
│   ├── 02_load_bigquery_dataset.sh              # Generates and loads tables and analytics views
│   └── 99_cleanup.sh                           # Optional dataset teardown script
├── sql/
│   ├── 01_create_analytics_views.sql           # Customer features and daily regional revenue views
│   ├── 02_bqml_churn_model.sql                 # Churn model and feature explanations
│   └── 03_bqml_revenue_forecast.sql            # Regional ARIMA_PLUS forecasts
├── notebooks/
│   ├── 01_day_in_the_life_dsa_walkthrough.ipynb # Colab Enterprise walkthrough
│   └── dsa_prompt_playbook.md                   # Copy-paste prompts for DSA and Data Canvas
├── docs/
│   ├── IMPLEMENTATION_GUIDE.md                 # Setup, walkthrough, troubleshooting, screenshot checklist
│   └── images/                                 # Architecture, workflow, and semantic-gap diagrams
├── tests/
│   └── validate_project.py                     # Local project validation
├── .env.example                                # Configuration template; copy to ignored .env
└── requirements.txt                            # Optional notebook and cloud client dependencies
```

---

## Quickstart (5 Minutes to Live Data in BigQuery)

### 1. Configure Environment
```bash
cp .env.example .env
# Edit .env with your PROJECT_ID, REGION (e.g., us-central1), and PRINCIPAL_EMAIL
```

### 2. Enable APIs & Least-Privilege IAM Roles
```bash
./infra/01_enable_apis_and_iam.sh
```

### 3. Generate Synthetic Data & Load into BigQuery
```bash
./infra/02_load_bigquery_dataset.sh
```

### 4. Launch the Data Science Agent Walkthrough
Follow the full step-by-step guide in **[`docs/IMPLEMENTATION_GUIDE.md`](docs/IMPLEMENTATION_GUIDE.md)** to:
1. Open **BigQuery Studio → Data Canvas** for visual DAG discovery.
2. Import [`notebooks/01_day_in_the_life_dsa_walkthrough.ipynb`](notebooks/01_day_in_the_life_dsa_walkthrough.ipynb) into **BigQuery Studio → Notebooks**.
3. Apply [`config/custom_instructions.md`](config/custom_instructions.md) and test live agentic planning with [`notebooks/dsa_prompt_playbook.md`](notebooks/dsa_prompt_playbook.md).

### 5. Local Validation (No Cloud Spend Required)
```bash
python3 tests/validate_project.py
```
The same checks run automatically on pushes and pull requests via the [GitHub Actions workflow](.github/workflows/validate.yml).

### 6. Teardown
```bash
./infra/99_cleanup.sh
```

---


---

## Interactive Guided Lab (Antigravity / Agent Skill)

Instead of reading a static codelab, this repository ships with an **interactive Agent Skill** at [`.agents/skills/auraretail-dsa-lab/SKILL.md`](.agents/skills/auraretail-dsa-lab/SKILL.md).

1. Clone this repository and open it in **Antigravity** (or Claude Code / Cursor / Codex).
2. Type:
   > **`Start the lab`** *(or: "Walk me through Project 1 interactively")*
3. The agent will brief you on what you'll learn and build, ask your preferences (Co-pilot vs. Self-Paced), and guide you stage-by-stage with Yes/No confirmations, live verification checks, and built-in troubleshooting.

> **Ready to use this on your own GCP project?** Install the decoupled **Tier 2 utility skill** [`gcp-bq-ds-workflow`](https://github.com/AbiramiSukumaran/gcp-agentic-data-skills/tree/main/skills/gcp-bq-ds-workflow) in any repository (`npx skills add AbiramiSukumaran/gcp-agentic-data-skills --skill gcp-bq-ds-workflow`).

## Documentation Status

The [implementation guide](docs/IMPLEMENTATION_GUIDE.md) contains setup steps, the hands-on walkthrough, troubleshooting, and a screenshot checklist. A separate technical blog post is not currently included in this repository and is not required by the local validator.

## Security Note
This repository intentionally contains **zero credentials, project IDs, or PII**. All cloud identifiers are parameterized via `.env` (gitignored).
