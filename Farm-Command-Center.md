The Farm Command Center is Printbuddy’s high-level operations dashboard for managing a multi-printer farm. It is designed as the “control room” view: quick printer status, active production work, fleet groups, queue health, inventory warnings, maintenance attention, and a dedicated TV Mode for wall displays or shop-floor monitors.

Use it when you want a fast answer to:
* Which printers are currently printing?
* Which printers are paused, idle, offline, or in alert state?
* What production projects are active?
* Which queue items are running or waiting?
* Are any filament spools low?
* Is maintenance due soon?
* Do I need operator attention somewhere?
* Can I open a full-screen farm monitor on another display?


---
## Opening the Farm Command Center
In Printbuddy, open: Farm Command Center
The page is also linked from the main application navigation when the feature is available.

From the Farm Command Center, you can open TV Mode using the TV Mode button/link.


---
## What the Farm Command Center shows
The Command Center combines several live data sources into one overview.
<img width="1548" height="917" alt="grafik" src="https://github.com/user-attachments/assets/a3bb44a3-5173-4b8a-8635-a942dc3a7511" />


### Printer fleet state

| State | Meaning |
|---|---|
| Printing | Printer is actively running a job |
| Paused | Printer is paused and may need operator attention |
| Idle | Printer is online and ready |
| Alert | Printer reports an error or HMS condition |
| Offline | Printer is unreachable or not connected |

Printer states use the same shared status classification logic as other Printbuddy views, so stale completed print metadata should not incorrectly count as active printing.


---
## Printer groups
Farm Command Center supports printer fleet groups.
<img width="1503" height="200" alt="grafik" src="https://github.com/user-attachments/assets/2a65961f-2d84-41d1-a9ef-769f2ca7584a" />

Groups are useful when you split printers by:
* room
* rack
* material type
* customer/production line
* printer model
* maintenance zone
* operator responsibility

Examples:

Rack A
Bambu Lab
Klipper Printers
High Temperature
Prototype Bench
Production Farm

Groups are stored as printer fleet groups and are mapped by printer ID. A printer can be shown as part of its configured group, helping you understand capacity and problems by area instead of looking at a flat printer list.

---
## Active projects
<img width="1508" height="260" alt="grafik" src="https://github.com/user-attachments/assets/a3ecc273-e23a-48cb-9296-8e3b3c7f9e53" />

The dashboard shows currently active production projects and summarizes their progress.

For each active project, Printbuddy can show:
* project name
* project description
* project color
* completed parts / target parts
* completed plates / target plates
* queue count
* failed count
* overall progress percentage

Progress is calculated from project data when available:

1. progress_percent, if the project provides it
1. completed parts vs target parts
1. completed plates vs target plates

This makes Farm Command Center useful for batch production work, not just individual printer monitoring.

---
## Active project work
Farm Command Center also tries to connect active projects to live and queued work.

It checks:
* queue items linked to a project
* queue items currently pending or printing
* running printer jobs that appear to match an active project name

This allows the Command Center to show a short “what is actually happening right now” list for each active project.

Example:
`Demo Bambu Lab P1S - Gridfinity Tray - 42%`
`Voron 2.4 - Cable Clip Batch`
`Queued: Honeycomb Wall Panel`

_This is intentionally a dashboard-level summary. For deeper project details, use the project pages._

---
## Queue overview
The Command Center includes queue awareness, including:
* queued work
* currently printing queue items
* completed items
* failed items
* project-linked queue work

This is especially useful when running multiple printers because you can quickly see whether the farm is blocked by printer availability, failed jobs, or lack of queued work.

---
## Alerts and operator attention

Farm Command Center builds an alert list from multiple sources.

### Printer alerts

Printer alerts include:
* printer error state
* HMS errors
* paused printers
* offline printers

Examples:
`PRINTER OFFLINE`
`PRINT PAUSED`
`Printer reported an alert state`
`3 printer errors reported`

### Low filament alerts

Farm Command Center checks inventory/spool data and reports low filament.

A spool is considered low when its remaining percentage is below its configured low-stock threshold, or the global default threshold if the spool has no custom value.

The remaining percentage is calculated from:
`(label weight - used weight) / label weight`

### Maintenance alerts

Maintenance alerts are based on enabled maintenance items that are either:
* due
* approaching the warning threshold

This allows the Command Center to highlight machines that need attention before failures become production blockers.

---
## Top clock and live status

The Farm Command Center includes a live clock in the top right.

It displays:
* current time
* current date
* live status indicator

This makes the page suitable for a control-room display or a browser tab left open on a shop-floor screen.

---
## TV Mode / Print Farm Monitor
<img width="1872" height="1302" alt="grafik" src="https://github.com/user-attachments/assets/e9be38da-1feb-47f0-ad53-70b1c43b8617" />

The TV Mode is the display-focused version of the farm overview.

Open it from the Farm Command Center via: `TV Mode`

