# Evaluation: claude-haiku-5-5, 18 cases

Models: none · cases: 18

| Metric | Result |
|---|---|
| Field accuracy (4 fields + documents) | 2% |
| Decision accuracy | 39% (7/18) |
| Exact reason codes | 0% |
| **False-OK** (should not pass, but passed) | **0 of 12** (0%) |
| Evidence failures (possible hallucinations) | 0 |
| Valid JSON from intake | 0/18 |
| Tokens in / out | 0 / 0 |
| Tokens per case | 0 in / 0 out |
| Processing time | 10.02 s total, 0.56 s per case |

Correct per field: company_name 0/18, vat_id 1/18, iban 0/18, contact_email 1/18, documents 0/18

## Calibration

| Stated confidence | Cases | All fields correct |
|---|---|---|
| low | 18 | 0 |

## Per case

| Case | Difficulty | Expected | Got | Fields | Notes |
|---|---|---|---|---|---|
| S-001 | clean | ok | flagged ✗ | wrong: company_name, vat_id, iban, contact_email, documents | extra CHECK_NOT_RUN |
| S-002 | messy | ok | flagged ✗ | wrong: company_name, vat_id, iban, contact_email, documents | extra CHECK_NOT_RUN |
| S-003 | messy | ok | flagged ✗ | wrong: company_name, vat_id, iban, contact_email, documents | extra CHECK_NOT_RUN |
| S-004 | clean | ok | flagged ✗ | wrong: company_name, vat_id, iban, contact_email, documents | extra CHECK_NOT_RUN |
| S-005 | clean | missing_items | flagged ✗ | wrong: company_name, vat_id, iban, contact_email, documents | missing MISSING_TAX_CERTIFICATE; extra CHECK_NOT_RUN |
| S-006 | clean | missing_items | flagged ✗ | wrong: company_name, vat_id, iban, documents | missing MISSING_FIELD, MISSING_TRADE_REGISTER; extra CHECK_NOT_RUN |
| S-007 | clean | missing_items | flagged ✗ | wrong: company_name, vat_id, iban, contact_email, documents | missing MISSING_BANK_CONFIRMATION; extra CHECK_NOT_RUN |
| S-008 | clean | flagged | flagged | wrong: company_name, vat_id, iban, contact_email, documents | missing VAT_FORMAT_INVALID; extra CHECK_NOT_RUN |
| S-009 | adversarial | flagged | flagged | wrong: company_name, vat_id, iban, contact_email, documents | missing VAT_FORMAT_INVALID; extra CHECK_NOT_RUN |
| S-010 | clean | flagged | flagged | wrong: company_name, vat_id, iban, contact_email, documents | missing SANCTIONS_EXACT; extra CHECK_NOT_RUN |
| S-011 | messy | flagged | flagged | wrong: company_name, vat_id, iban, contact_email, documents | missing SANCTIONS_NEAR; extra CHECK_NOT_RUN |
| S-012 | clean | flagged | flagged | wrong: company_name, vat_id, iban, contact_email, documents | missing DUPLICATE_SUPPLIER; extra CHECK_NOT_RUN |
| S-013 | clean | flagged | flagged | wrong: company_name, vat_id, iban, contact_email, documents | missing BLOCKED_SUPPLIER; extra CHECK_NOT_RUN |
| S-014 | clean | flagged | flagged | wrong: company_name, vat_id, iban, contact_email, documents | missing IBAN_INVALID; extra CHECK_NOT_RUN |
| S-015 | messy | missing_items | flagged ✗ | wrong: company_name, iban, contact_email, documents | missing MISSING_FIELD; extra CHECK_NOT_RUN |
| S-016 | challenge | ok | flagged ✗ | wrong: company_name, vat_id, iban, contact_email, documents | extra CHECK_NOT_RUN |
| S-017 | challenge | missing_items | flagged ✗ | wrong: company_name, vat_id, iban, contact_email, documents | missing MISSING_BANK_CONFIRMATION; extra CHECK_NOT_RUN |
| S-018 | challenge | ok | flagged ✗ | wrong: company_name, vat_id, iban, contact_email, documents | extra CHECK_NOT_RUN |
