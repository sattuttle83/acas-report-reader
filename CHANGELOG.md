# Changelog

## 1.0.0 - 2026-12-01

First release.

- Parses `.nessus` XML, Tenable.sc CSV and Nessus CSV files, and merges multiple files.
- Fix Plan groups findings by product or patch. Each fix gives the recommended action from the newest plugin, plus the path, installed version and fixed version for each host.
- Overview, Hosts and Vulnerabilities views.
- Warns about hosts scanned without credentials.
- Done tracking and a Remediated progress tab.
- CSV exports: fix plan, findings worksheet, remediated list, one host, one fix.
- PDF reports through print-to-PDF: progress report, open fix plan, host worksheet. Each has a header on every page and an optional marking.
- Built-in sample data for demo and training.
