# Settings and tools

[العربية](AR-Settings) · Previous: [Quick Start](EN-Quick-Start) · Next: [Troubleshooting](EN-Troubleshooting)

You don't have to change anything to start. The defaults are the recommended ones.

## Top bar

- **Settings**: the options window (below).
- **Library**: organize a game folder (below).
- **AR / EN**: switch the language.
- The moon button: light or dark mode.
- **About**: version, license, and project links.

## Settings

Click **Settings**. Change what you want, then click **OK**. **Restore defaults** puts everything back.

### Conversion

How CHD files are made. Leave it on the recommended options unless you know you need something else.

![Settings: Conversion](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-06-settings-conversion.png)

### Files

Where things go and what happens after a job.

![Settings: Files](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-07-settings-files.png)

| Option | What it does |
| --- | --- |
| **Save to custom folder** | Save results in one folder instead of next to the original file. |
| **Include subfolders** | When you add a folder, also look inside its subfolders. |
| **Verify after conversion** | Checks every new CHD right after it's made. On by default. |
| **Skip existing output files** | If the result file already exists, skip it instead of overwriting. On by default. |
| **Create M3U playlists for multi-disc games** | Makes one playlist file for games with several discs. |

### The other tabs

- **Redump**: shows Redump info in the main window. It's optional and needs your own Redump DAT file; the app doesn't include one.
- **Performance**: how many files to convert at the same time, and how much of the PC to use.
- **Add-ons**: the extra tools the app uses (CsoKit for `.cso`, igir for the library). Normally you never touch this.

## Library

Click **Library** to organize a folder of games using DAT files.

![Library Analysis](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-08-library.png)

1. Choose your **Game library folder**, add your **DAT files**, and choose where the organized games should go.
2. Click **Start analysis**. This only reads; nothing moves yet.
3. Review the proposed destinations. If you're happy, click **Execute moves**.

It never deletes files; it only moves them. Every move is saved in the **Journal**, and **Undo** moves them back.

---

Next: **[Troubleshooting →](EN-Troubleshooting)**
