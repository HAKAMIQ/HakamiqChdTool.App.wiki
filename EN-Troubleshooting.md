# Troubleshooting

[العربية](AR-Troubleshooting) · Previous: [Explorer menu, watch folder and command line](EN-Automation)

## Starting the app

### Windows says "Windows protected your PC"

That's because the app isn't code-signed. Check the file first ([Installation, step 2](EN-Installation)). If it matches, click **More info**, then **Run anyway**.

### "You must install .NET Desktop Runtime"

You downloaded the **runtime-required** ZIP. Either install the Microsoft .NET 10 Desktop Runtime (x64), or download the **self-contained** ZIP instead (easier).

### The app doesn't open

- Unzip first. Don't run it from inside the ZIP.
- Run `HakamiqChdTool.exe` from a normal folder like `C:\Apps\HakamiqChdTool`, not from `C:\Program Files`.

## Converting

### Every conversion fails right away, even good files

The bundled `chdman` needs a processor with x86-64-v2 support. Very old processors can't run it.

### My `.cue` file is rejected

- Keep the `.cue` and all its `.bin` files together, with their original names.
- The app also blocks a `.cue` that points to files outside its own folder. That's on purpose.

### A file says "Skipped"

Usually the result file already exists, so the app didn't overwrite it. Delete or rename the old file if you don't need it, then try again. This comes from **Skip existing output files** in Settings → General.

![Options: General](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-07-options-general.png)

### My Xbox or Xbox 360 ISO says it is not converted

That's on purpose: Xbox emulators don't read CHD. Use **Xbox → Convert Xbox games** instead. See [Xbox and Xbox 360](EN-Xbox).

### My emulator can't open the CHD

Some older emulators and RetroArch cores (for example Beetle PSX) can't read CHDs compressed with zstd. Set **Target emulator** to **RetroArch and older emulators** in Settings → Conversion and convert again. For PS2 and PSP, **PCSX2 and PPSSPP** gives the hunk size those emulators want.

### Recompress kept my original file

That's normal when the new copy saves less than 1%, or didn't pass the check. The row says which. Your original is never changed in that case.

### Read errors (CRC or I/O)

The source file or drive has a problem. Copy the file to your local drive and try again.

### Weird errors with long paths or cloud folders

Try a short local path, like `C:\CHDWork\game.iso`. Cloud-synced folders (OneDrive and similar) and very long paths can break the tools.

### `.zip`, `.7z`, or `.rar` won't work

The archive has to open normally. Password-protected or damaged archives are rejected.

### It stopped halfway because of disk space

Conversions need room for temporary files plus the final CHD. Free up space on the target drive.

### I pressed Stop

The job shows as cancelled, not failed. A half-written file may be left behind, so check the folder before you try again.

### Antivirus blocked something

The app runs bundled tools (`chdman`, 7-Zip, CsoKit, igir, and for Xbox `xdvdfs`, `iso2god`, `zarchive`). If security software blocks one of them, the job stops. Allow the app's `Tools` folder and try again.

## Explorer menu and watch folder

### I don't see CHD Tool when I right-click

- Turn on **Add CHD Tool to the Explorer right-click menu** in Settings → Windows and click **OK**.
- On Windows 11, click **Show more options** first.
- If you moved the app folder, start the app once from the new place.

### A file in my watch folder isn't converted

- The app must be open. Watching stops when it closes.
- Only new files are converted, not files that were already there, and not files in subfolders.
- The file must be fully copied. Unfinished downloads and hidden files are skipped.

## What it can't do

- `.cdi` isn't supported.
- A lone `.bin` or `.raw` without its `.cue` may be rejected. Use the `.cue`.
- PS3 support is experimental: the app may recognize PS3 files, but that doesn't mean it can convert them. `.pkg` files can't become CHD.
- It can't repair damaged or incomplete disc images.

## Still stuck?

[Open an issue](https://github.com/HAKAMIQ/HakamiqChdTool.App/issues) and include:

- the app version (from **About**) and your Windows version,
- the file type and what you did (Convert, Verify, or Extract),
- the error message and the matching log from `%LOCALAPPDATA%\HakamiqChdTool\Logs`.

Remove usernames and private paths first. **Never attach** games, ROMs, BIOS files, disc images, CHD files, or keys.
