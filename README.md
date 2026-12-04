# ACAS Report Reader

A single-file, offline HTML app that turns ACAS (Nessus / Tenable.sc) scan results into a work plan that system engineers can act on, and tracks remediation progress for reporting.

Built for closed (air-gapped) environments. It needs no network, server, install or outside libraries. Open the HTML file in Edge or Chrome. Scan data stays in the browser and is never uploaded.

## Usage

1. Copy `acas-report-reader-vX.Y.Z.html` to the workstation.
2. Open it in Edge or Chrome.
3. Drag in one or more scan files, or click **Load scan files**.

### Supported inputs

- `.nessus` (Nessus v2 XML) scan results
- Tenable.sc CSV exports (Vulnerability Detail List gives the most detail)
- Nessus CSV exports
- `.zip` files containing any of the above

Load several files, or one or more `.zip` files containing scans (zips inside zips work too), and they are merged with duplicate host, plugin and port entries dropped. Open **Scan file details** to choose which scans to view. Use the View checkboxes, or the check-all box at the top. It also shows each file's scan name, policy, dates and host count, and lets you remove a file.

## Features

- **Fix Plan.** Groups findings by the actual work. For example, every "Google Chrome < x.y" plugin becomes one *Google Chrome* fix, and monthly Windows KBs become one cumulative-update fix. Each fix shows:
  - the solution from the newest plugin in the group
  - IAVA/IAVB references
  - affected hosts with path, installed version and fixed version, taken from the plugin output
  - copy buttons for host names and IPs
- **Remediated.** Mark a whole fix **Done**, or check off each host as you finish it. Checking the last host completes the fix. The tab shows:
  - percent complete, by severity and for CAT I
  - hosts that are fully remediated
  - progress for each host
  - an undo button for each fix
- **Compare scans.** Load the previous scan as a baseline to see:
  - fixed findings, confirmed by rescan
  - new findings, still-open findings and hosts that weren't rescanned
  - the net change by severity
  - fix actions marked Done that are still detected

  It also offers to mark Done any fixes the rescan fully cleared.
- **Due dates.** Set the number of days per severity on the Settings tab. Overdue and due-soon badges, an "Overdue only" filter and due-date columns run through the views, CSVs and PDFs.
- **Session file.** Save your Done marks, report details and due-date settings to a .json file and load it later, on another machine or by a teammate. It contains no scan data.
- **Reports.** One tab for every report, with a live preview, print or save as PDF, and a matching CSV. Includes a one-page executive summary and overdue, exceptions, scan health and multi-host worksheet reports.
- **Statuses and notes.** Set each fix, or a single host, to Open, Waiting on vendor, POA&M, Risk accepted, False positive or Done, with a ticket/CR number, POA&M milestone date and notes. Exceptions show in the Remediated tab and progress PDF.
- **eMASS POA&M export.** A CSV in eMASS POA&M template column order, ready to paste into your template.
- **Scan health.** Flags hosts with login failures, insufficient privileges or missing credentials, using Tenable's credential plugins. Fixes on those hosts aren't counted as confirmed by a rescan.
- **Overview.** Severity counts, exploitable findings, the fixes that clear the most findings, the most exposed hosts, and patch age buckets. It warns about hosts that were scanned without credentials.
- **Hosts.** A worksheet for each host, listing its fix actions by severity.
- **Vulnerabilities.** A view for each plugin with the synopsis, solution, CVEs and the plugin output for each host.
- **Exports.**
  - CSV: fix plan, findings worksheet with Status, Ticket, Milestone and Comments columns, eMASS POA&M, remediated list, and a CSV for each host or fix
  - PDF: remediation progress report, open fix plan, scan comparison, and host worksheet. Each report has a header on every page and an optional marking (for example, CUI) at the top and bottom.

### PDF export

The PDF buttons open the browser's print dialog. Choose **Save as PDF** or **Microsoft Print to PDF** as the printer. Set the system name, preparer and marking on the Remediated tab.

## Notes

- **CAT levels.** CAT comes from the plugin's STIG severity. If a plugin has none, it is worked out from Nessus severity (Critical/High = CAT I, Medium = CAT II, Low = CAT III) and shown with a dashed outline.
- **Done marks.** These are saved in that browser's local storage. Use **Settings > Save session file** to keep them, move them to another machine or share them.
- **Scan comparison.** Findings are matched by host, plugin, port and protocol. A finding counts as fixed only if its host appears in the current scan. Hosts whose IP changes between scans (DHCP) show up as not rescanned in the baseline and new in the current scan.
- **Remediated status.** This is attested by the engineer who marks it. Confirm closure with the next ACAS scan.
- **Scan data.** Never commit scan files to this repo. `.gitignore` excludes `.nessus`, `.csv`, `.pdf` and `.json` (session files).

## Versioning

The version is in the file name and in the app header. See [CHANGELOG.md](CHANGELOG.md).
