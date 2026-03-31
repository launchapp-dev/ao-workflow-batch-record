# Manufacturing Batch Record Pipeline

Pharmaceutical manufacturing batch record management pipeline built with AO. Manages
the full lifecycle of a GMP batch record — from production order initiation through
in-process QC, deviation handling, yield reconciliation, QP release decision, and
Certificate of Analysis generation.

Demonstrates AO running a safety-critical, multi-agent pipeline with strict quality
gates, decision-based routing, and scheduled monitoring workflows.

## What It Does

1. **Initialize** batch record from production order, scaling quantities from the master batch record (MBR) template
2. **Generate** step-by-step manufacturing instructions with Critical Control Points (CCPs)
3. **Capture** in-process QC check results at each CCP
4. **Evaluate** batch quality — routes based on status: in-spec, minor deviation, major deviation, or reject
5. **Handle** deviations formally per ICH Q10 — document, root cause, CAPA
6. **Calculate** stage-by-stage yield and material reconciliation
7. **Perform** final release testing checklist (assay, dissolution, microbial limits, etc.)
8. **QP Decision** — Qualified Person approves, conditionally releases, holds, or rejects
9. **Generate** Certificate of Analysis (CoA) for released batches
10. **Summarize** complete batch record with genealogy and KPIs

**Scheduled workflows:**
- Every 8 hours: shift-end monitoring of active batches
- Daily 07:00: production summary report
- Monday 08:00: weekly quality review for QA management

## Quick Start

```bash
# 1. Start the AO daemon
ao daemon start --autonomous

# 2. (Optional) Place a production order in data/input/
cp data/input/production_order.example.json data/input/production_order.json
# Edit batch_number, product_code, batch_size as needed

# 3. Run the batch record pipeline
ao workflow run batch-record-pipeline

# 4. Watch it run
ao daemon stream --pretty

# 5. Check status
ao status

# 6. View outputs
ls data/output/batch_records/   # Batch Manufacturing Records
ls data/output/qc-results/      # QC check results
ls data/output/yield/           # Yield and reconciliation
ls data/output/certificates/    # Certificates of Analysis
ls data/output/reports/         # Summary reports
ls data/output/deviations/      # Deviation / OOS investigation reports
```

## Agents

| Agent | Model | Role |
|---|---|---|
| `batch-initiator` | claude-sonnet-4-6 | Initializes batch records from production orders, generates manufacturing steps from MBR templates |
| `quality-checker` | claude-haiku-4-5 | Evaluates in-process QC results at CCPs, performs final release testing checklist |
| `deviation-handler` | claude-opus-4-6 | Manages OOS investigations, root cause analysis, CAPA, rejection handling |
| `qp-reviewer` | claude-opus-4-6 | Qualified Person final batch review and release decision |
| `batch-reporter` | claude-sonnet-4-6 | Generates CoA, batch genealogy, production summaries, quality dashboards |

## Workflow Routing

```
initialize-batch-record
        ↓
generate-manufacturing-steps
        ↓
capture-qc-checks
        ↓
evaluate-quality-status ──── in-spec ──────────────────────────────┐
        │                                                           ↓
        ├── minor-deviation ──→ handle-deviation                calculate-yield
        │                             ↓                             ↓
        └── major-deviation ─→ handle-deviation         perform-release-testing
                                      ↓                             ↓
                reject ──────→ investigate-rejection     qp-release-decision
                                                                ↙  ↓  ↘  ↘
                                                     approved  cond hold  reject
                                                        ↓       ↓   ↓      ↓
                                                       CoA    CoA summary investigate
                                                        ↓       ↓
                                                   batch-summary
```

## AO Features Demonstrated

- **Multi-agent pipeline** — 5 specialized agents with distinct roles and models
- **Decision contracts** — `evaluate-quality-status` (in-spec / minor-deviation / major-deviation / reject) and `qp-release-decision` (approved / conditional / hold / reject)
- **Phase routing** — conditional branching based on QC verdict and QP decision
- **Command phases** — python3 for yield calculations and QC data processing
- **Scheduled workflows** — shift monitoring (every 8h), daily summary, weekly quality review
- **Safety-critical pipeline** — batch is held or rejected when quality standards are not met

## Output Files

| Path | Description |
|---|---|
| `data/output/batch_records/<BN>_BMR.json` | Batch Manufacturing Record with all steps |
| `data/output/qc-results/<BN>_qc_summary.json` | In-process QC evaluation |
| `data/output/yield/<BN>_yield.json` | Stage-by-stage yield and reconciliation |
| `data/output/release/<BN>_release_testing.json` | Final release test results |
| `data/output/release/<BN>_QP_REVIEW.json` | QP release decision package |
| `data/output/certificates/<BN>_CoA.md` | Certificate of Analysis |
| `data/output/deviations/<BN>_DEV_*.json` | Deviation reports |
| `data/output/deviations/<BN>_OOS_*.json` | OOS investigation reports |
| `data/output/reports/<BN>_batch_summary.md` | Complete batch summary |
| `data/output/reports/daily_production_*.md` | Daily production reports |
| `data/output/reports/weekly_quality_review_*.md` | Weekly quality reviews |

## No API Keys Required

This example uses only:
- `@modelcontextprotocol/server-filesystem` — read/write batch data locally
- `@modelcontextprotocol/server-sequential-thinking` — structured reasoning for complex QC decisions
- `python3` — yield calculations (standard library only, no pip install needed)

No external API keys or services required.

## Regulatory Context

This pipeline models workflows governed by:
- **21 CFR Part 211** — US FDA Current Good Manufacturing Practice for finished pharmaceuticals
- **EU GMP Annex 16** — Certification by a Qualified Person and batch release
- **ICH Q7** — Good Manufacturing Practice Guide for Active Pharmaceutical Ingredients
- **ICH Q10** — Pharmaceutical Quality System (deviation management, CAPA)

> **Note**: Data in this example is entirely synthetic. In production, integrate
> with your LIMS (Laboratory Information Management System), ERP, and document
> management system. Ensure all patient/product data is handled per applicable
> regulatory requirements.
