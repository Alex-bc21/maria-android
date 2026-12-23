# Maria 6.95 release verification

[Українська](VERIFICATION.md) · [Downloads and build instructions](README.en.md) · [Data and permissions](PRIVACY.en.md)

**7 December 2026 · Prerelease for testing.** Package `local.jarvis.search`, version code 112. Requires Android 10 (API 29) or later, targets API 35 and compiles against API 37.

## Results

| Check | Result |
|---|---|
| Isolated 6.95 source snapshot | A second SHA-256 check confirmed the files were unchanged |
| `build.ps1 -Variant Both` | Portable and Full ARM64 built successfully |
| Android Lint | 0 errors and 77 warnings per variant |
| Portable on a dedicated AOSP API 35 x86_64 emulator | 215 passed, 8 skipped |
| Same emulator at 320 × 480 dp with 200% font scaling | 215 passed, 8 skipped |
| Separate scheduler deadline tests | 5 passed |

Tests with sample data covered bank screen parsing, history retention, five Excel sheets, navigation classification, matching tariffs to ports and stopping repeated taps. The publication build retains Android version checks for input methods (IME) and window screenshots, and handles location permission denial. Charging card line parsing and the `StringBuilder` check use API 29 compatible calls.

## Verify a download

1. Download the APK and [SHA256SUMS.txt](https://github.com/Alex-bc21/maria-android/releases/download/v6.95/SHA256SUMS.txt) from the same release.
2. In PowerShell, run `Get-FileHash -Algorithm SHA256 .\Maria-6.95-universal.apk`. For Full, substitute `Maria-6.95-full-arm64.apk`. Match all 64 characters against the entry for that filename.
3. To check the signature, run `apksigner verify --print-certs` from Android SDK Build Tools followed by the APK path. Stop installation if either the checksum or fingerprint differs.

Signing certificate fingerprint for both APKs (SHA-256)

`ed944b0cd1965610e31cd8b306c8ce6a6496de2ddb7219eeeef2134a922a71ab`

Both APKs retain the previous Android Debug certificate. Debugging is disabled in the release builds. Verification covered APK signatures, SHA-256 digests and archive CRCs. Portable has no native libraries. Full includes ARM64 libraries only.

The source package excludes signing material, keys, `.env`, connection JSON profiles, personal reports, phone logs and build caches. The secret pattern scan returned no matches. The XLSX template contains only headings and formatting.

## Limits

Full ARM64 and Qwen2.5-3B did not run on the x86_64 emulator. Scenarios requiring live services, personal records, phone profiling or the separately downloaded model were skipped. The results do not establish complete coverage of live banks, app stores or charging networks.

The developer reported 205 tests and installation of the original 6.95 build on an S25. A live recheck of four banks remained incomplete. The GitHub build includes separate compatibility fixes and was tested independently without the personal phone. [Earlier S25 measurements](S25-MEASUREMENTS.en.md) cover version 6.89. Daily battery use and compatibility with every device remain unverified.
