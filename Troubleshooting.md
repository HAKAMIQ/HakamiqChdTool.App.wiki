# Troubleshooting

This page covers common startup, input, conversion, verification, extraction, and storage problems in Hakamiq CHD Tool.

## .NET Desktop Runtime message

If Windows shows a message such as:

`You must install .NET Desktop Runtime to run this application`

there are two common causes:

1. The Runtime Required package is being used without Microsoft .NET 10 Desktop Runtime x64 installed.
2. A development/build artifact such as `apphost.exe` was started instead of the published `HakamiqChdTool.exe`.

## Fix

Use one of these options:

- Download the Self-contained Windows x64 package.
- Or install Microsoft .NET 10 Desktop Runtime x64.
- Extract the release ZIP before running the application.
- Always run `HakamiqChdTool.exe` from the extracted release folder.
- Do not run executables from repository `obj` or `bin` folders.

## Correct executable

Run:

`HakamiqChdTool.exe`

from the extracted release folder.

Do not run:

`apphost.exe`

from `obj` or `bin`.

Those folders contain development and build output and are not end-user release folders.

## Which ZIP should I use?

For the current v1.4.0 release:

### Self-contained — Recommended

`HakamiqChdTool-v1.4.0-win-x64-self-contained.zip`

Includes the required .NET 10 runtime.

No separate .NET installation is required.

### Runtime Required

`HakamiqChdTool-v1.4.0-win-x64-runtime-required.zip`

Smaller download.

Requires Microsoft .NET 10 Desktop Runtime x64.

Latest release:

https://github.com/HAKAMIQ/HakamiqChdTool.App/releases/latest

## Verify v1.4.0 file integrity

Runtime Required SHA-256:

`2a4fb6caa5399392cc0ba1433df37a7c135154446b2ee679008d4f4b175e844d`

Self-contained SHA-256:

`8e0d9ddca686218346768f64c749bc8cf2ed59abfe94d1867143ccf3af802616`

These hashes apply only to Hakamiq CHD Tool v1.4.0.

## The application does not start

Make sure the release ZIP was extracted before running the application.

Do not run the application directly from inside the ZIP archive.

Use a normal writable folder such as:

`C:\Tools\HakamiqChdTool`

Avoid protected Windows folders such as:

- `C:\Program Files`
- `C:\Windows`

If the Runtime Required package is being used, confirm that Microsoft .NET 10 Desktop Runtime x64 is installed.

## The tool cannot read a source file

Check that:

- The file still exists.
- The file is readable.
- The file is not locked by another application.
- The drive is connected.
- The current user has permission to read the file.
- The source drive is not reporting I/O or CRC errors.

If possible, copy the source to a stable local drive and try again.

Repeated failures at the same position may indicate a damaged source file or storage problem.

## Path problems

Long paths, protected folders, invalid characters, unstable network locations, and some cloud-synced folders can cause problems for external tools.

For troubleshooting, try a short local path such as:

`D:\CHDWork\Sample.iso`

## Missing track files

Descriptor formats such as:

- CUE
- GDI
- TOC

can reference additional track files.

Keep the descriptor and all referenced files together.

If a referenced file is missing, renamed, or moved, the operation should stop rather than guess the disc layout.

## Unsafe CUE references

CUE files are text files and can contain file references.

Hakamiq CHD Tool rejects references that escape the expected disc folder or otherwise fail safety validation.

This behavior is intentional.

Do not manually modify paths only to bypass the validation.

## Archive problems

ZIP, RAR, and 7Z inputs must be opened and staged successfully before normal media processing begins.

An archive may be rejected if it is:

- Password-protected
- Damaged
- Incomplete
- Unsafe
- Unsupported
- Excessively nested

Fix or replace the archive before retrying.

## Output already exists

If the destination already exists, Hakamiq CHD Tool may skip the item to avoid accidental replacement.

This can apply to an existing CHD or an extracted output.

Remove or rename the existing destination only after confirming that it is no longer needed.

## Not enough free space

Conversion and extraction may require temporary space in addition to the final output.

Make sure the destination and temporary storage have enough free space before starting large operations.

A nearly full drive can cause an operation to fail late in the workflow.

## Convert, Verify, or Extract failed

A failed operation may be caused by:

- Unsupported input format
- Unsupported operation for the detected media type
- Incomplete disc image
- Missing companion files
- Unsafe descriptor references
- Damaged source data
- Storage read/write errors
- Not enough free space
- Permission problems
- External tool failure
- Unsupported disc layout

Review the displayed status and log before retrying.

Do not repeatedly retry the same source without checking the reported cause.

## External tool errors

Some operations use bundled tools such as:

- chdman
- 7-Zip
- CsoKit

If one of these tools is missing, blocked, modified, or incompatible, Hakamiq CHD Tool should report a tool-related failure.

Security software may also block an external executable from starting.

## Operation was canceled

Canceled operations are treated separately from failed operations.

A canceled process may leave a partial temporary or output file depending on when cancellation occurred.

Review the destination before retrying the same item.

## Storage or temperature warning

Large conversion or extraction jobs can create sustained read and write activity.

If Hakamiq CHD Tool displays a storage or temperature warning, review it before continuing.

Repeated I/O errors, severe slowdowns, or failures at the same point may indicate a storage problem.

## PS3 experimental behavior

PS3 support is experimental.

A PS3-related input may be:

- Detected
- Classified
- Inspected
- Rejected
- Skipped

depending on the detected structure and selected operation.

Detection does not guarantee conversion support.

A conservative refusal is intentional when the application cannot establish a safe workflow.

## What to include in a bug report

Include:

- Hakamiq CHD Tool version
- Windows version
- Input type
- Selected action: Convert, Verify, or Extract
- Short error message
- Relevant part of the log

Remove private information such as:

- Usernames
- Private paths
- Tokens
- Unrelated file names
- Screenshots containing personal information

## What not to attach

Do not attach:

- Games
- ROMs
- BIOS files
- Disc images
- CHD files containing copyrighted content
- Redump databases or private dumps
- Keys
- Firmware
- Copyrighted package contents

Hakamiq CHD Tool · Windows x64 WPF desktop application · Built for safe local CHD workflows.

HAKAMIQ © 2026