# Orca Cloud Profiles

Printbuddy can connect to **Orca Cloud** and make your cloud-synced printer, process, and filament profiles available when preparing a slice.

The integration is intentionally **read-only**. Printbuddy can read and use profiles from Orca Cloud; it does not create, edit, delete, or push profiles back to Orca Cloud.

## Requirements

- A working Printbuddy installation.
- An Orca Cloud account that contains the profiles you want to use.
- A user with permission to manage Printbuddy settings/profiles.
- Internet access from the Printbuddy server to Orca Cloud.

## Connect Orca Cloud

1. Open **Profiles** in Printbuddy.
2. Select the **Orca Cloud** tab.
3. Choose **Connect Orca Cloud**.
4. Printbuddy displays a device code and opens, or provides a link to, the Orca Cloud approval page.
5. Sign in to Orca Cloud there and approve the code.
6. Return to Printbuddy once pairing completes.

Printbuddy uses the OAuth 2.0 device-authorization flow. Your Orca Cloud password is entered only on Orca Cloud's approval page and is never supplied to Printbuddy.

## Use synced profiles

After pairing, use the Profiles page to browse the available Orca Cloud preset tiers:

- **Printer** profiles
- **Process** profiles
- **Filament** profiles

When slicing, choose Orca Cloud profiles in the matching preset selector. Printbuddy resolves the selected profiles as a read-only source and uses them for that slice request.

If a profile is missing or does not match the selected printer/nozzle/material combination, select a compatible profile or use a local Printbuddy preset instead.

## Disconnect or reconnect

Use **Disconnect** on the Orca Cloud tab to remove the connection from Printbuddy. This removes Printbuddy's authorization data; it does not delete any Orca Cloud profiles.

Reconnect if access was denied, expired, revoked in Orca Cloud, or moved to a different account.

## Security and privacy

- Printbuddy requests the read-only `sync:read` scope only.
- Pairing credentials are stored server-side and are not shown in the browser.
- OAuth refresh credentials can rotate; if the connection expires, reconnect instead of repeatedly retrying a failed pairing.
- Printbuddy never asks for an Orca Cloud password and does not expose profile-write controls.

## Troubleshooting

### The approval code expires or is denied

Start a new pairing attempt from **Profiles → Orca Cloud**. Device codes are short-lived and cannot be reused.

### No profiles appear

Check that the correct Orca Cloud account was approved and that it contains synced presets. Disconnect and reconnect if the account is wrong or authorization was revoked.

### A profile cannot be selected for a slice

Profile availability is source- and compatibility-aware. Confirm that the selected printer, process, and filament profiles belong to a compatible combination. Use a local preset where an Orca Cloud preset is not suitable.
