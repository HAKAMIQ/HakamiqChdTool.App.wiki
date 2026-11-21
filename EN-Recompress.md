# Recompress CHD files

[العربية](AR-Recompress) · Previous: [Xbox and Xbox 360](EN-Xbox) · Next: [Explorer menu, watch folder and command line](EN-Automation)

Some CHD files were made with fast or no compression. This tool makes them smaller. The data inside doesn't change. Click **Recompress CHD files** under **Tools** on the left.

![Recompress CHD files](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-15-recompress.png)

## Steps

1. Click **Add CHD files** or **Add folder**, or drag them onto the list.
2. Pick the **Compression**:
   - **Maximum: smallest files, slower**
   - **Balanced: zstd and zlib**
   - **Fast: zstd, quick to load**
   - **chdman default**
3. Choose where the new files go:
   - Leave **Replace the original files** off and pick a folder under **Save new files to**. Nothing is overwritten. The folder must be different from the originals' folder.
   - Or turn **Replace the original files** on. A smaller copy replaces the original only after it is verified.
4. Click **Start**. The list shows the result of every file, and the summary says how many got smaller and how much space was saved.

## How each file is checked

For every file the app:

1. makes a new copy with `chdman copy`,
2. checks it with `chdman verify`,
3. compares its SHA-1 with the original,
4. keeps it only if it matches **and** is at least 1% smaller.

If any step fails, the new copy is deleted and the original stays exactly as it was. The row says why: the new file failed verification, did not match the original, saved less than 1%, or you stopped it.

> If you use RetroArch or an older emulator, avoid **Balanced** and **Fast**: they use zstd, which some older cores can't read. See **Target emulator** in [Settings → Conversion](EN-Settings).

---

Next: **[Explorer menu, watch folder and command line →](EN-Automation)**
