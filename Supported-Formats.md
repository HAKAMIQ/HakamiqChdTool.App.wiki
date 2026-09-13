Hakamiq CHD Tool supports several disc-image workflows.

Support depends on both the input format and the selected operation. Detecting a file type does not automatically mean it can be converted, verified, or extracted.

## Support levels

A format may be:

- **Convertible:** can be used to create a CHD.
- **Verifiable:** an existing CHD can be checked.
- **Extractable:** supported content can be extracted from a CHD.
- **Detected only:** recognized, but the requested operation may not be supported.
- **Unsupported:** rejected before processing.

## ISO

ISO images are supported where the detected media and selected workflow are compatible.

The application validates the source, paths, and output before processing.

## CUE/BIN

For CUE/BIN images, add the `.cue` file and keep all referenced `.bin` files with it.

The application validates the track references and rejects unsafe, missing, or unsupported layouts instead of guessing.

## GDI and TOC

GDI and TOC are descriptor-based formats.

Keep the descriptor and all referenced track files together.

Missing or renamed tracks may cause the input to be rejected.

## BIN and RAW

Standalone BIN or RAW files are not automatically treated as complete disc images.

If a descriptor such as CUE is available, use it.

Without enough evidence to determine a safe layout, the application may reject the input.

## NRG

NRG is supported only where the current workflow can handle it safely.

## CDI

CDI is not supported by the current workflow.

## CHD

Existing CHD files can be verified.

Supported extraction depends on the CHD media type:

- **CD / GD-ROM** → CUE/BIN
- **DVD** → ISO
- **Hard disk** → IMG

Existing CHD files are not automatically re-converted.

## Archive inputs

Supported image candidates may be processed from:

- ZIP
- RAR
- 7Z

Damaged, password-protected, incomplete, or unsupported archives may be rejected before media processing begins.

## CSO

CSO input is prepared and validated before entering the normal CHD conversion workflow.

If preparation fails, the operation stops.

## PS2-related input

PS2 disc identification may use evidence such as `SYSTEM.CNF` inside supported disc layouts.

`SYSTEM.CNF` is not a standalone input format.

## PS3-related input

PS3 support remains experimental.

The application may recognize PS3 folders, ISO-related evidence, package-style input, or existing CHD files.

Detection does not guarantee conversion or extraction support.

## Unsupported or restricted cases

The application may reject:

- Incomplete disc sets
- Missing companion files
- Unsafe descriptor references
- Ambiguous disc layouts
- Damaged or unreadable sources
- Unsupported archive contents
- Inputs that cannot be classified safely

## Safety principle

When Hakamiq CHD Tool cannot determine a safe and supported workflow, it should stop rather than guess.

Hakamiq CHD Tool · Windows x64 WPF desktop application · Built for safe local CHD workflows.

HAKAMIQ © 2026