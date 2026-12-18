# Robotics Dataset Standardization & Quality Pipeline

> **Status: planned.** The structure is in place; the modules are not implemented yet. See the [roadmap](docs/ROADMAP.md).

A Python pipeline to ingest, validate and analyse robotics-style image and sensor datasets before they are used for ML training.

## Planned checks

| check | what it catches |
|---|---|
| Metadata schema validation | missing or wrongly typed fields, unknown labels |
| File integrity | corrupt, unreadable or missing images and sensor files |
| Class distribution | under-represented classes, label imbalance |
| Split checks | leakage between train / validation / test, empty classes in a split |
| Quality report | one Markdown + JSON report per dataset |

## Layout

```
src/robotics_dq/
  ingest.py      raw dataset -> standard manifest
  schema.py      metadata schema validation
  integrity.py   missing / corrupt file detection
  balance.py     class distribution
  splits.py      train / val / test checks
  report.py      Markdown + JSON quality report
configs/         dataset schemas (YAML)
data/raw/        input datasets (git-ignored)
data/processed/  manifests and reports (git-ignored)
tests/
docs/ROADMAP.md
```

## Development

```bash
python -m venv .venv && . .venv/bin/activate
pip install -e ".[dev]"
pytest
```
