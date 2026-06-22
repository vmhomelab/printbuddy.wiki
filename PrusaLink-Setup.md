# PrusaLink Setup

Use PrusaLink for printers exposing the local PrusaLink HTTP API.

## Requirements

- Printer reachable from the Printbuddy host.
- PrusaLink enabled.
- PrusaLink username/password or API secret.
- Optional external camera URL.

## Typical URL

```text
http://<printer-ip>/
```

If your printer uses a custom port, preserve it in the API URL, for example:

```text
http://<printer-ip>:8087/
```

## Add the printer

1. Add printer.
2. Choose PrusaLink.
3. Enter the printer IP/hostname and API URL.
4. Enter the PrusaLink secret/password as required.
5. Choose the closest model.
6. Add a camera URL if needed.

## Notes

PrusaLink is not Moonraker. Printbuddy must use PrusaLink-specific HTTP endpoints for job/status actions instead of Moonraker G-code transport.

## Current Printbuddy capabilities

Printbuddy's PrusaLink support is aimed at safe local management through the printer's own HTTP API.

Supported today:

- Connection testing against the local PrusaLink API.
- Reading printer status, job state, progress, temperatures, and current filename where the printer exposes them.
- Uploading ready-to-print `.gcode` and `.bgcode` files to the printer's USB storage.
- Deleting files from the printer's USB storage through the same PrusaLink file API.
- Starting already uploaded files through the PrusaLink file endpoint when the printer accepts the request.
- Pause, resume, and cancel job actions where a current PrusaLink job ID is available.

For modern PrusaLink printers such as the CORE One, files are stored on the printer's USB storage. The relevant file API shape is:

```text
/api/v1/files/usb/<file-name>.gcode
```

That means Printbuddy should treat PrusaLink file upload and deletion as USB-file operations, not as Bambu FTP/SD-card operations and not as Moonraker `gcodes` storage.

What works in this flow:

- Uploading sliced `.gcode` / `.bgcode` files to USB storage.
- Listing files reported by the PrusaLink file API.
- Deleting uploaded files from USB storage.

What is intentionally limited:

- Printbuddy does not generate arbitrary PrusaLink movement, extrusion, temperature-target, or raw G-code commands through the modern API.
- Bambu-only print options such as AMS handling, calibration flags, and FTP behavior do not apply to PrusaLink printers.
- Moonraker-only controls do not apply to PrusaLink printers.

Manual controls through the PrusaLink API are currently not supported. This is a limitation of the modern PrusaLink API: it does not expose the same real-time movement, extrusion, temperature-target, or G-code-control endpoints that Moonraker/Klipper provides.
