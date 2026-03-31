# Batch Record Pipeline — Agent Context

## What This Project Does

GMP pharmaceutical/food manufacturing batch record pipeline. Manages the full lifecycle
from production order initiation through manufacturing, in-process QC, deviation handling,
yield reconciliation, QP release decision, and Certificate of Analysis generation.

## Domain Knowledge

### Batch Record Terminology

- **BMR (Batch Manufacturing Record)**: The executed record for a specific batch, derived from
  the MBR. Every step must be signed off. The FDA/EMA audit trail.
- **MBR (Master Batch Record)**: The template/recipe. Contains standard quantities, parameters,
  and acceptance criteria for a product at a given batch size.
- **CCP (Critical Control Point)**: A step in manufacturing where a quality check is mandatory.
  Failure at a CCP triggers a deviation workflow.
- **OOS (Out-of-Specification)**: A test result that falls outside the approved specification
  limits. Always requires formal investigation per 21 CFR 211.192.
- **QP (Qualified Person)**: EU GMP designation — the person legally responsible for batch
  release certification. Must personally review and sign the batch record.
- **CoA (Certificate of Analysis)**: The document sent to customers with a released batch,
  summarizing all test results and confirming compliance with specifications.
- **CAPA (Corrective and Preventive Action)**: The formal response to a deviation — fix the
  immediate problem (corrective) and prevent recurrence (preventive).
- **Yield Reconciliation**: Accounting for all input materials and outputs. Every gram must
  be explained. Unreconciled losses trigger an investigation.

### Decision Verdicts

`evaluate-quality-status` verdicts:
- `in-spec` — all CCPs passed, no deviations, proceed to yield calculation
- `minor-deviation` — warning-level results or minor procedural deviations; proceed with documentation
- `major-deviation` — OOS result detected; batch placed on HOLD, formal OOS investigation required
- `reject` — multiple OOS failures or safety-critical failure; batch rejected

`qp-release-decision` verdicts:
- `approved` — batch meets all specifications, cleared for release to market
- `conditional` — minor non-conformances with acceptable scientific justification; released with conditions
- `hold` — additional testing, investigation, or information required before decision
- `reject` — batch cannot be released; triggers full investigation and CAPA

### Yield Calculation

Yield is calculated at each processing stage:
- **Theoretical yield**: The maximum possible output based on input materials
- **Actual yield**: What was actually produced (weighed, counted, tested)
- **Stage yield %**: (actual / theoretical) × 100 for each individual step
- **Overall yield %**: (final product / input raw materials) × 100
- **Acceptance range**: Typically 90-105% for solid dose. <90% triggers investigation.

Losses are expected and must be documented:
- Sampling losses (QC testing)
- Equipment holdup (material on walls, blades)
- Moisture evaporation (during granulation/drying)
- Manufacturing rejects (failed weight checks, etc.)

### Regulatory Requirements

- **21 CFR 211.192**: Written procedures for batch record review; OOS must be investigated
- **21 CFR 211.68**: Equipment use logs — batch record must reference equipment IDs
- **EU GMP Annex 16**: QP must personally verify the batch record before certifying release
- **ICH Q10**: Systematic CAPA management — root cause, effectiveness monitoring

## File Locations

| Path | Description |
|---|---|
| `data/input/production_order.json` | Production order triggering this batch |
| `data/reference/mbr_templates/` | Master batch record templates by product code |
| `data/output/batch_records/` | Initialized and executed batch manufacturing records |
| `data/output/batch_log.jsonl` | Append-only event log for all batch lifecycle events |
| `data/output/qc-results/` | In-process QC check raw data and QC summaries |
| `data/output/deviations/` | Deviation reports, OOS investigations, rejection notices |
| `data/output/yield/` | Yield calculation and reconciliation reports |
| `data/output/release/` | Release testing results and QP review packages |
| `data/output/certificates/` | Issued Certificates of Analysis |
| `data/output/reports/` | Batch summaries, daily production reports, weekly reviews |

## Batch Number Convention

Format: `BN-YYYY-MMDD-NNN` (e.g., `BN-2026-0331-001`)
- YYYY = year
- MMDD = manufacturing date
- NNN = sequence number for that day

## Important Behaviors

- **Never approve an OOS batch without full investigation** — even if pressure to ship
- **Batch log is append-only** — use `jsonl` format, never overwrite entries
- **All timestamps** should use ISO 8601 format (`datetime.now().isoformat()`)
- **QP signature** is represented as a structured sign-off block, not a real signature
- **Yield outside 90-105%** is always flagged; <85% or >110% triggers mandatory hold
