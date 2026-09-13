# User Guide

This guide explains the normal local workflow for using Hakamiq CHD Tool.

Hakamiq CHD Tool supports converting supported disc images to CHD, verifying existing CHD files, and extracting supported CHD media.

## Before you start

Extract the release ZIP to a normal local folder before running the application.

Do not run the application directly from inside the ZIP or from repository `bin` or `obj` folders.

A normal writable location such as:

`C:\Tools\HakamiqChdTool`

is recommended.

Start `HakamiqChdTool.exe` from the extracted release folder.

If you use the Runtime Required package, Microsoft .NET 10 Desktop Runtime x64 must be installed.

## Basic workflow

1. Open Hakamiq CHD Tool.
2. Add a supported file or folder.
3. Review the detected input and any warnings.
4. Choose an output folder.
5. Select **Convert**, **Verify**, or **Extract** as appropriate.
6. Start the queue.
7. Review the result of each item.

For the first run, process one file before starting a larger batch.

## Multi-file disc images

Keep descriptor files and their related tracks together.

For CUE/BIN images:

- Add the `.cue` file.
- Keep all referenced `.bin` files with it.
- Do not rename or move only part of the disc set.

If required files are missing or the layout cannot be handled safely, the application may reject the input.

## Output folder

Choose a stable location with enough free space.

Avoid protected Windows folders, failing storage, and nearly full drives.

If the destination already exists, the application may skip the item to protect existing data.

## Queue results

Each queue item finishes with a clear result such as:

- Success
- Failed
- Skipped
- Canceled

Cancellation is treated separately from failure.

If an operation is canceled, a partial temporary or output file may remain. Review the destination before retrying.

## Verification

The Verify workflow is available for supported existing CHD files.

Verification is separate from conversion and extraction.

A detected file is not automatically considered valid; the application still performs workflow-specific checks.

## Redump and DAT information

Redump or DAT data is optional and user-provided.

It may help identify or compare disc information, but it does not replace local input validation.

## PS3 experimental inputs

Sony PlayStation 3 support remains experimental.

PS3-related input may be detected, analyzed, classified, skipped, or rejected depending on the selected workflow and safety checks.

Detection does not guarantee conversion support.

## After a run

Review the result of each queue item.

If an item fails or is skipped, check the displayed reason before retrying.

Repeated failures at the same point may indicate a damaged source, missing companion files, insufficient free space, or a storage problem.

Hakamiq CHD Tool · Windows x64 WPF desktop application · Built for safe local CHD workflows.

HAKAMIQ © 2026