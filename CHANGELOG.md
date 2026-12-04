# Changelog

## 1.3.1 - 2026-12-04

- **Scan summary by file report has color**, like the other reports, on screen and in the PDF:
  - severity column headers and counts use the colored severity labels
  - the CAT I and Overdue boxes at the top are colored when not zero
  - overdue counts and login problems are red
  - closed % is green when above zero

## 1.3.0 - 2026-12-04

- **Reports tab.** Every report in one place: pick a report, see a live preview on screen, then print or save it as PDF. Each report has a matching CSV button where there is one. System, preparer and marking can be edited right there, and the preview updates as you type. The reports:
  - Executive summary (new): one page for leadership with headline numbers, severity table, top open fixes, most overdue and exceptions
  - Scan summary by file (new): each zip with its totals, and every .nessus inside it with scan name, policy, dates, hosts, findings by severity, CAT I, open, closed, overdue and login problems. Has a matching CSV.
  - Remediation progress
  - Open fix plan
  - Overdue findings (new)
  - Exceptions and tracked items (new)
  - Host worksheets: now prints many hosts, one per page (all hosts, hosts with open findings, or hosts with overdue findings)
  - Scan health (new)
  - Scan comparison
- **Statuses and notes.** Every fix action has a status panel with these fields:
  - Status: Open, Waiting on vendor, POA&M, Risk accepted, False positive or Done
  - Ticket / CR number
  - POA&M milestone date
  - Notes

  Each host row can also have its own status and note, which take priority over the fix-wide status. For example, one host can be a false positive while the rest are Done. Status tags show in the Fix Plan header.
- **Closed and exceptions.** Done, False positive and Risk accepted count as closed. "Hide done" is now "Hide closed". POA&M items use their milestone date as the due date. The Remediated tab and progress PDF show:
  - closed percent and counts by status
  - an "Exceptions and tracked items" table with ticket, milestone and notes
- **eMASS POA&M export.** A CSV with one row per open fix action, in eMASS POA&M template column order (Control Vulnerability Description through Resulting Residual Risk after Proposed Mitigations). It includes:
  - plugin IDs as Security Checks
  - Ongoing or Risk Accepted status
  - scheduled completion from the milestone or due date
  - remaining devices with IPs
  - severity mapped to Very Low through Very High
  - Office/Org and Controls / APs from Settings (default SI-2)
  - ticket and notes in Comments
- Findings CSV adds Ticket and POA&M Milestone columns. Status shows the real status, and Comments holds the notes.
- **Scan health tab.** Checks each host's login status using Tenable's credential plugins:
  - Problem: 21745, 104410, 110723, 26917, or no credentials in 19506
  - Warning: 110385, 117885, 24786, 10428, 117886, or the scan is more than 30 days old
  - OK: 117887, 141118, 110095

  The tab shows what's wrong and the plugin output for each host, with buttons to copy problem host names or IPs and a CSV export. The Overview warning and the Hosts tab "Scan" column use it, and the progress PDF lists hosts with login problems.
- **Compare scans: no false "fixed".** Findings that disappear from a host with a login problem in the current scan go into a separate "Gone but unconfirmed" group instead of counting as fixed.
- **Scan picking moved into Scan file details.** The dark Scans bar is gone. Check scans in the View column of Scan file details, which now has a check-all box that shows a half-checked dash when only some scans are checked. The "Viewing N of M scans · hosts" count shows in its title line, or a warning when nothing is checked.
- Session file saves fix and host statuses, notes, tickets and milestones.
- Sample data includes a login failure and a privilege warning to demo Scan health.

## 1.2.1 - 2026-12-03

- **Done checkbox for each host.** Each fix's Affected hosts list has a Done checkbox on every host row, and the Hosts tab worksheet has a matching Done column. The two stay in sync.
  - Checking the last host marks the whole fix complete.
  - Unchecking a host on a completed fix reopens it and keeps the other hosts checked.
  - Unchecking the fix-level Done clears all its host checks.
- A partly done fix shows an "N/M hosts done" tag in the Fix Plan.
- Remediated tab and progress PDF have an "In progress, some hosts done" section listing the hosts still remaining.
- Progress numbers, overdue counts, the "Hide done" filter, CSV Status columns and the scan comparison's "marked done but still detected" check all count each host.
- The remediated CSV has a Status column (Complete, or Partial: N of M hosts).
- The session file saves and restores host checks.

## 1.2.0 - 2026-12-03

- **Scan checkboxes.** A Scans bar at the top lists every loaded scan with a checkbox, plus All and None buttons, so you can view any combination of scans. Every tab, export and PDF uses only the checked scans. Newly loaded scans start checked.
- **Zip files.** Load one or many .zip files at once. Every .nessus and .csv inside is loaded as its own scan, including zips inside zips. Folders, non-scan files and Mac `__MACOSX` entries are skipped. Password-protected zips and zips over 4 GB give a clear message. Unzipping runs offline with the browser's built-in decompression, and falls back to a built-in decompressor on older browsers. Baseline scans can be zips too.
- **Zip-first start screen.** The start screen's main button, **Choose .zip files**, opens a picker that shows only .zip files. Loose .nessus or .csv files have their own button. The header button is now **Load scans** and takes any of them.
- **Scan file details.** For each loaded file it shows a View checkbox, role (current or baseline), scan name, policy, scan dates, hosts, rows, file size and load time. There's a Remove button to unload one file without clearing everything.
- PDF headers list the scans included, with host counts and scan dates.
- The "scanned without credentials" warning only lists hosts in the checked scans.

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
