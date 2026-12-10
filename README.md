# Bamboo Cicada

A spatial bamboo-cicada toy built with the PICO Spatial SDK. PICO primitive meshes
form the bamboo tube, handle, wings and cord. A compact spatial control panel shows
the spin speed and wah count. The short wah sound is a bundled local recording.

Select **Spin** to start automatic rotation, **Stop** to slow the toy to a halt,
or **Reset** to restore its initial state and clear the counters. The wah count
increases when the toy completes a qualifying revolution at sufficient speed.
Speed is displayed in revolutions per second (rps).

## Project information

- Application ID: `com.example.zhuzhiliao`
- PICO Spatial SDK BOM: `6.3.4`
- Window: volumetric, with a transparent background and an opaque control strip
- ABI: `arm64-v8a`
- Android compile/minimum/target SDK: `35`
- Gradle: `8.13`; Android Gradle Plugin: `8.13.2`; Kotlin: `2.1.20`

## Build

Install JDK 17 or a compatible Android Studio JBR and Android SDK platform 35.
Set `JAVA_HOME` and `ANDROID_HOME`, or provide an untracked `local.properties`
with your Android SDK location. Internet access is needed to resolve the declared
dependencies from Google Maven, Maven Central and the PICO Maven repository.

In Windows PowerShell, run:

```powershell
.\gradlew.bat --no-daemon testDebugUnitTest assembleDebug lintDebug
```

On macOS/Linux, use `./gradlew` with the same tasks. The debug APK is generated at
`app/build/outputs/apk/debug/app-debug.apk`. Build outputs, APKs, local configuration
and caches are excluded from Git.

## Run

Use PICO CLI 1.0.0 with a PICO 6.3.0 emulator, or a compatible PICO device. Replace
the serial below if needed. Select the emulator window for spatial interaction.

```powershell
pico-cli app install app/build/outputs/apk/debug/app-debug.apk --device emulator-5554 --replace
pico-cli app launch com.example.zhuzhiliao --device emulator-5554 --activity com.example.zhuzhiliao.platform.LaunchActivity
```

Install/launch and process checks do not substitute for checking the spatial
controls, sound and visual layout in an emulator or headset.

## Source and assets

See [SOURCE.md](SOURCE.md) for the fixed upstream source, localization scope,
asset handling and existing attribution limits. This project does not include
the reference application's account, network, location or Earth features.
