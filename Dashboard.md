# Dashboard

The dashboard is the main overview for your printer fleet.

## What it shows

Depending on provider support and printer state, dashboard cards can show:

- Printer name, provider, model, and location.
- Online/offline state.
- Current job and progress.
- Nozzle and bed temperatures.
- Camera shortcut.
- Quick actions supported by that printer provider.
- Warnings or diagnostic state where available.

## Provider differences

A Bambu printer, a Moonraker printer, and a PrusaLink printer do not expose identical data. Printbuddy normalizes common fields where possible and hides provider-specific controls where they are not safe or implemented.

## If a card looks empty

Check:

1. The printer API URL is correct.
2. The Printbuddy host can reach the printer.
3. The provider type matches the printer.
4. Logs for connection or validation errors.
5. Camera URL separately from printer API URL.
