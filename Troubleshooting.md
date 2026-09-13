This page covers common startup, input, storage, and processing problems in Hakamiq CHD Tool.

## The application does not start

Extract the release ZIP before running the application.

Run:

`HakamiqChdTool.exe`

from the extracted release folder.

Do not run `apphost.exe` or executables from repository `bin` or `obj` folders.

If you use the Runtime Required package, Microsoft .NET 10 Desktop Runtime x64 must be installed.

Use a normal writable folder such as:

`C:\Tools\HakamiqChdTool`

## Source read errors

CRC or I/O errors usually indicate a problem with the source file, archive, drive, or storage path.

If possible, copy the source to a stable local drive and try again.

Repeated failures at the same point may indicate damaged data or failing storage.

## Path problems

Protected folders, invalid paths, cloud-synced locations, or unusually long paths may cause external-tool failures.

For troubleshooting, try a short local path such as:

`D:\CHDWork\Sample.iso`

## Missing track files

CUE, GDI, and TOC files may reference additional track files.

Keep the descriptor and all referenced files together.

If a required file is missing or renamed, the operation should stop.

## Unsafe CUE references

Hakamiq CHD Tool blocks CUE references that escape the expected disc folder or otherwise fail safety validation.

This behavior is intentional.

## Archive problems

ZIP, RAR, and 7Z archives must be readable before media processing begins.

Password-protected, damaged, incomplete, or unsupported archives may be rejected.

## Not enough free space

Conversion and extraction may require temporary space in addition to the final output.

Make sure the destination drive has enough free space before starting large operations.

## Output already exists

The application may skip an item when the destination already exists.

This protects existing CHD or extracted files from accidental replacement.

Remove or rename the destination only after confirming it is no longer needed.

## External tool errors

Some operations depend on bundled tools such as:

- chdman
- 7-Zip
- CsoKit

A missing, blocked, modified, or incompatible tool may cause the operation to stop.

Security software may also prevent an external tool from starting.

## Operation was canceled

Canceled operations are shown separately from failed operations.

A canceled process may leave a partial temporary or output file.

Review the destination before retrying.

## What to include in a bug report

Include:

- Hakamiq CHD Tool version
- Windows version
- Input type
- Selected action: Convert, Verify, or Extract
- Short error message
- Relevant part of the log

Remove private information such as usernames, private paths, tokens, and unrelated file names.

## What not to attach

Do not attach:

- Games
- ROMs
- BIOS files
- Disc images
- CHD files containing copyrighted content
- Keys
- Firmware
- Private dumps

Hakamiq CHD Tool · Windows x64 WPF desktop application · Built for safe local CHD workflows.

HAKAMIQ © 2026