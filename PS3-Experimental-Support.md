Sony PlayStation 3 support in Hakamiq CHD Tool is experimental.

The application can detect and inspect some PS3-related inputs, but detection does not mean that conversion is supported.

## What the application may detect

Hakamiq CHD Tool may recognize:

- PS3 disc folders
- PS3 ISO or Blu-ray-style ISO evidence
- `PS3_DISC.SFB`
- `PARAM.SFO`
- `EBOOT.BIN`
- `.pkg` files as PS3-related package input
- Existing `.chd` files for supported information or verification workflows

## PS3 folders

PS3 disc folders may be identified through common files and directories such as:

- `PS3_GAME`
- `PS3_DISC.SFB`
- `PARAM.SFO`
- `EBOOT.BIN`

Incomplete or unsupported structures may be rejected.

Folder detection does not guarantee folder-to-CHD conversion support.

## PS3 ISO

PS3 ISO handling is conservative.

The application may recognize PS3-related ISO evidence, but the selected workflow must still pass normal safety and compatibility checks.

Detection alone does not make the ISO a supported conversion source.

## PKG files

PS3 `.pkg` files are package files, not normal disc images.

They may be recognized as PS3-related content but are not direct CHD conversion sources.

## Current limitations

PS3 support does not provide:

- Guaranteed PS3 conversion
- Automatic update merging
- Decryption
- Keys or firmware
- Repair of damaged or incomplete sources
- Guaranteed emulator compatibility

These limitations are intentional.

## Recommended use

PS3 support should currently be treated as:

- Inspection
- Classification
- Information
- Verification where supported
- Cautious testing

If Hakamiq CHD Tool cannot determine a safe and supported PS3 workflow, it should stop rather than guess.

Hakamiq CHD Tool · Windows x64 WPF desktop application · Built for safe local CHD workflows.

HAKAMIQ © 2026