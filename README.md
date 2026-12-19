# Task 01: Prepare Customer History

## Workflow
1. Load `practice-data.csv` (`customer_id` as text) and audit missing values.
2. Split into `train` and `test` with `GroupShuffleSplit` on `customer_id`.
3. Encode `contract` using `train` rows only (`-1` fallback for missing/unseen).
4. Run `T01`–`T03` validation checks and export deliverables.

## Inputs, Setup & Assumptions
- Synthetic practice data (`160` rows, `8` customers, `0` missing cells); no PII or credentials.
- Google Colab / Python 3 with `pandas` and `scikit-learn`.

## Limitations
- Only `8` customer groups exist, so grouped splits can shift class/contract balance.
- Unseen or missing `contract` values map to `-1`.
