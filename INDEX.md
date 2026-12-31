# Index
| Case | Claim | Log |
|---|---|---|
| validation_fields | fields | logs/run.log:2 |
| ledger_hash_index | hash/index | logs/run.log:3 |
| full_flag | full validation | logs/run.log:4 |
| signature_present | signature | logs/run.log:5 |
| sequence_monotonic | sequence | logs/run.log:6 |
| partial_rejected | partial rejected | logs/run.log:7 |
ALL_CHECKS_PASSED logs/run.log:8 Rerun python3 check_validations.py; sha256sum -c MANIFEST.sha256
