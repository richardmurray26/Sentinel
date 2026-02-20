# Sentinel Windows Security Events — Modernized Hunting Queries

This package contains ASIM-normalised, universal versions of the Windows Security Events hunting queries converted so far.

## Structure
- `converted-kql/` — Raw KQL queries.
- `converted-yaml/` — Sentinel hunting query YAML wrappers.
- `manifest.json` — Index of included files.

## Notes
- Queries are designed to prefer ASIM tables when available and gracefully fall back to native `SecurityEvent` when not.
- Tuning might be required per environment (allow-lists, VIP lists, baseline periods).
