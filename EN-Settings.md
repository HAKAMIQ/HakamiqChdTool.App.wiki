# Settings and tools

[العربية](AR-Settings) · Previous: [Quick Start](EN-Quick-Start) · Next: [Xbox and Xbox 360](EN-Xbox)

You don't have to change anything to start. The defaults are the recommended ones.

## Top bar

- **Settings**: the options window (below).
- **Library**: organize a game folder (below).
- **AR / EN**: switch the language.
- The moon button: light or dark mode.
- **About**: version, license, and project links.

## The options window

Click **Settings**. Every option shows what it does under its name. Change what you want, then click **OK** (or **Apply** to keep the window open).

- **Search options** (top): type a word and only the matching options stay, in every tab. The first tab with a match opens.
- A folder problem (missing folder, not a full path) shows in red under its box, and **OK** stays off until you fix it.
- **Restore defaults** resets only the options in this window. Your language, theme, chosen tools and Redump data are kept.

There are six tabs.

### General

Where results go and what happens after a job.

![Options: General](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-07-options-general.png)

| Option | What it does |
| --- | --- |
| **Include subfolders** | When you add a folder, also add the supported files inside its subfolders. |
| **Save to custom folder** | Save results in one folder you choose instead of next to the original file. |
| **Sort output into folders** | **No folders** (default), **By platform**, **By region**, or **Platform, then region**. |
| **Skip existing output files** | If the result file already exists, skip the task instead of replacing it. On by default. |
| **Verify after conversion** | Check every new CHD right after it's made. On by default. |
| **Delete the original after success** | Delete the source only after the task succeeds and the output is verified. **No** by default. Only available while **Verify after conversion** is on. |
| **M3U playlists for multi-disc games** | Make one playlist file for games with several discs, and choose whether an existing playlist is replaced. |
| **Copy matching SBI files** | Copy a matching `.sbi` file (PlayStation protection data) next to the CHD. |

### Conversion

How CHD files are made.

![Options: Conversion](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-08-options-conversion.png)

- **Target emulator**:
  - **Automatic** (default): uses the settings in this tab. PSP ISOs already get 2048-byte hunks for PPSSPP.
  - **PCSX2 and PPSSPP**: DVD CHDs (PS2, PSP) get 2048-byte hunks, which PPSSPP needs and PCSX2 recommends. CD CHDs are not affected.
  - **RetroArch and older emulators**: no zstd compression, because some older cores (for example Beetle PSX) can't read it.
- **Compression mode**: **MAME default** lets chdman pick by media type. Only change it if you know you need to.
- **Dreamcast extraction format**: **GDI** (default) or CUE/BIN, for extracting GD-ROM CHDs.
- **Advanced** (folded): hunk size, the ISO creation mode, the CHD platform profile, and the chdman copy to use. It opens by itself when one of these is not on its default. When the target emulator overrides one of them, the option tells you.

### Performance

How hard the app works.

![Options: Performance](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-09-options-performance.png)

- **Conversion speed**: **Safe** (default) leaves room for Windows and other apps. **Balanced** and **Fast** use more of the processor, or you can set a fixed number of threads.
- **Number of files converted at the same time**: 1 by default, the safest choice for hard drives and laptops. With more than one, the threads are shared between them.
- **Process priority**: **Quiet** (default) runs chdman and the helper tools (7-Zip, CsoKit, igir) at a lower priority so the PC stays responsive.
- **Temporary files**: an optional custom work folder. Archives are always unpacked in the Windows Temp folder, and the unpacked files are deleted when the task ends.

### Windows

The Explorer menu and the watch folder. Both are off by default.

![Options: Windows](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-10-options-windows.png)

- **Add CHD Tool to the Explorer right-click menu**, with **Open a small window when you choose from Explorer** under it.
- **Watch a folder and convert new files to CHD**.

Both are explained step by step in [Explorer menu, watch folder and command line](EN-Automation).

### Redump

Optional. Shows Redump information for your discs. It needs your own Redump DAT or database; the app doesn't include one. Tick **Turn on Redump checks**; the database settings appear below it. Choose your DAT files and click **Prepare matching database**. A Redump check reads each source file in full first, so it takes longer.

![Options: Redump](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-11-options-redump.png)

### Tools

Every bundled tool with its version, and **Verified** when its files still match the digest the app checks before running it.

![Options: Tools](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-12-options-tools.png)

Under **Tools you can replace** you can point CsoKit or igir at another copy. **Use bundled** goes back to the built-in one. A chosen tool is saved only when you click **Apply** or **OK**. Normally you never touch this tab.

## Library

Click **Library** to organize a folder of games using DAT files.

![Library Analysis](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-13-library.png)

1. Choose your **Game library folder**, add your **DAT files**, and choose where the organized games should go.
2. Click **Start analysis**. This only reads; nothing moves yet. **Verify file contents** reads every file completely, which is slower but more exact.
3. Review the proposed destinations. If you're happy, click **Execute moves**.

It never deletes files; it only moves them. Every move is saved in the **Journal**, and **Undo** moves them back. **igir report** makes a read-only report with the bundled igir.

---

Next: **[Xbox and Xbox 360 →](EN-Xbox)**
