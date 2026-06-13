# Print Archive

The print archive keeps a history of jobs and related metadata so previous prints can be reviewed later.

## Typical archive data

Depending on the job source and provider, archived entries may include:

- File name and print name.
- Printer used.
- Start/end status.
- Duration and timestamps.
- Material or filament information where available.
- Thumbnails, model previews, or attached images where supported.
- Notes or failure analysis.

## Why it matters

The archive helps answer questions such as:

- Which printer produced this part?
- Which file version was used?
- How long did the print take?
- Was a failed print repeated successfully later?
- Which filament or spool was involved?

## Storage note

Archive data can grow quickly. Make sure `/app/data` is on persistent storage and included in backups.
