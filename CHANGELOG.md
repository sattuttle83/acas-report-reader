# Changelog

## 1.1.0 - 2026-12-01

- **Compare scans.** Load last cycle's scan as a baseline. Findings are sorted into fixed (confirmed by rescan), new, still open and not rescanned, with a net change table by severity.
  - Flags fix actions marked Done that are still detected.
  - Offers to mark Done any fix actions the rescan fully cleared.
  - Comparison PDF report and CSV export.
- **Due dates.** Set the number of days per severity on the Settings tab, and choose the start date (patch publication, vulnerability publication, or first discovered from Tenable.sc CSV).
  - Overdue and due-soon badges in the Fix Plan.
  - An Overdue column in Hosts and Overdue and Due-within-7-days cards in Overview.
  - An "Overdue only" filter.
  - Due Date and Days Until Due columns in CSV exports, and a Due column plus overdue count in the progress PDF.
- **Session file.** Save or load a .json file with your Done marks (with dates), report details and due-date settings. It holds no scan data. Loading it merges with the Done marks already in the browser. You can also drop it onto the page with your scans.
- Progress report and Remediated tab show counts confirmed by rescan when a baseline is loaded.
- Tenable.sc CSV "First Discovered" column is now read. Protocol is matched case-insensitively across .nessus and CSV.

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
