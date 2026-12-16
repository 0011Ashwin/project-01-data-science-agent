# Project Plan: AuraRetail Gemini Data Science Agent

> **Document purpose:** Describe the project represented by this repository, its current implementation, and a repo-grounded roadmap. This is a planning document, not a commitment to add unapproved features.
>
> **Plan status:** Draft for review
> **Last updated:** 2026-12-16
> **Project type:** Google Cloud data-science learning walkthrough

## 1. Project Summary

This repository is a reproducible, hands-on demonstration of an analyst's day using Google's Gemini Data Science Agent with BigQuery Studio and Colab Enterprise. It uses synthetic AuraRetail omnichannel retail data to demonstrate data exploration, feature engineering, churn modeling and explainability, revenue forecasting, Spark-based customer segmentation, and the business-semantic gaps that can make natural-language analysis ambiguous.

The project is a learning lab, not a production churn-management system. Its current value is the combination of generated sample data, BigQuery setup scripts and SQL, an interactive notebook, prompts, implementation guidance, and local validation.

## 2. Goals and Success Criteria

### Goals

- Make the end-to-end walkthrough reproducible in a user's own Google Cloud project.
- Demonstrate multiple analytical engines against one consistent synthetic retail dataset.
- Show how an agent can assist with exploration and modeling while keeping generated code and outputs reviewable.
- Make data-quality issues and undocumented business semantics visible rather than silently treating them as resolved.
- Keep local validation possible without connecting to Google Cloud.

### Success criteria

- A user can follow the documented setup and identify the required Google Cloud services, region, permissions, and cleanup steps.
- The data generation and load process creates the documented sample tables and analytics views.
- The notebook and prompt playbook cover the documented workflow stages.
- The SQL examples show model evaluation, feature explanations, and regional forecasts.
- The local validator can check repository artifacts without cloud credentials.
- Any future semantic definitions are reviewed and traceable to an approved business source; the agent is not expected to invent them.

## 3. Current Repository Baseline

The repository currently contains:

- A seeded Python generator for synthetic AuraRetail data and a sample campaign CSV.
- Shell scripts to enable APIs/IAM, create and load the BigQuery dataset, and optionally clean it up.
- SQL for customer and revenue analytics views, a BigQuery ML churn classifier, and an ARIMA_PLUS forecast.
- A Colab Enterprise notebook and prompt playbook for Python EDA, BigQuery DataFrames, BigQuery ML, Spark segmentation, and the semantic-gap exercise.
- An implementation guide, architecture/workflow diagrams, an agent skill for the interactive lab, and a local validator.

The README identifies the data as synthetic and model results as educational rather than validated business predictions. The README also notes a documentation-check mismatch: the validator expects `docs/BLOG_POST.md`, which is not currently listed among the repository files. Resolve that mismatch before treating the documentation validation as passing.

## 4. Scope

### In scope for the existing project

- Maintain the sample-data and BigQuery walkthrough.
- Keep the setup, permissions, costs, and cleanup instructions understandable and reviewable.
- Verify that notebook prompts, SQL, and documentation describe compatible schemas and workflows.
- Improve local checks so they reflect the repository's actual documentation and artifacts.
- Present the semantic ambiguity as an explicit learning outcome.

### Candidate follow-up, subject to owner approval

The repository's README and prompt playbook identify a business-semantics layer / Knowledge Catalog as the recommended next project. Its purpose would be to document the meaning of fields such as `cust_tier_cd`, `rev_adj_flg`, and `chnl_src_id`, define canonical metrics such as net revenue, and make approved policy definitions available to the analysis workflow. A follow-up should first confirm the authoritative definitions and policy sources; no definitions are assumed by this plan.

Other improvements mentioned in the repository—stronger time-aware model evaluation and a human-reviewed decision workflow—remain candidates only. Their requirements and priority have not been established here.

### Out of scope unless separately approved

- Using real customer, order, or support-ticket data.
- Treating churn predictions or forecasts as validated operational decisions.
- Automatically contacting customers or executing retention actions.
- Building a production web application, customer-facing interface, or always-on inference service.
- Inventing business meanings, refund rules, or semantic definitions for undocumented fields.

## 5. Architecture and Data Flow

1. The Python generator creates deterministic synthetic customers, orders, support tickets, web events, and campaign data.
2. The setup scripts configure the selected Google Cloud project and load the data into BigQuery.
3. BigQuery SQL creates customer-feature and regional-revenue views from the source tables.
4. The notebook and Gemini Data Science Agent walkthrough use those views and source data for EDA, feature engineering, churn modeling, forecasting, and segmentation.
5. The semantic-gap exercise demonstrates what remains unknown when schema metadata does not include business definitions or policy context.
6. The local validator checks project artifacts without requiring cloud access.

**Primary platform:** Google Cloud (BigQuery, BigQuery ML, Colab Enterprise, and Managed Service for Apache Spark as documented in the repository).
**Application shape:** Notebook- and SQL-centered data-science lab; no conventional web frontend or API is part of the current repository.

## 6. Proposed Work Plan

The order below is a recommended sequence, not a claim that the work is already approved or underway.

### Phase 1 — Baseline and documentation consistency

