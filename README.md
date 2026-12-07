# Symbology

**Think together. Make freely.**

[Symbology](https://symbology.onrender.com/) is an AI-native, local-first canvas where your intent leads and AI helps your ideas take shape. Create and refine diagrams, technical figures, floor plans, pixel art, and other visual work on an open canvas—editable by hand, accelerated by AI, and saved locally.

This repository hosts the official desktop releases for macOS and Windows. To learn more about the product and see examples made with Symbology, visit **[symbology.onrender.com](https://symbology.onrender.com/)**.

![Symbology website showing its AI-native canvas and a gallery of diagrams, plans, and artwork](assets/symbology-overview.png)

## Download

Download the latest installer for your platform.

| Platform | System | Version | Download |
| --- | --- | --- | --- |
| macOS | Apple silicon (M1 or newer), macOS 12+ | 0.1.9 | [Download `.dmg`](https://github.com/hantaoZhangrichard/symbology-downloads/releases/download/v0.1.9/Symbology-0.1.9-arm64.dmg) |
| Windows | 64-bit Windows | 0.1.7 | [Download `.exe`](https://github.com/hantaoZhangrichard/symbology-downloads/releases/download/v0.1.7/Symbology-Setup-0.1.7-x64.exe) |

You can also browse [all releases and their files](https://github.com/hantaoZhangrichard/symbology-downloads/releases).

## Install

### macOS

1. Download and open the `.dmg` file.
2. Drag **Symbology** into the **Applications** folder.
3. Open Symbology from Applications.

### Windows

1. Download the `.exe` installer.
2. Run the installer and follow the on-screen instructions.
3. Launch Symbology from the Start menu or desktop shortcut.

## Verify your download

Use the SHA-256 checksum for your installer to verify that the download is complete and unmodified.

| File | SHA-256 |
| --- | --- |
| `Symbology-0.1.9-arm64.dmg` | `8daa6865cac980a2cf95f802edbb0b9f10443fd3a0d8f483b79e9af6e6cfeb68` |
| `Symbology-Setup-0.1.7-x64.exe` | `5af92ddc99d42ca0454e6effe5f05f0c91fa24d4613bd5db0ad4614706c3ddd3` |

On macOS:

```sh
shasum -a 256 Symbology-0.1.9-arm64.dmg
```

On Windows PowerShell:

```powershell
Get-FileHash .\Symbology-Setup-0.1.7-x64.exe -Algorithm SHA256
```

The value printed by the command should match the corresponding checksum above.

## Links

- [Symbology website](https://symbology.onrender.com/)
- [Releases](https://github.com/hantaoZhangrichard/symbology-downloads/releases)
- [User support](https://tally.so/r/J9PAvz)
- [Privacy policy](https://symbology-privacy.vercel.app/)
