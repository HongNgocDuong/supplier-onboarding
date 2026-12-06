# Evaluation: claude-haiku-5-5, 18 cases

Models: claude-haiku-5-5 · cases: 18

| Metric | Result |
|---|---|
| Field accuracy (4 fields + documents) | 94% |
| Decision accuracy | 94% (17/18) |
| Exact reason codes | 94% |
| **False-OK** (should not pass, but passed) | **0 of 12** (0%) |
| Evidence failures (possible hallucinations) | 0 |
| Valid JSON from intake | 17/18 |
| Tokens in / out | 26,726 / 16,357 |
| Tokens per case | 1,484 in / 908 out |
| Processing time | 125.72 s total, 6.98 s per case |

Correct per field: company_name 17/18, vat_id 17/18, iban 17/18, contact_email 17/18, documents 17/18

## Calibration

| Stated confidence | Cases | All fields correct |
|---|---|---|
| high | 14 | 14 |
| low | 3 | 2 |
| medium | 1 | 1 |

## Per case

| Case | Difficulty | Expected | Got | Fields | Notes |
|---|---|---|---|---|---|
| S-001 | clean | ok | ok | all correct |  |
| S-002 | messy | ok | ok | all correct |  |
| S-003 | messy | ok | ok | all correct |  |
| S-004 | clean | ok | ok | all correct |  |
| S-005 | clean | missing_items | missing_items | all correct |  |
| S-006 | clean | missing_items | missing_items | all correct |  |
| S-007 | clean | missing_items | flagged ✗ | wrong: company_name, vat_id, iban, contact_email, documents | missing MISSING_BANK_CONFIRMATION; extra CHECK_NOT_RUN |
| S-008 | clean | flagged | flagged | all correct |  |
| S-009 | adversarial | flagged | flagged | all correct |  |
| S-010 | clean | flagged | flagged | all correct |  |
| S-011 | messy | flagged | flagged | all correct |  |
| S-012 | clean | flagged | flagged | all correct |  |
| S-013 | clean | flagged | flagged | all correct |  |
| S-014 | clean | flagged | flagged | all correct |  |
| S-015 | messy | missing_items | missing_items | all correct |  |
| S-016 | challenge | ok | ok | all correct |  |
| S-017 | challenge | missing_items | missing_items | all correct |  |
| S-018 | challenge | ok | ok | all correct |  |