- Run the local validator and record its current result.
- Align the validator's expected documentation files with the files actually maintained in the repository, including the `BLOG_POST.md` mismatch.
- Check that setup, permissions, resource names, and cleanup steps remain consistent across the README, implementation guide, scripts, and SQL.
- Keep sample-data and local validation paths usable without cloud credentials.

**Completion evidence:** local validation passes for the repository's intended artifacts, or any remaining cloud-only checks are clearly separated and documented.

### Phase 2 — Walkthrough reproducibility

- Exercise the documented setup and data-load steps in a designated, cost-controlled test Google Cloud project.
- Verify the generated dataset and views against the walkthrough's stated schema and row-count expectations.
- Walk through each notebook/playbook stage and update instructions when product UI or service behavior changes.
- Confirm cleanup guidance and explicitly call out resources that may continue to incur cost.

**Completion evidence:** a reviewer can follow the guide from setup through teardown and identify where cloud access or service provisioning is required.

### Phase 3 — Semantic definitions discovery (only after approval)

- Identify business owners and authoritative sources for the ambiguous tier, revenue-adjustment, channel-source, net-revenue, and refund-policy concepts.
- Record each approved definition with source, scope, effective date/version, and owner.
- Decide which definitions belong in catalog metadata, context documentation, or both.
- Add a test prompt and expected evidence-based behavior for the semantic-gap exercise.

**Completion evidence:** definitions and policy references are approved and traceable; the exercise can distinguish known facts from unanswered questions.

### Phase 4 — Evaluation and optional operational workflow (separate approval)

- Review the repository's stated model-evaluation gaps and agree on appropriate time-based validation and historical forecast backtesting before changing claims about model quality.
- If an operational review queue is desired, first define users, data handling, review actions, audit requirements, and outcome measurement. Do not automate actions as part of this plan.

**Completion evidence:** approved evaluation criteria and, only if separately authorized, a scoped human-review workflow design.

## 7. Requirements, Dependencies, and Constraints

- A Google Cloud project with billing and the relevant services enabled is required for the live walkthrough; local validation does not require cloud access.
- The documented workflow depends on BigQuery/BigQuery ML, Colab Enterprise, Gemini Data Science Agent availability, and Managed Service for Apache Spark capabilities in the selected region.
- Project ID, region, dataset, and principal are configured locally using the repository's environment template; real credentials and project identifiers must not be committed.
- Cloud permissions should follow least privilege and be reviewed against the current scripts before execution.
- Cloud service availability, UI labels, IAM requirements, quotas, and costs can change; validate them against current Google Cloud documentation before a live run.
- Synthetic data and model outputs are for demonstration. They do not establish production performance, fairness, or business validity.

## 8. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| An analyst or agent guesses undocumented business semantics | Keep unknowns explicit; require approved, sourced definitions before using them in analysis. |
| Cloud resources or serverless sessions incur unexpected cost | Use a dedicated test project, review billing implications, and follow teardown steps. |
| Product UI, APIs, or region support changes | Revalidate setup instructions and walkthrough stages before each release. |
| Random evaluation results are mistaken for reliable future performance | Label the current workflow educational; agree on time-aware validation before making operational claims. |
| Documentation checks fail because expected artifacts drift | Keep validator expectations synchronized with the repository's maintained documentation. |
| Example configuration exposes credentials or identifiers | Use placeholders and ignored local environment files; review changes before publishing. |

## 9. Validation and Release Checklist

- [ ] Run `python tests/validate_project.py` and address or document failures.
- [ ] Confirm generated sample data and SQL templates remain internally consistent.
- [ ] Review notebook cells and prompt playbook against the current SQL views and schema.
- [ ] Verify setup and cleanup instructions in a non-production Google Cloud project before claiming a live run is reproducible.
- [ ] Check that no credentials, personal data, or actual project identifiers are included.
- [ ] Clearly label any future business-semantics definitions and model-evaluation claims with their source and approval status.
- [ ] Update the README and implementation guide when project scope or supported workflow changes.

## 10. Open Decisions

These are not assumed by this plan:

1. Is the next deliverable a separate Knowledge Catalog / Context Sets project, or an extension of this repository?
2. Who can approve the AuraRetail business definitions and refund-policy source material?
3. Should model validation improvements be prioritized before any decision-support workflow?
4. What is the intended release and maintenance cadence for checking Google Cloud product changes?
5. Should the README's `BLOG_POST.md` expectation be removed from validation or should a blog post become a required maintained artifact?

## 11. Repository References

- [`README.md`](../README.md) — project purpose, current deliverables, and proposed next steps.
- [`docs/IMPLEMENTATION_GUIDE.md`](IMPLEMENTATION_GUIDE.md) — setup, live walkthrough, troubleshooting, and cleanup.
- [`notebooks/dsa_prompt_playbook.md`](../notebooks/dsa_prompt_playbook.md) — staged prompts, including the semantic-gap probe.
- [`sql/01_create_analytics_views.sql`](../sql/01_create_analytics_views.sql) — feature and regional-revenue view definitions.
- [`sql/02_bqml_churn_model.sql`](../sql/02_bqml_churn_model.sql) — churn model, evaluation, and explainability examples.
- [`sql/03_bqml_revenue_forecast.sql`](../sql/03_bqml_revenue_forecast.sql) — regional time-series forecasting example.
- [`tests/validate_project.py`](../tests/validate_project.py) — local artifact validator.
