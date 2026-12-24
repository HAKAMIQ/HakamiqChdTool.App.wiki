# Quick Start

[العربية](AR-Quick-Start) · Previous: [Installation](EN-Installation) · Next: [Settings and tools](EN-Settings)

> The screenshots use example file names; they are not real games.

## The main window

![CHD Tool main window](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-01-main.png)

- **Operation mode** (left): **Convert to CHD**, **Extract from CHD**, **Verify CHD**.
- **Tools**: **Recompress CHD files** makes CHDs you already have smaller. See [Recompress CHD files](EN-Recompress).
- **Xbox**: **Convert Xbox games** turns Xbox and Xbox 360 games into the formats their emulators read. See [Xbox and Xbox 360](EN-Xbox).
- **Task queue** (middle): the files waiting to be processed.
- Top bar: **Settings**, **Library**, the language button, light/dark mode, **About**.

## Which files can I use?

| You have | Use |
| --- | --- |
| `.iso`, `.cso`, `.zso`, `.gdi`, `.cue` (with its `.bin` files) | **Convert to CHD** |
| `.toc`, `.nrg`, CloneCD `.ccd`, Alcohol 120% `.mds`, `.ecm` | **Convert to CHD** |
| Hard-disk images `.img`, `.hdd` | **Convert to CHD** |
| Any of the above inside `.zip`, `.7z`, or `.rar` | **Convert to CHD** |
| A `.chd` you want to check | **Verify CHD** |
| A `.chd` you want to turn back into normal files | **Extract from CHD** |
| A `.chd` you want smaller | **Tools → Recompress CHD files** |
| An Xbox or Xbox 360 `.iso` or game folder | **Xbox → Convert Xbox games** (not CHD) |

For `.cue`, `.gdi`, `.ccd` and `.mds` files: add that file and keep all its track files in the same folder with their original names.

> Xbox and Xbox 360 ISOs added to the CHD queue are not converted, because no Xbox emulator reads CHD. The row says why. Use the Xbox window instead.

## Convert to CHD

**1. Add your file.** Make sure **Convert to CHD** is selected on the left. Then click **Add files** (or **Add folder**), or drag the file onto the window.

![Files in the queue](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-02-queue-added.png)

**2. Click Start processing.** When the row says **Completed**, you're done. The CHD is saved next to the original file (unless you chose another folder in Settings). **Open location** takes you there.

![The result bar after a run](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-03-convert-done.png)

**3. Read the result bar.** After every run, a bar above the queue shows:

- **Finished**, **Finished with problems**, or **Stopped**,
- how many items were done, failed, skipped or cancelled,
- the space the conversion saved and how long the run took.

**Details** opens the full report. **×** closes the bar; it also goes away when you start the next run.

> Tip: try one file first before a big batch.

## Verify a CHD

Pick **Verify CHD**, add the `.chd`, and click **Start processing**. **Internally valid** means the file is fine. **View result** shows the details.

![Verify result](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-04-verify-done.png)

## Extract from CHD

Pick **Extract from CHD**, add the `.chd`, and click **Start processing**. The files are saved next to the CHD:

| CHD type | You get |
| --- | --- |
| CD | `.cue` + `.bin` |
| Dreamcast GD-ROM | `.gdi` + tracks (or `.cue` + `.bin` if you choose it in Settings → Conversion) |
| DVD | `.iso` |
| Hard disk | `.img` |


## When an option is not obvious

Some options have a small circled **!** beside them. Click it and a short explanation
opens next to the option; press Esc or click outside to close it. It is only there where
the name alone does not tell you what the option does, when to use it, and whether it
touches your files.

## When done: sleep or shut down

Left of the queue buttons there is a list that starts at **When done: nothing**. For a long batch you can pick:

- **When done: sleep**
- **When done: shut down**

When the run finishes, a 60-second countdown appears. **Cancel** (the default button) stops it, and **Now** does it right away. The choice is for this run only and is never saved. If you stop the run, the computer does not sleep or shut down. Shut down does not force other programs to close, so save your work first.

## Other buttons

- **Stop**: stops the current job. A stopped job shows as cancelled, not failed. Check the output folder before you try the same file again.
- **Clear queue**: empties the list (it asks first). Your files stay where they are.
- The **×** on a row removes just that item.

---

Next: **[Settings and tools →](EN-Settings)**
