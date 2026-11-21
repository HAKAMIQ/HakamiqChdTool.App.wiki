# Explorer menu, watch folder and command line

[العربية](AR-Automation) · Previous: [Recompress CHD files](EN-Recompress) · Next: [Troubleshooting](EN-Troubleshooting)

These are optional ways to use CHD Tool without adding files by hand. Turn them on in **Settings → Windows**.

![Options: Windows](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-10-options-windows.png)

## Explorer right-click menu

Turn on **Add CHD Tool to the Explorer right-click menu** and click **OK**. You get:

| Right-click on | Entries |
| --- | --- |
| Disc images and archives (ISO, CSO, ZSO, CUE, GDI, TOC, NRG, CCD, MDS, ECM, ZIP, 7Z, RAR) | **Convert to CHD** |
| CHD files | **Extract CHD**, **Verify CHD** |
| Folders | A **CHD Tool** submenu with all three |

- On Windows 11, the entries are under **Show more options**.
- The menu is added for your Windows account only and doesn't need administrator rights.
- Turn the option off **before** you delete or move the app folder. If you moved it, start the app once from the new place to update the entries.

### The quick window

If CHD Tool is closed when you choose an Explorer entry, a small window opens instead of the full app:

![The quick window](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-16-quick-window.png)

- It starts right away with your saved settings and shows each file's status.
- At the end it shows the result: how many finished, the space saved and the time taken. **Details** opens the full report.
- Files you choose in Explorer while it runs are added and start after the current ones.
- If your settings delete the original after a verified result, the window says so and waits for you to click **Start**.
- **Stop** stops the run. Closing the window while it runs stops it first.
- **Open in app** opens the full app with the files that didn't finish.

Prefer the full app? Turn off **Open a small window when you choose from Explorer**.

If CHD Tool is already open, the entries add the files to its queue instead. If the queue is running, they are added when it finishes.

## Watch folder

Turn on **Watch a folder and convert new files to CHD** and choose an existing folder. Options won't save without one.

While CHD Tool is open, every new disc image or archive copied into that folder is converted once it is fully written (its size stays the same for a few seconds and no program is still writing it).

- Files that were already there, subfolders, CHD files, hidden files and unfinished downloads are left alone.
- The output goes where your **General** settings say.
- If the queue is busy, new files wait and start when it's free.
- Watching only works while the app is open.

## Command line

For scripts and batch files:

```
HakamiqChdTool.exe [--mode convert|extract|verify] [--start] [--exit-when-done] --add <file or folder>...
```

| Option | What it does |
| --- | --- |
| `--mode` | `convert`, `extract` or `verify`. Without it, the mode selected in the window is used. |
| `--add` | Files and folders to add. Relative paths start from the current folder. |
| `--start` | Start processing once the items are in the queue. |
| `--exit-when-done` | With `--start`: close the app after the run and return an exit code. |

Exit codes:

| Code | Meaning |
| --- | --- |
| `0` | Every item finished or was skipped |
| `1` | At least one item failed |
| `2` | The run was stopped |
| `3` | There was nothing to process |

Example batch file:

```bat
start /wait "" "C:\Apps\HakamiqChdTool\HakamiqChdTool.exe" --mode convert --start --exit-when-done --add "D:\Disc images"
echo Exit code %ERRORLEVEL%
```

If CHD Tool is already open, the items are added to that window, and `--exit-when-done` is ignored so your open window isn't closed. Output folders and conversion options come from Settings.

---

Next: **[Troubleshooting →](EN-Troubleshooting)**
