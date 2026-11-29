[한국어](README.ko.md) | **English** | [日本語](README.md)

# TSMP Codec RGB20

RGB20 is a high-density TSMP codec that uses RGB channels more tightly to carry more payload in each frame. Use it when the capture and receive path preserves color values reliably.

## Characteristics

- RGB-based 20-bit TSMP symbols
- Higher payload density than RGB16
- Best for broadcast and receive paths with stable color fidelity
- Useful for TSMP scenes with larger state packets or more network components
- Automatically discovered in the `TSMPSetup` Codec tab

## Requirements

- TSMP Core: https://github.com/kibalab/TSMP-Core
- `com.kibalab.tsmp.core` 1.2.0-beta.1
- `com.kibalab.tsmp.codec.luma4` 1.1.1-beta.1
- Unity 2022.3
- VRChat Worlds SDK 3.9.0 or newer only for VRChat; not required in ordinary Unity

## Installation

Add the VPM repository in VRChat Creator Companion.

```text
https://vpm.kiba.red/index.json
```

Enable **Show Pre-Release Packages** in VCC Settings → Packages and install RGB20 2.2.0-beta.1. VPM installs the required beta dependencies listed above.

For ordinary Unity, use Unity Package Manager's **Add package from disk** to install Core 1.2.0-beta.1, Luma4 1.1.1-beta.1, and RGB20 2.2.0-beta.1 from their respective `package.json` files.

## Usage

1. Add `Packages/com.kibalab.tsmp.core/Samples/TSMPController.prefab` from the Core package to your scene.
2. Open the Codec tab in `TSMPSetup` and select `RGB20` from the automatically discovered codecs.
3. Setup prepares the codec and its materials automatically in both ordinary Unity and VRChat. No conversion menu is needed.

## Release Status

[RGB20 2.2.0-beta.1](https://github.com/kibalab/TSMPCodec-RGB20/releases/tag/v2.2.0-beta.1) reuses the native sender's frame buffer. The previous stable release is [RGB20 2.1.0](https://github.com/kibalab/TSMPCodec-RGB20/releases/tag/v2.1.0).

## License

MIT License. Copyright (c) 2026 KIBA_Labs.

## Preparation API compatibility

This release requires Core 1.2.0-beta.1 and its codec preparation/output APIs. Update Core before installing this codec. Missing preparation materials can select the legacy shader path, but cannot compensate for an incompatible Core API.

Both UPM and VPM require the exact beta versions listed above. For a local or Git install, specify Core and Luma4 directly in the Unity project's dependencies. The VRChat Worlds SDK remains a VPM-only dependency.
