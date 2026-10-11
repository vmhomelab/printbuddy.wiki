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

## File Manager and library improvements

The File Manager keeps printable files and imported source projects together in the local library.

- Select multiple library files and use **Download selected** to receive one ZIP archive.
- Printbuddy detects and displays available filament/material metadata from G-code files, including Elegoo-generated G-code where the source file provides it.
- MakerWorld imports can retain local source details, gallery images, and a cover thumbnail. See [MakerWorld Import](MakerWorld-Import) for the import and archival workflow.

Metadata is only as complete as the source file or provider exposes; a missing material badge does not mean the print used no filament.

## Storage note

Archive data can grow quickly. Make sure `/app/data` is on persistent storage and included in backups.
