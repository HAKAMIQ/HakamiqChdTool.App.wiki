# Quick Start

[العربية](AR-Quick-Start) · Previous: [Installation](EN-Installation) · Next: [Settings and tools](EN-Settings)

> The screenshots use a small test disc called "Sample Disc" with no game data.

## Which files can I use?

| You have | Use |
| --- | --- |
| `.iso`, `.cso`, `.gdi`, `.cue` (with its `.bin` files) | **Convert to CHD** |
| The same inside `.zip`, `.7z`, or `.rar` | **Convert to CHD** |
| A `.chd` you want to check | **Verify CHD** |
| A `.chd` you want to turn back into normal files | **Extract from CHD** |

For `.cue` files: add the `.cue` and keep all its `.bin` files in the same folder.

## Convert to CHD

**1. Add your file.** Make sure **Convert to CHD** is selected on the left. Then click **Add files** (or **Add folder**), or just drag the file onto the window.

![A file added to the queue](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-02-queue-added.png)

**2. Click Start processing.** When it says **Completed**, you're done. The CHD is saved next to the original file. **Open location** takes you there.

![Conversion completed](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-03-convert-done.png)

The bottom bar shows the totals: how many succeeded, failed, or were skipped.

> Tip: try one file first before a big batch.

## Verify a CHD

Pick **Verify CHD**, add the `.chd`, and click **Start processing**. **Internally valid** means the file is fine. **View result** shows the details.

![Verify result](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-04-verify-done.png)

## Extract from CHD

Pick **Extract from CHD**, add the `.chd`, and click **Start processing**. The files are saved next to the CHD:

| CHD type | You get |
| --- | --- |
| CD / GD-ROM | `.cue` + `.bin` |
| DVD | `.iso` |
| Hard disk | `.img` |

![Extract completed](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-05-extract-done.png)

## Other buttons

- **Stop**: stops the current job. A stopped job shows as canceled, not failed.
- **Clear queue**: empties the list (it asks first). Your files stay where they are.
- The **×** on a row removes just that item.

---

Next: **[Settings and tools →](EN-Settings)**
