# PS3 Experimental Support

Sony PlayStation 3 handling in Hakamiq CHD Tool is experimental.

The application can detect some PS3-related inputs and display useful information, but detection does not mean that every PS3 source is suitable for CHD conversion.

## Current status

PS3 support should be treated as inspection, classification, and cautious testing rather than complete conversion support.

The application intentionally avoids assuming that every detected PS3 layout has a safe or valid conversion path.

## What the application may detect

Hakamiq CHD Tool may recognize PS3-related input such as:

- PS3 disc folders
- PS3 ISO or Blu-ray-style ISO evidence
- `PS3_DISC.SFB`
- `PARAM.SFO`
- `EBOOT.BIN`
- `.pkg` files as PS3-related package input
- Existing `.chd` files for verification or information-oriented handling

Detection is not the same as full conversion support.

## PS3 folder detection

A PS3 disc folder may be recognized through common PS3 files and directories.

Examples include:

- `PS3_GAME`
- `PS3_DISC.SFB`
- `PARAM.SFO`
- `EBOOT.BIN`

The application may refuse or stop when the expected structure is incomplete, unclear, or unsupported.

Recognizing a folder as PS3-related does not guarantee that folder-to-CHD conversion is supported.

## PS3 ISO detection

The application may detect PS3 ISO or Blu-ray-style ISO evidence where enough structure is available.

A detected ISO should not be treated automatically as a valid PS3 conversion source.

The selected workflow still has to pass the normal safety and compatibility checks.

## PKG files

PS3 `.pkg` files are package inputs, not normal disc images.

Hakamiq CHD Tool may identify a `.pkg` file as PS3-related, but it should not be treated as a direct disc-to-CHD conversion source.

## Existing CHD files

Existing `.chd` files may be used in verification or information-oriented workflows where supported.

This does not imply that every PS3 folder or ISO can be converted safely to CHD.

## What the application does not provide

Current PS3 support does not provide:

- Automatic PS3 update merging
- Guaranteed folder-to-CHD conversion
- Decryption
- Keys
- Firmware
- Game redistribution
- Patch redistribution
- DLC redistribution
- PKG redistribution
- A guarantee that a PS3 CHD will work in every emulator

These limits are intentional.

## Recommended use

Use PS3 handling for:

- Inspection
- Classification
- Planning
- Verification where supported
- Cautious testing

When testing PS3-related workflows, start with a small legal sample when possible.

Do not treat a detected PS3 layout as proof that conversion is the correct next step.

## Expected behavior

For PS3-related input, Hakamiq CHD Tool may:

- Detect PS3-related structure
- Display information about the input
- Classify the source
- Warn that PS3 support is experimental
- Reject an unsupported action
- Stop when the workflow cannot be handled safely

A refusal is intentional when the application cannot establish a supported workflow.

## Issue reports

When reporting PS3-related behavior, include:

- Input type
- Folder layout
- Selected action
- Short error text
- Whether the source is a folder, ISO, PKG, or CHD

Do not upload:

- Copyrighted game content
- Decrypted game files
- Keys
- Firmware
- Package contents

## Safety principle

PS3 support is intentionally conservative.

If Hakamiq CHD Tool cannot determine a safe and supported operation, it should stop rather than guess.

Hakamiq CHD Tool · Windows x64 WPF desktop application · Built for safe local CHD workflows.

HAKAMIQ © 2026