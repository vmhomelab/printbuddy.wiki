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

Manual controls through the PrusaLink API are currently not supported. This is a limitation of the modern PrusaLink API: it does not expose the same real-time movement, extrusion, temperature-target, or G-code-control endpoints that Moonraker/Klipper provides.
