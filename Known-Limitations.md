This page summarizes important limitations and intentional safety boundaries in Hakamiq CHD Tool.

Hakamiq CHD Tool prefers safe refusal over guessing when an input or workflow cannot be handled reliably.

## Detection does not mean full support

Recognizing a file type does not automatically mean that every operation is supported.

An input may be convertible, verifiable, extractable, detected only, or unsupported depending on its structure and the selected workflow.

## Disc layout limitations

Some disc images depend on descriptor and companion files.

CUE, GDI, TOC, BIN, RAW, and similar inputs may be rejected when:

- Required files are missing
- References are unsafe
- The layout is ambiguous
- The source is damaged or incomplete

Standalone BIN or RAW files are not automatically treated as complete disc images.

## Format limitations

Some formats have restricted support.

- NRG is supported only where the current workflow can handle it safely.
- CDI is not supported by the current workflow.
- CSO requires successful preparation before CHD processing.
- Archive inputs must be successfully opened and staged before processing.

## CHD limitations

Existing CHD files can be verified and may be extracted depending on their media type.

Typical extraction paths include:

- CD / GD-ROM → CUE/BIN
- DVD → ISO
- Hard disk → IMG

Not every CHD type supports every operation.

## Damaged sources

Hakamiq CHD Tool is not a data-repair utility.

It cannot guarantee recovery of corrupted images, incomplete disc sets, broken archives, or data affected by failing storage.

## Existing output

The application may skip an operation when the destination already exists to protect existing data from accidental replacement.

## Cancellation

Canceled operations are kept separate from failures.

A canceled job may leave partial temporary or output files, so the destination should be reviewed before retrying.

## Storage information

Temperature and storage information may not be available on every drive, controller, interface, or permission level.

Unavailable information is reported as unavailable rather than guessed.

## Processor compatibility

Hakamiq CHD Tool targets Windows x64.

The currently bundled MAME `chdman` requires an x86-64-v2 capable processor.

Older x64 processors may therefore be unable to run the bundled CHD tool.

## External tools

Some workflows depend on bundled tools such as:

- chdman
- 7-Zip
- CsoKit

A missing, blocked, modified, or incompatible tool may cause the operation to stop.

## PS3 support

Sony PlayStation 3 support remains experimental.

Detection does not guarantee conversion support, decryption, update merging, or emulator compatibility.

PKG files are recognized as PS3-related package files, not direct CHD conversion sources.

## Emulator compatibility

A successful conversion or extraction does not guarantee compatibility with every emulator or third-party application.

Compatibility depends on the emulator, media type, disc layout, and supported CHD workflow.

## Platform scope

Hakamiq CHD Tool currently targets Windows x64 WPF desktop.

Web, Linux, macOS, Avalonia, cloud conversion, and server-side processing are not part of the current project direction.

## Safety principle

When Hakamiq CHD Tool cannot establish a safe and supported workflow, it should stop rather than guess.

Hakamiq CHD Tool · Windows x64 WPF desktop application · Built for safe local CHD workflows.

HAKAMIQ © 2026