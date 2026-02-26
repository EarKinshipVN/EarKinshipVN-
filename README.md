# EarKinshipVN Dataset (Synthetic Version)

## Overview
EarKinshipVN is a synthetic ear-image dataset designed for research in kinship verification using ear biometrics.

⚠ This dataset does NOT contain real human data.

## Features
- Ear image modality
- Family-wise kinship structure
- Predefined kin and non-kin pairs
- Benchmark-ready format
- Fully synthetic and reproducible

## Structure
data/
  images/
  pairs/
  metadata.csv

scripts/
  generate_dataset.py

examples/
  pytorch_dataloader.py

docs/
  dataset_card.md
  scientific_reports_compliance.md

## Generate Dataset
python scripts/generate_dataset.py

## Ethical Statement
This dataset is fully synthetic. No real human subjects are involved.
No IRB approval is required.

## License
Academic and non-commercial research use only.
