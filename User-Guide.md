# User Guide

This guide explains the normal local workflow for using Hakamiq CHD Tool.

Hakamiq CHD Tool supports converting supported disc images to CHD, verifying existing CHD files, and extracting supported CHD media.

## Before you start

Extract the release ZIP to a normal local folder before running the application.

Do not run the application:

- Directly from inside the ZIP archive
- From repository `bin` or `obj` folders
- From protected Windows folders

A short writable path such as:

`C:\Tools\HakamiqChdTool`

is a good choice.

Start `HakamiqChdTool.exe` from the extracted release folder.

If you use the Runtime Required package, Microsoft .NET 10 Desktop Runtime x64 must be installed.

## Basic workflow

The normal workflow is:

1. Open Hakamiq CHD Tool.
2. Add a supported source file or folder.
3. Review the detected input and any safety warnings.
4. Choose an output folder with enough free space.
5. Select **Convert**, **Verify**, or **Extract** as appropriate.
6. Start the queue.
7. Review the final result for every item.

For the first run, process one file before starting a large batch. This makes it easier to confirm the output location and expected behavior.

## Adding files

Add only files or folders that belong to a supported disc-image workflow.

For multi-file disc images, keep descriptor files and their related tracks together.

For example, with a CUE/BIN image:

- Add the `.cue` file.
- Keep every referenced `.bin` file beside it.
- Do not rename or move only part of the disc set.

Hakamiq CHD Tool rejects missing, unsafe, ambiguous, or unsupported references instead of guessing the disc layout.

## Output folder

Choose an output folder with enough free space.

Use a stable local drive when possible.

Avoid using:

- Protected Windows folders
- Nearly full drives
- Unstable or failing storage
- Cloud-synced locations for large conversion jobs when possible

An existing destination may be skipped to protect it from accidental replacement.

## Queue behavior

Hakamiq CHD Tool processes operations through a queue.

Each item finishes with a distinct result such as:

- Success
- Failed
- Skipped
- Canceled

Canceled operations are treated separately from failed operations.

Always review the final result for every queue item.

## Canceling an operation

If you cancel a running operation, processing may stop before completion.

Depending on when cancellation occurs, a partial temporary or output file may remain.

Review the destination folder before retrying the same item.

## Verification

The Verify workflow can be used with supported existing CHD files.

Verification is separate from conversion and extraction and should be selected according to the input and intended operation.

A detected or readable file is not automatically considered valid. The application performs workflow-specific validation before and during processing.

## Redump and DAT information

Redump or DAT information is optional and user-provided.

It can help identify or compare disc information, but it does not prove that a damaged, incomplete, or otherwise unsafe source is suitable for conversion.

Verification information should be treated as supporting evidence rather than a substitute for input safety checks.

## Storage and safety warnings

Large operations can create sustained read and write activity.

Review any safety, storage, or validation warning before continuing.

Repeated read errors, unusually slow processing, or failures at the same point may indicate:

- A damaged source file
- Missing companion files
- Insufficient free space
- Storage problems
- An unsupported disc layout

Do not repeatedly retry a failing source without checking the reported reason.

## PS3 experimental inputs

Sony PlayStation 3 support remains experimental.

PS3-related inputs may be detected, analyzed, classified, skipped, or rejected depending on their structure and the applicable safety checks.

Recognizing a PS3-related input does not mean that conversion is supported.

## Common safe practices

- Keep source files in a stable local folder.
- Keep companion files together.
- Do not rename only part of a multi-file disc image.
- Make sure the output drive has enough free space.
- Avoid processing files from damaged or unstable drives.
- Review warnings before continuing.
- Start with one file before processing a large batch.
- Do not treat format detection as proof that every operation is supported.

## After a run

After the queue finishes, review the result of every item.

If an item fails or is skipped, check the displayed reason before retrying.

If the same source repeatedly fails at the same point, check:

- The original source file
- Companion files
- Available free space
- Storage health
- The displayed log

before attempting the operation again.

Hakamiq CHD Tool · Windows x64 WPF desktop application · Built for safe local CHD workflows.

HAKAMIQ © 2026