TV Mode is intended for:
* wall-mounted displays
* tablets
* kiosk browsers
* monitoring screens
* always-on production dashboards

### What TV Mode shows

TV Mode focuses on the information you need at a glance:

**Top header**
<img width="1906" height="152" alt="grafik" src="https://github.com/user-attachments/assets/e0c6eff8-ee9c-4168-a777-fb51d54897a4" />

The header includes:
* current time
* current date
* total printers
* printing printers
* idle printers
* offline printers
* queue size
* active alerts

**Main status strip**
<img width="1547" height="106" alt="grafik" src="https://github.com/user-attachments/assets/61bdafaf-7359-44e7-8133-4ccbd18896db" />

* The status strip shows:
* number of active printing printers
* next expected completion
* farm utilization percentage

**Printer cards**
<img width="1539" height="870" alt="grafik" src="https://github.com/user-attachments/assets/794cd4e7-d703-4073-8fca-f2ce506ae326" />

Each printer card can show:
* printer image/model
* printer name
* location
* state badge
* current job
* progress percentage
* progress bar
* ETA
* remaining duration
* current layer / total layers
* nozzle temperature
* bed temperature
* active/loaded filament or spool

The printer cards use the shared Printbuddy printer-state logic, so idle or finished printers should not be shown as actively printing just because stale completed job metadata still exists.

---
## Spool and filament display in TV Mode

TV Mode uses the shared active spool resolution logic also used by the printer card path.

It can resolve:
* non-AMS loaded spool
* external spool
* AMS slot
* AMS-HT style slot data
* CFS-style slot data where available
* local inventory assignments
* Spoolman slot assignments
* printer telemetry fallback when no assignment exists

This means TV Mode should show the spool for the active slot instead of simply showing the first AMS tray with filament data.

For example, if a printer is actively using AMS tray 2 and that slot is assigned to a Spoolman spool, TV Mode should display that assigned spool.

TV Mode view:
<img width="309" height="429" alt="grafik" src="https://github.com/user-attachments/assets/59959126-11d1-4cd6-988d-5aa054136ff2" />

Printers tab view:
<img width="550" height="638" alt="grafik" src="https://github.com/user-attachments/assets/55f8cc0a-ee96-408e-9442-1538740fe97a" />

---
## Active projects panel

TV Mode includes an Active Projects panel beside the printer grid.
<img width="358" height="489" alt="grafik" src="https://github.com/user-attachments/assets/e0b22e0d-5f8e-4ab0-b071-ce5cab8e2a4a" />


It shows:
* active project name
* project description
* progress percentage
* progress bar
* completed parts / target parts
* queued count
* failed count

This panel is intentionally compact so it works on monitoring screens.

---
## Alerts panel

<img width="363" height="255" alt="grafik" src="https://github.com/user-attachments/assets/4bc13d2e-562d-4f56-9c49-e4e396ce2c72" />

TV Mode includes an Alerts panel with active issues from:
* printers
* inventory
* maintenance

---
## Recent activity panel

<img width="362" height="283" alt="grafik" src="https://github.com/user-attachments/assets/7fddf5d2-45a1-4bed-bea4-9a2f4aa4b31c" />

The Recent Activity panel summarizes recent printer activity, such as:
* printing
* paused
* stopped
* offline
* error

It is not a full audit log. It is a compact status feed for the monitoring screen.

---
## Refresh behavior

TV Mode refreshes live data automatically.

The default refresh interval is: `15 seconds`
The refresh interval is controlled by the UI preference:
<img width="741" height="627" alt="grafik" src="https://github.com/user-attachments/assets/3596ecf1-7bd1-46ee-a45d-5b32abb60997" />

Valid values are normalized between: 5 seconds and 300 seconds

TV Mode refreshes:
* printers
* printer statuses
* queue
* active projects
* local inventory assignments
* local spools
* Spoolman inventory spools, when Spoolman is enabled
* Spoolman slot assignments, when Spoolman is enabled
* maintenance overview

The clock updates independently every second.

---
## Responsive layout

TV Mode is designed to adapt to the browser window size.

The layout uses a responsive grid:
* printer cards resize and reflow based on available width
* the status strip stays aligned with the printer-card column
* the right sidebar stays inside the viewport
* active project and alert cards truncate long text instead of forcing horizontal overflow
* narrow windows collapse the sidebar below the main printer column

If the browser window is resized, TV Mode should adapt without requiring a page reload.

---
## Notes and limitations

* TV Mode is a monitoring view, not a replacement for the full printer detail page.
* It intentionally shows a compact subset of printer controls and state.
* Project matching for running prints can use queue links or project-name matching, so exact project linkage is more reliable than filename similarity.
* If printer telemetry does not report an active tray, spool display falls back to available assignment or telemetry data.
* Very long project names, descriptions, spool names, or filenames are truncated to protect the TV layout.

---


