# Printbuddy Wiki

Printbuddy is a self-hosted print archive and management dashboard for **Bambu Lab**, **Klipper/Moonraker**, and **PrusaLink** printers.

> **Status:** Printbuddy is still under active development. Test from the `dev` branch when validating new work; use `main` / `latest` only for stable deployments.

## Wiki structure

### Getting Started

- [What is Printbuddy?](What-is-Printbuddy)
- [Supported Printers](Supported-Printers)
- [Requirements](Requirements)
- [First Setup](First-Setup)

### Installation

- [Docker Compose](Docker-Compose)
- [Windows Installer](Windows-Installer)
- [Native Linux](Native-Linux)
- [Development Builds](Development-Builds)

### Configuration

- [Add a Printer](Add-a-Printer)
- [Bambu Lab Setup](Bambu-Lab-Setup)
- [Klipper / Moonraker Setup](Klipper-Moonraker-Setup)
- [PrusaLink Setup](PrusaLink-Setup)
- [Camera Setup](Camera-Setup)
- [Network & Firewall](Network-Firewall)

### Features

- [Dashboard](Dashboard)
- [Print Archive](Print-Archive)
- [Printer Management](Printer-Management)
- [Inventory & Spool Creation](Inventory-Spool-Creation)
- [Filename-Based Spool Tracking](Filename-Based-Spool-Tracking)
- [Virtual Printer](Virtual-Printer)
- [Queue / Review / Proxy Modes](Queue-Review-Proxy-Modes)
- [Backups](Backups)

### Maintenance

- [Updating Printbuddy](Updating)
- [Self-update sidecar](Self-Update-Sidecar)
- [Backups & Restore](Backups-Restore)
- [Logs](Logs)
- [Migration from Bambuddy](Migration-from-Bambuddy)

### Troubleshooting

- [Docker Issues](Docker-Issues)
- [Windows Installer Issues](Windows-Installer-Issues)
- [Printer Connection Issues](Printer-Connection-Issues)
- [Virtual Printer Issues](Virtual-Printer-Issues)
- [Camera Issues](Camera-Issues)
- [Common Error Messages](Common-Error-Messages)

### Development

- [Branch Policy](Branch-Policy)
- [Dev Builds](Development-Builds)
- [Contributing](Contributing)
- [Repository Workflow](Repository-Workflow)

## Correct project references

Use the Printbuddy fork/repository and image names:

```text
Repository:      https://github.com/vmhomelab/Printbuddy
Container image: docker.io/vmhomelabde/printbuddy
Stable tag:      docker.io/vmhomelabde/printbuddy:latest
Dev tag:         docker.io/vmhomelabde/printbuddy:dev
Compose file:    https://raw.githubusercontent.com/vmhomelab/Printbuddy/main/docker-compose.yml
```

Do **not** use the old pre-fork image or raw URLs such as `ghcr.io/maziggy/bambuddy` or `raw.githubusercontent.com/maziggy/bambuddy/...`.

## Repository workflow

Development happens on `dev` first:

1. Commit and push work to `dev`.
2. Test from `dev`.
3. Merge approved changes into `main`.
4. Release from `main`.
