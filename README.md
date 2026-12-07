# Decision Memory Lab

An agent resuming a grocery-planning job needs the rollback version and the launch status. Both can sit several updates back in the history. This Python ledger tracks revisions and source digests and reserves bytes for required facts before filling the remaining context.

On 14 fixed handoff cases, recent-first passed one, the validity-aware version passed ten and the guarded packer passed all fourteen. The interesting cases are the four the stronger baseline missed. [Case-by-case comparison](results/case-results.json) · [Example handoff](results/example-context.json)

## The case that used 1,277 bytes

In `latest-explicit-version`, both recency baselines filled 1,284 bytes with five status updates. They omitted the rollback version. The guarded packer reserved space for `rollback-v2` and `launch` before adding optional context. Its complete envelope used 1,277 bytes. The [raw case](results/case-results.json) lists the IDs each method sent.

## Ledger and packing rules

```mermaid
flowchart LR
  A[Trusted host principal] --> B[Tenant authorization]
  C[Ledger and source snapshots] --> D[Schema and digest checks]
  B --> E[As-of revision resolution]
  D --> E
  E --> F[Required facts available?]
  F -->|No| G[Refuse with reason]
  F -->|Yes| H[Reserve full JSON byte cost]
  H -->|Does not fit| G
  H -->|Fits| I[Rank optional facts]
  I --> J[Structured untrusted context]
```

- **State before similarity:** explicit supersession determines current versions. A broken, expired, unreviewed, or withdrawn replacement cannot resurrect an older record.
- **Evidence before recall:** SHA-256 checks bind a record to the source snapshot loaded for the run. A digest establishes byte identity, not truth.
- **Required context before convenience:** the entire serialized JSON envelope must fit. If a required fact is missing or too large, the packer returns no partial context.
- **Inspectable budgeting:** the budget is UTF-8 bytes, including JSON overhead. It is not a provider token estimate or a cost measurement.
- **Recall stays data:** output is labeled untrusted. The library has no tool executor and cannot grant permission to send, publish, or deploy.

## Reproduce

Python 3.11 or later. No installation, model download, API key, or cloud account is needed.

```bash
python -m unittest discover -s tests -v
python scripts/run_demo.py
```

To regenerate the fictional dataset:

```bash
python scripts/generate_data.py
python scripts/run_demo.py
```

The [case matrix](results/report.md), [raw results](results/case-results.json), and [metrics](results/metrics.json) are committed. The [example context](results/example-context.json) shows what a resumed worker receives. A trailing newline in the file is an artifact delimiter; the budget applies to the JSON payload before that newline.

## Why four handoffs failed

The validity-aware baseline checks sources, tenant access, record state and the minimum budget. It still fills the envelope from newest record to oldest. The guarded packer first reserves room for facts the next worker needs. The [case matrix](results/report.md) shows which handoffs changed when that reservation was available.

These are authored protocol cases. Both comparison methods were built for this experiment. The checks grade the context handed to a worker. No LLM answers were evaluated.

## Read the work

- [Case study: from a context problem to a decision contract](docs/case-study.md)
- [Data card and trust boundaries](docs/data-card.md)
- [Implementation](src/decision_memory/ledger.py)
- [Contract tests](tests/test_contracts.py)
- [References and development provenance](docs/provenance.md)

## Limits and next step

This is a local library, not a hosted memory service. The host supplies a trusted principal; this code does not authenticate users. Review status is a dataset assertion, not a signature. Source files are snapshotted at load time and are not continuously monitored. Supersession is explicit and conservative; there is no semantic contradiction detector. The optional greedy ranking is a heuristic, not a knapsack optimum.

The next meaningful evaluation is a blinded set of real handoff tasks with independently annotated required facts, followed by model-answer grading and a proper tokenizer. That would test whether these contracts improve decisions beyond the authored fixtures.
