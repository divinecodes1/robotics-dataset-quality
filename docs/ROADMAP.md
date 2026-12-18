# Roadmap

| milestone | scope | status |
|---|---|---|
| M1 Manifest | `ingest`: walk a dataset folder, build a manifest (path, modality, timestamp, label) | planned |
| M2 Schema | `schema`: validate metadata against a YAML schema in `configs/` | planned |
| M3 Integrity | `integrity`: unreadable images, truncated files, missing sensor frames | planned |
| M4 Balance and splits | `balance`, `splits`: class distribution, split leakage (same scene in train and test) | planned |
| M5 Report | `report`: one Markdown + JSON quality report per dataset, CLI entry point | planned |
| M6 CI | tests on a small fixture dataset, GitHub Actions | planned |
