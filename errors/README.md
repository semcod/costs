# Error Catalog — semcod/costs

Consumer error catalog required by `wellmanifest/logs` for `semcod/costs`.

## Operational Error Surface

`semcod/costs` is an AI-cost accounting CLI and library (`src/`, `benchmarks/`, `scripts/`). Runtime and validation failures surface as standard Python exceptions and non-zero CLI exit codes rather than custom structured error codes.

## Emitted Structured Error Codes

| Code | Runbook | Summary |
| --- | --- | --- |

## Runbook Registration Rule

Whenever `semcod/costs` introduces a custom structured error code `{CODE}`, register it in the table above with a matching `errors/{CODE}.md` runbook.
