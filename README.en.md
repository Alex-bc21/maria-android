# Maria / Jarvis 6.95

Experimental Android voice assistant with file search, accessible screen reading and local tools. **[Українська](README.md)**

## Downloads

- **[Portable APK — about 19 MB](https://github.com/Alex-bc21/maria-android/releases/download/v6.95/Maria-6.95-universal.apk)**
- **[Full ARM64 APK — about 191 MB](https://github.com/Alex-bc21/maria-android/releases/download/v6.95/Maria-6.95-full-arm64.apk)**
- [Complete source archive](https://github.com/Alex-bc21/maria-android/releases/download/v6.95/Maria-6.95-source.zip) · [Compact code archive](https://github.com/Alex-bc21/maria-android/releases/download/v6.95/Maria-6.95-code.zip)
- [SHA-256](https://github.com/Alex-bc21/maria-android/releases/download/v6.95/SHA256SUMS.txt) · [All releases](https://github.com/Alex-bc21/maria-android/releases)

**Android 10+ / API 29. Full requires ARM64. Russian interface and command examples. Prerelease for testing.** Translated documentation does not imply a translated application interface.

Share the [project page](https://github.com/Alex-bc21/maria-android). [Report an issue](https://github.com/Alex-bc21/maria-android/issues). Public downloads do not require a GitHub account.

[User guide](USER-GUIDE.en.md) · [Data and permissions](PRIVACY.en.md) · [Release verification](VERIFICATION.en.md)

## Features

Maria accepts voice and text commands, searches files, reads accessible screen text, works with calendars and reminders, and displays weather. Follow-up questions can refine a previous request. Commands can be typed when speech recognition is unavailable.

Experimental tools include GB/T DC charging searches, Xiaomi X20 Max control through Xiaomi Home, reading bank screens into a local Excel report, and checking updates in official app stores. Actions in other apps require an enabled accessibility service, accessible text and an unlocked screen. Third-party interfaces can change.

## Changes in 6.95

- The bank workbook has five sheets: summary, details, cards, loans and instalments. Balance, own funds, credit limit, debt and payment are distinguished. Unconfirmed amounts are not treated as zero. Previously confirmed data is retained separately as history. Privat24, A-Bank, MyRaif, O.Bank and selected-bank rechecks were improved.
- Charging tariffs are associated more precisely with individual ports. ECOFACTOR/EVA cards, partial FLASH results and continuation of incomplete checks were improved. Repeated taps are bounded. GO TO-U units are not treated as UAH without confirmation.
- App updates are checked against the installed version. Pressing Update or entering a store queue does not establish a completed installation.
- Changes from 6.89 include longer idle animation pauses, cancellation of unnecessary thumbnails, photo indexing subject to charging/idle/battery conditions, cancellation of pending GPS through Stop, conversational refinements and separately installed Qwen2.5-3B.

The owner signs into each bank. Payments and product applications are outside this workflow. Reports may be incomplete. Verify amounts and dates with your bank. The bundled XLSX is a template. Personal reports are excluded.

## Variants and installation

**Portable** contains no native libraries, uses Android's installed voice service and is not restricted to ARM64. **Full** requires ARM64 and adds local voice, OCR and content-based search. Compatibility with every phone model is not guaranteed.

Both APKs use `local.jarvis.search`, versionName **6.95**, versionCode **112** and the previous Android Debug certificate. Debugging is disabled in both release builds. Install one variant. You can switch by installing over the existing app with the same certificate. The key is not published. Avoid uninstalling if you need to preserve data.

Download and open the APK on your phone, then confirm installation in Android. Grant files/media, microphone, calendar, location or notification permissions as needed for the functions you use. Protect private data with a screen lock.

Google Photos is optional: the system photo picker is available. Google Drive/Tasks/Maps integrations require their respective apps and accounts. Voice and recognition depend on installed Android services. User-configured OpenAI access may incur charges. The system assistant panel requires Android 12+. Invocation depends on the device software.

## Local model in Full

**Qwen2.5-3B weights are not included in the APK.** Full expects `qwen2.5-3b-instruct-q4_k_m.experiment.gguf`, 2,104,932,768 bytes, in its app-specific external directory. ARM64 and at least 2.5 GiB of free memory above the system threshold are required. This check cannot rule out memory exhaustion. Built-in commands remain available without the model. Earlier Qwen 0.5B/4B instructions do not apply to this build.

## Experimental feature limits

- Charging searches use public catalogues and individual operator workflows. Coverage is partial. Listing a network does not establish that all stations were checked. Confirm connector, current tariff and availability. FOSSGIS/OpenStreetMap routes may differ from Google Maps. Traffic is not included. The app does not pay for or start charging. Route and location data are sent to the relevant services for the requested search.
- Xiaomi control was tested for X20 Max and a known Russian Xiaomi Home interface. Users map room names to numbers themselves. Reading a room number from a screenshot requires Android 14+. Other models and maps are unverified.
- Automatic GPS switching and some experimental split-screen actions depend on known Samsung screen geometry. Other interfaces may require manual action. Core features are not restricted to S25.
- Weekend plans and arbitrary date ranges may resolve incorrectly. Check them in your calendar.
- Background searches are not guaranteed to finish after the app closes: Android can stop the process. Daily battery use has not been measured.

## Verification

Both variants built successfully. Android Lint reported **0 errors and 77 warnings** per variant. Portable on a dedicated AOSP API 35 x86_64 emulator produced **215 passes and 8 skips** on a normal screen, repeated at 320×480 dp with 200% font size. Another 5 deadline tests passed. Signatures, SHA-256, archive CRC and source snapshot stability were verified.

Full ARM64 and Qwen were not run on the x86_64 emulator. This run does not establish live bank/store coverage or long-term battery life. The developer reported 205 tests and installation of original 6.95 on an S25, but did not finish a live recheck of four banks. The publication copy has separate compatibility fixes and was tested separately. The personal phone was not used for publication testing. [Short S25 measurements](S25-MEASUREMENTS.en.md) concern **6.89**, not 6.95.

## Build

Extract **Maria-6.95-source.zip** and open its `maria` directory. The compact code ZIP omits binary dependencies and models. You need JDK 17+, Android SDK Platform 37, Build Tools 36.0.0 and network access for Gradle. Gradle 9.5.0 and AGP 9.3.1 are pinned (minSdk 29, targetSdk 35, compileSdk 37). Core library desugaring is enabled.

The supplied Gradle configuration uses the Android debug signing profile. Set `ANDROID_HOME` and `JAVA_HOME` and use your own compatible local debug keystore. The PowerShell script expects it at `$env:USERPROFILE\.android\debug.keystore` by default.

```powershell
./build.ps1 -Variant Both
```

Portable is the default. Use `-Variant Full` for Full alone. The command above produces `build/Maria-portable.apk` and `build/Maria-full.apk`. The script copies the first selected variant to `build/Jarvis-Search.apk`.

On other operating systems set ANDROID_HOME and JAVA_HOME, then run `./gradlew assemblePortableRelease assembleFullRelease`. To use another compatible debug keystore, pass `-PmariaKeystore=...`. A different certificate cannot update the official APK in place.

Run `./gradlew lintPortableRelease lintFullRelease assemblePortableReleaseAndroidTest` for checks. Run instrumentation tests on a separate unlocked AOSP emulator with a test PIN and no personal data.

## Documentation and attribution

- [User guide](USER-GUIDE.en.md) · [Data and permissions](PRIVACY.en.md) · [Release verification](VERIFICATION.en.md)
- [Component sources and model credits](CONTENT-MODELS.txt) · [Third-party notices](licenses/README.en.md)
- [Original Russian guide](https://github.com/Alex-bc21/maria-android/blob/071fa8855bb7210e9f2f4111aea182e911d26e56/USER-GUIDE.md) for historical reference. Some tools it mentions are absent from the published archive. Use the current instructions above for 6.95.

The owner has not selected a separate license for Maria’s code. Third-party notices apply to their respective components.
