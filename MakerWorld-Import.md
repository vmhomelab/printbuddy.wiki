# MakerWorld Import

Printbuddy can import a MakerWorld model directly into the local library so you can inspect it, choose a plate, slice it, and print it without switching through the Bambu Handy app.

Imported files are stored locally in Printbuddy's library. MakerWorld is the source of the original model and may require Bambu Cloud authentication before a 3MF file can be downloaded.

## Requirements

- A working Printbuddy installation with persistent library storage.
- A MakerWorld model URL.
- Bambu Cloud access when MakerWorld requires authentication to download the selected 3MF file.
- A user with permission to use the MakerWorld and library features.

## Import a model

1. Open **MakerWorld** in Printbuddy.
2. Paste a MakerWorld model or plate URL.
3. Review the resolved model details and select the plate/file you need.
4. Sign in to Bambu Cloud when Printbuddy asks for access to download the 3MF file.
5. Choose the destination folder and import options.
6. Import the model. It is saved in **File Manager → MakerWorld** by default unless you select another folder.

MakerWorld plates are source project files, not necessarily ready-to-print G-code. Select **Slice in <Slicer>** or another supported slicing workflow before sending a job to a printer.

## Archive source details locally

Enable **Archive MakerWorld details** during import when you want Printbuddy to retain the source information with the local library item. The archive can include the model title, description, creator, licence, original source URL, cover image, and selected gallery images.

This is useful when a MakerWorld listing changes or is unavailable later. Open **Archived MakerWorld details** from the File Manager to review the saved source record.

### Use the cover as a library thumbnail

Enable **Use MakerWorld cover as library thumbnail** to save the archived cover image as the local thumbnail for that item. This option also enables source archival, because the thumbnail must be retained locally.

## Import defaults

Open the MakerWorld **Import defaults** panel to choose the defaults for new imports:

- Archive MakerWorld details by default.
- Use the MakerWorld cover as the library thumbnail by default.

Both are opt-in by default and can still be overridden for an individual import.

## Important behavior and limitations

- Printbuddy uses community-documented MakerWorld API endpoints and is not affiliated with or endorsed by MakerWorld or Bambu Lab.
- Model details can be browsed anonymously in many cases, but 3MF download may require Bambu Cloud authentication.
- A locally imported file can be removed from the library and imported again later from MakerWorld.
- If Printbuddy reports that some images could not be archived, the model file may still have imported successfully; review the File Manager entry and retry only if the missing source data matters.

## Troubleshooting

### The model URL cannot be resolved

Use a normal MakerWorld model or plate URL, then retry. If the listing is private, deleted, region-restricted, or requires access your account does not have, Printbuddy cannot import it.

### Sign-in is required

Complete the Bambu Cloud sign-in prompt, then restart the import. Printbuddy needs the authorization only to retrieve the selected MakerWorld file.

### The imported model cannot be printed directly

MakerWorld projects often need slicing. Open the item from File Manager and send the intended plate to the configured slicer before printing.
