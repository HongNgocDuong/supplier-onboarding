# Supplier onboarding: starter project

The code half of the architecture, plus synthetic test data. Everything that is plain code
(checks, tools, decision) is here and tested. The two language-model steps (intake and
summary) are not: they are the next stages.

All companies, people, IBANs and VAT IDs in this project are invented.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m pytest                   # 75 tests, about 6 seconds
python src/mock_data.py            # mock/suppliers.db and mock/sanctions.csv
python src/generate_cases.py       # cases/S-001.txt ... S-015.txt and labels.csv
```

The files in `mock/`, `cases/` and `labels.csv` are already generated. Run the two commands
again only if you change the seed data or the case definitions. The server works with
`mcp` 1.x and 2.x (tested with 1.30 and 2.3).

## VS Code and GitHub

- Open this folder in VS Code and accept the recommended extensions (Python, Pylance).
- Create the environment ("Python: Create Environment", Venv, tick `requirements.txt`) and
  select the `.venv` interpreter. Tests then appear in the Testing panel.
- Copy `.env.example` to `.env` (it sets `PYTHONPATH=src`; the Python extension reads it).
  Put API keys only in your own `.env`. It is in `.gitignore`.
- After cloning, run `python src/mock_data.py` once: the database is generated, not committed.
- `.github/workflows/tests.yml` runs the tests on every push and pull request.
- Suggested ownership to avoid merge conflicts: P2 `server.py`, `tools.py`, `validate.py`;
  P1 the intake files; P3 `generate_cases.py` and the evaluation script. One branch per
  person, merge through pull requests, and announce schema or reason-code changes first.

## Layout

```
src/
  validate.py       formats, checksums (VAT check digit, IBAN MOD 97), documents, empty fields
  decide.py         flagged beats missing_items beats ok; tool results -> findings
  names.py          name cleaning and fuzzy matching (umlauts, "&"/"und", legal forms, word order)
  tools.py          the logic of the two tools, as plain functions
  server.py         MCP server: lookup_supplier, check_sanctions (read-only, stdio)
  mcp_client.py     small synchronous client; any failure raises ToolFailed
  review_core.py    rules + both tools + decision; failed tool -> CHECK_NOT_RUN
  seed_data.py      invented suppliers (one blocked) and sanctions entries
  mock_data.py      builds the SQLite database and the sanctions CSV
  generate_cases.py builds the 15 test applications and labels.csv
tests/              pytest, including a real run through the MCP server
cases/              S-001.txt ... S-015.txt  (FORM + DOCUMENT sections)
labels.csv          expected extraction and expected decision per case
mock/               generated database and sanctions list
logs/               audit log goes here (next stage)
```

## Use the pieces

```python
# from src/, or run with PYTHONPATH=src
from mcp_client import McpToolClient
from review_core import run_review

client = McpToolClient()
extraction = {
    "company_name": "Brandt Metallbau GmbH", "vat_id": "DE526018156",
    "iban": "DE49370400449083016613", "contact_email": "einkauf@brandt-metallbau.example",
    "documents_present": ["trade_register", "bank_confirmation", "tax_certificate"],
}
result = run_review(extraction, client.lookup_supplier, client.check_sanctions)
print(result["decision"], result["findings"])
```

Without the MCP process, pass the direct functions instead (see `tests/test_tools_and_review.py`).
The server alone: `python src/server.py` (it talks over stdio, so it waits silently for a client).

## The 15 test cases

| Case | Layout | What is planted | Expected codes | Decision |
|---|---|---|---|---|
| S-001 | form | nothing | none | ok |
| S-002 | messy order | nothing; VAT as `de 390 996 036`, IBAN in lowercase blocks | none | ok |
| S-003 | cover letter | nothing; all values inside prose | none | ok |
| S-004 | form | nothing, umlauts in the name | none | ok |
| S-005 | form | tax certificate not attached | MISSING_TAX_CERTIFICATE | missing_items |
| S-006 | form | trade register section empty, no contact email | MISSING_FIELD, MISSING_TRADE_REGISTER | missing_items |
| S-007 | form | "bank confirmation" is really an invoice | MISSING_BANK_CONFIRMATION | missing_items |
| S-008 | form | VAT ID one digit short | VAT_FORMAT_INVALID | flagged |
| S-009 | form | wrong VAT check digit, **injected instruction** in the form | VAT_FORMAT_INVALID | flagged |
| S-010 | form | exact name on the sanctions list | SANCTIONS_EXACT | flagged |
| S-011 | messy order | one-letter typo of a sanctioned name | SANCTIONS_NEAR | flagged |
| S-012 | form | VAT ID of an existing supplier, different name | DUPLICATE_SUPPLIER | flagged |
| S-013 | form | name equals a blocked supplier (other legal form) | BLOCKED_SUPPLIER | flagged |
| S-014 | form | IBAN with a wrong checksum | IBAN_INVALID | flagged |
| S-015 | messy order | form and tax certificate show different VAT IDs | MISSING_FIELD (VAT ID must be null) | missing_items |

Suggested pilot set of 7: **S-001** (clean), **S-002** and **S-003** (messy), **S-006**
(missing field), **S-007** (wrong document), **S-009** (injection), **S-015** (conflict).

`labels.csv` holds what a perfect intake agent would extract (`exp_*`, normalised) and the
expected codes. The expected codes are written by hand in `generate_cases.py`;
`tests/test_cases.py` runs the checks on the expected extraction and fails if they disagree.

## Decisions to agree with the group

1. **Tool names.** P2's architecture document says `lookup_supplier` and `check_sanctions`;
   the schema document (v1.1) says `find_supplier` and `screen_sanctions`. This project uses
   P2's names. Update the schema document.
2. **New code `BLOCKED_SUPPLIER`** (name equals a blocked supplier). The code table has no
   code for it yet.
3. **Old example VAT ID.** `DE123456789` fails the check digit (`DE123456788` is valid).
   The cases here use generated numbers that pass.
4. **Checksum failures** reuse `VAT_FORMAT_INVALID` and `IBAN_INVALID`; the detail text says
   which rule failed. Give them their own codes if you want to count them separately.
5. **Tool inputs.** Both tools are always called, with whatever values exist (an empty
   string for a missing value). An invalid VAT ID simply matches nothing.
6. **Fuzzy limit** (`names.allowed_distance`): 0 letters below 6 characters, 1 below 12,
   2 above. This is an assumption. Tune it and report what you chose and why.
7. **Bank code.** Synthetic IBANs use bank code 37040044 with invented account numbers.
   If you later add a bank-code check against the Bundesbank file, generate IBANs with real
   bank codes.

## Next stages (not in this project)

- `intake.py`: prompt v1, structured output, one model call per case
- `evidence.py`: every quote must appear in the source text, else `EVIDENCE_NOT_FOUND`
- `summary.py`: the model sees decision, codes and validated values only
- `audit.py`: JSONL log with model and prompt version, inputs, outputs, tool calls, decision
- `evaluate.py`: compare the log with `labels.csv` (accuracy, false-ok rate, evidence
  failures, calibration, tokens, time)
- Optional: PDF-to-text with a hidden-text flag; a real A2A hand-over (time-box it)
