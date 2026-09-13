# Supported Formats

Hakamiq CHD Tool supports several disc-image workflows, but support depends on both the input format and the selected operation.

Detecting a file type does not automatically mean that conversion is supported or safe.

## Support levels

A format may be:

- **Convertible:** the application can prepare a CHD creation workflow.
- **Verifiable:** an existing CHD can be checked.
- **Extractable:** data can be extracted from a supported CHD type.
- **Detected only:** the application can recognize the input but may reject the requested operation.
- **Unsupported:** the application stops early with a clear reason.

## ISO

ISO is commonly used for DVD-style images and other single-file disc dumps.

Before processing, Hakamiq CHD Tool checks:

- Source readability
- Path safety
- Output location
- Workflow compatibility

For large images, using a stable local drive is recommended.

## CUE/BIN

For CUE/BIN images, add the `.cue` file rather than treating the related `.bin` files as independent discs.

The CUE describes the track layout and references the associated BIN files.

Hakamiq CHD Tool validates those references and rejects unsafe paths or unsupported layouts instead of guessing.

Keep the `.cue` file and every referenced `.bin` file together.

## GDI and TOC

GDI and TOC are descriptor-based formats.

Keep the descriptor and all referenced track files together in the same folder.

Renaming or moving only part of the disc set can make the image invalid.

## BIN and RAW

Standalone BIN or RAW files are not automatically treated as complete disc images.

If a descriptor such as CUE is available, use it.

Without a descriptor, the application requires enough evidence to select a safe workflow. If the layout cannot be determined safely, the operation is rejected.

## NRG

NRG input is accepted only where the current workflow can handle it safely.

Recognition of an NRG file does not imply that every conversion path is supported.

## CDI

CDI is not supported by the current workflow.

## CHD

Existing CHD files are handled differently from source disc images.

Supported CHD workflows include verification and, depending on the media type, extraction.

Typical extraction behavior:

- **CD / GD-ROM CHD** → CUE/BIN
- **DVD CHD** → ISO
- **Hard disk CHD** → IMG

Existing CHD files are not automatically re-converted simply because they are added to the queue.

## Archive inputs

Hakamiq CHD Tool can process supported image candidates from:

- ZIP
- RAR
- 7Z

The archive is staged and inspected before the normal media workflow begins.

Password-protected, damaged, incomplete, unsafe, or unsupported archive contents may be rejected before conversion.

## CSO

CSO input is prepared before entering the normal CHD conversion workflow.

If CSO preparation or validation fails, the operation stops and no successful CHD result is reported.

## PS2 disc images

PS2-related guidance can use evidence from the disc structure, including `SYSTEM.CNF` inside supported ISO or CUE/BIN layouts.

`SYSTEM.CNF` is not a standalone supported input format.

It is used as supporting evidence when identifying and explaining the disc.

## PS3-related input

Sony PlayStation 3 support remains experimental and mostly detection-oriented.

The application may recognize:

- PS3 folders
- PS3 ISO-related evidence
- Package-style input
- Existing CHD files used in information or verification paths

Detection does not mean that the selected conversion or extraction operation is supported.

## Redump data

Redump data is optional and user-provided.

Hakamiq CHD Tool does not include:

- Redump databases
- DAT files
- Games
- Disc images

Redump information may assist with identification or verification but does not override format safety checks.

## Unsupported or restricted cases

Hakamiq CHD Tool may reject:

- Incomplete disc sets
- Missing companion files
- Unsafe descriptor references
- Ambiguous disc layouts
- Damaged or unreadable sources
- Unsupported console layouts
- Unsupported archive contents
- Inputs that cannot be classified safely

## Safety principle

When the application cannot determine a safe and supported workflow, it should stop rather than guess.

A detected format is not automatically a convertible format.

Hakamiq CHD Tool · Windows x64 WPF desktop application · Built for safe local CHD workflows.

HAKAMIQ © 2026