# Xbox and Xbox 360

[العربية](AR-Xbox) · Previous: [Settings and tools](EN-Settings) · Next: [Recompress CHD files](EN-Recompress)

Xbox emulators don't read CHD, so Xbox games get their own window. Click **Convert Xbox games** under **Xbox** on the left.

![Convert Xbox and Xbox 360 games](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-14-xbox.png)

## What you get

| You have | You get | Plays on |
| --- | --- | --- |
| Xbox ISO (including a full Redump image) or a game folder with `default.xbe` | **XISO** | xemu |
| Xbox 360 ISO or a game folder with `default.xex` | **GOD** (Games on Demand) | Xenia and a real Xbox 360 |
| The same Xbox 360 game | **ZAR** (much smaller) | Xenia Canary only |

A full Redump Xbox image loses its video partition, so the XISO is about half the size. The game data stays the same.

## Steps

1. Click **Add ISO files** or **Add folder**, or drag them onto the list. A folder that holds several games adds all of them.
2. For Xbox 360 games, pick the **Xbox 360 format**: **GOD** or **ZAR**. The app remembers your choice. Xbox games always become XISO.
3. Choose **Save files in** with **Browse...**.
4. Click **Start**.

Each row shows the game type (**Xbox: ISO file**, **Xbox: game folder**, **Xbox 360: ISO file**, **Xbox 360: game folder**), then its progress, and **Done and checked** at the end.

## Is it safe?

- Every new file is checked before it is kept: the XISO must contain the same files as the source, and a ZAR is read back by the app and compared file by file.
- The original files are never changed or deleted.
- If the output already exists, the game is skipped.
- **Stop** stops the current game and removes its temporary files.

## Why isn't my Xbox ISO converted to CHD?

If you add an Xbox or Xbox 360 ISO to the normal CHD queue, it is refused and the row says why. A CHD of an Xbox game wouldn't work in any Xbox emulator. Use this window instead.

---

Next: **[Recompress CHD files →](EN-Recompress)**
