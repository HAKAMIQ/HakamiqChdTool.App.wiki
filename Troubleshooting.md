# Troubleshooting

This page lists common issues and safe checks for Hakamiq CHD Tool.

## The application does not start

Check that you extracted the release package before running the application.

Do not run the application directly from inside a ZIP archive.

Use a normal local folder such as:

```text
C:\Tools\HakamiqChdTool
```

Avoid restricted folders such as:

```text
C:\Program Files
C:\Windows
```

## The tool cannot read a source file

Check that:

* The file still exists
* The file is not locked by another program
* The drive is connected
* The user account has permission to read the file
* The source drive is not reporting I/O errors

If the same file fails repeatedly at the same point, the source file or storage device may be damaged.

## Output already exists

If the output CHD already exists, the tool may skip the item to avoid overwriting existing data.

Remove or rename the existing output file only if you are sure it is no longer needed.

## Conversion failed

A failed conversion can be caused by:

* Unsupported input format
* Incomplete disc image
* Storage read/write error
* Not enough free space
* Permission problem
* Damaged source file
* External conversion tool failure

Review the displayed status and logs before retrying.

## Conversion was canceled

If the user presses cancel, the item should be treated as canceled, not as a normal failure.

Canceled operations may leave partial output files depending on when the cancellation happened.

## Storage or temperature warning

If the tool shows a storage or temperature warning, review it before continuing.

Large conversions can put sustained load on storage devices.

## PS3 experimental behavior

PS3 support is experimental. If a PS3-related input is rejected, skipped, or classified conservatively, this is intentional safety behavior.
