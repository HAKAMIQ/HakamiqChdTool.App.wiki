# Known Limitations

This page lists known limitations and intentional safety boundaries in Hakamiq CHD Tool.

Hakamiq CHD Tool is designed to prefer safe refusal, clear warnings, and predictable behavior over risky automatic assumptions.

## Detection does not mean full support

A file may be:

- Convertible
- Verifiable
- Extractable
- Detected only
- Unsupported

Recognizing an input format does not automatically mean that every operation is valid for that input.

The selected Convert, Verify, or Extract workflow must still pass the applicable safety and compatibility checks.

## Not every file is convertible

Some supported or recognized inputs may still be rejected before conversion.

This can happen when:

- The disc layout is unsupported
- Required companion files are missing
- The source is damaged or unreadable
- References are unsafe
- The requested operation does not match the detected media type
- The application cannot establish enough evidence for a safe workflow

This is intentional behavior.

## Standalone BIN and RAW files

Standalone BIN or RAW files are not blindly treated as complete disc images.

When a CUE or another descriptor exists, use it.

Without a descriptor, the application requires enough evidence to select a safe workflow.

If the layout cannot be determined safely, the operation may be refused rather than guessed.

## Multi-file disc images

CUE, GDI, TOC, and similar disc layouts may depend on multiple files.

A workflow may fail or be rejected if a required track is:

- Missing
- Renamed
- Moved
- Damaged
- Referenced through an unsafe path

Keep all related files together.

## CUE safety restrictions

CUE files can contain file references.

Hakamiq CHD Tool blocks references that escape the expected disc folder or otherwise fail safety validation.

A valid-looking CUE file may therefore still be rejected if its references are unsafe or contradictory.

## NRG and CDI

NRG is supported only where the current workflow can handle it safely.

CDI is not supported by the current workflow.

Detection of either format should not be interpreted as universal conversion support.

## Archive limitations

ZIP, RAR, and 7Z inputs are containers rather than disc formats.

The application must extract or stage a usable candidate before normal processing can begin.

Archives may be rejected when they are:

- Password-protected
- Damaged
- Incomplete
- Unsafe
- Unsupported
- Excessively nested

A broken archive should fail before CHD processing starts.

## CSO limitations

CSO input requires a preparation step before entering the normal CHD workflow.

If decompression, size validation, or preparation fails, the operation stops.

The application should not report a successful CHD when CSO preparation has failed.

## Existing CHD files

Existing CHD files are primarily used for verification and supported extraction workflows.

Extraction depends on the CHD media type.

Typical supported output includes:

- CD / GD-ROM CHD → CUE/BIN
- DVD CHD → ISO
- Hard disk CHD → IMG

Not every CHD media type is necessarily extractable through every workflow.

Existing CHD files are not automatically re-converted simply because they are added to the queue.

## Damaged source files

Hakamiq CHD Tool is not a general-purpose data-repair utility.

It cannot guarantee recovery of:

- Corrupted ISO files
- Damaged BIN tracks
- Broken archives
- Incomplete disc sets
- Data lost because of failing storage

Repeated CRC or I/O failures usually indicate a problem with the source file, archive, drive, or storage path.

## Existing output files

If a destination already exists, the application may skip the operation to protect existing data from accidental replacement.

This can apply to converted CHD files and extracted output.

Remove or rename an existing destination only after confirming that it is no longer needed.

## Cancellation behavior

Canceled jobs are treated separately from failed jobs.

Depending on when cancellation occurs, a partial temporary or output file may remain.

Review the destination before retrying the operation.

## Storage and temperature information

Storage-health or temperature information may not be available for every drive, controller, interface, or permission level.

The application may report that temperature information is unavailable or inaccessible instead of inventing a reading.

Long conversions can also place sustained load on storage devices and system resources.

## Processor compatibility

Hakamiq CHD Tool is a Windows x64 application.

The currently bundled MAME `chdman` tool requires an **x86-64-v2 capable processor**.

Older x64 processors that do not provide the required instruction-set level may not be able to run the bundled CHD tool. 

## External tool limitations

Some workflows depend on bundled components such as:

- chdman
- 7-Zip
- CsoKit

Hakamiq CHD Tool cannot provide functionality that the underlying tool or selected media workflow does not support.

A missing, modified, blocked, or incompatible bundled tool may cause the operation to stop.

## PS3 experimental support

Sony PlayStation 3 handling remains experimental.

PS3-related input may be:

- Detected
- Inspected
- Classified
- Warned
- Skipped
- Rejected

depending on its structure and the selected operation.

The application does not guarantee:

- Folder-to-CHD conversion
- PS3 decryption
- Automatic update merging
- Support for encrypted or unknown layouts
- Compatibility with every emulator

PS3 detection is not proof that conversion is appropriate or supported. 

## PKG files

PS3 `.pkg` files are package inputs rather than normal disc images.

They may be recognized as PS3-related content, but they are not direct disc-to-CHD conversion sources.

## Redump and DAT information

Redump or DAT information is optional and user-provided.

It may assist with disc identification or verification, but it does not prove that a local source is:

- Complete
- Undamaged
- Correctly dumped
- Safe to convert

Metadata does not override input validation.

## Emulator compatibility

A successful conversion or extraction does not guarantee that every emulator or third-party application will accept the resulting media.

Compatibility can depend on:

- Emulator support
- Media type
- CHD support level
- Disc layout
- Emulator configuration

Hakamiq CHD Tool validates its own workflow; it cannot guarantee behavior in every external emulator.

## Network and cloud processing

Hakamiq CHD Tool is designed as a local Windows desktop application.

Cloud conversion, server-side conversion, and remote processing services are not part of the current project direction.

Network or cloud-synced storage may also introduce latency, locking, or availability problems during large operations.

## Platform scope

Hakamiq CHD Tool currently targets:

- Windows
- x64
- WPF desktop

Web, Linux, macOS, Avalonia, and server-hosted versions are not part of the current project direction.

## Safety principle

When Hakamiq CHD Tool cannot establish a safe and supported workflow, it should stop, skip, or warn rather than guess.

A refusal is preferable to producing a misleading, incomplete, or damaged result.

Hakamiq CHD Tool · Windows x64 WPF desktop application · Built for safe local CHD workflows.

HAKAMIQ © 2026