# TermTo downloads

[TermTo 0.42.0 Preview 1](https://github.com/dotnesia/TermTo-releases/releases/tag/v0.42.0-preview.1) is available for testing.

| Platform | Download | Requirements |
| --- | --- | --- |
| Windows | [Windows x64 ZIP](https://github.com/dotnesia/TermTo-releases/releases/download/v0.42.0-preview.1/TermTo-0.42.0-preview.1-windows-x64.zip) | x64; extract the entire ZIP before running |
| macOS | [Apple Silicon ZIP](https://github.com/dotnesia/TermTo-releases/releases/download/v0.42.0-preview.1/TermTo-0.42.0-preview.1-macos-arm64.zip) | Apple Silicon; macOS 12.0 or newer |
| Android | [ARM64 APK](https://github.com/dotnesia/TermTo-releases/releases/download/v0.42.0-preview.1/TermTo-0.42.0-preview.1-android-arm64.apk) | ARM64; Android 7.0 / API 24 or newer |

[SHA-256 checksums](https://github.com/dotnesia/TermTo-releases/releases/download/v0.42.0-preview.1/SHA256SUMS.txt), [build information](https://github.com/dotnesia/TermTo-releases/releases/download/v0.42.0-preview.1/BUILD_INFO.json) and [third-party notices](https://github.com/dotnesia/TermTo-releases/releases/download/v0.42.0-preview.1/THIRD_PARTY_NOTICES.txt) accompany the packages.

Preview builds use a separate `preview-vault` directory and do not automatically import regular vault data. Android and macOS also use separate preview application identifiers. Keep your existing vault backups.

Windows is unsigned. macOS is ad-hoc signed and not notarized. Android uses a dedicated preview signing certificate. Read the release notes for installation guidance, validation scope and known limitations. These are testing previews; physical-device, clean-machine and broader compatibility checks remain open.

For Windows, keep the DLLs and `data` directory alongside the executable. Do not run it from inside the ZIP. This repository contains distribution information and binary assets; source development is maintained separately. Builds are manual; no CI workflow is configured.
