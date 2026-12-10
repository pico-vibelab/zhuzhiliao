# Bamboo Cicada Spatial App

- Package/application ID: `com.example.zhuzhiliao`
- App label: `Bamboo Cicada`; display strings: `app/src/main/res/values/strings.xml`
- Launcher icon: `app/src/main/res/mipmap-anydpi/ic_spatial_launcher.png`
- Launcher: `.platform.LaunchActivity`
- Container: volumetric `DefaultWindowContainer`, Spatial SDK BOM `6.3.4`
- 2D controls must use `com.pico.spatial.ui.*` under `PicoTheme`; do not introduce
  Material/Material3 components. Existing Compose layout/runtime imports remain.
- Keep the window background transparent. Only the compact HUD is opaque for
  passthrough contrast.
- The toy is built from PICO primitive meshes. Do not add reference-project
  textures, models, Earth, leaderboard, account, server or location features.
- `audio/WahSoundPlayer.kt` plays the short bundled recording
  `res/raw/zhuzhiliao_wah.m4a`; it does not synthesize audio at runtime.

## Key files

- `domain/ZhuzhiliaoEngine.kt`: deterministic auto-spin state and counters.
- `scene/ZhuzhiliaoScene.kt`: primitive ECS toy, cord segments, wings, materials
  and light.
- `physics/*`, `motion/*`: upstream ports of the reference OrbitCounter,
  fixed-step ToySimulation, MotionSampleFilter, ShakeDrive and ShakeGestureDetector.
  Preserve attribution comments; see SOURCE.md for the available provenance.
- `audio/WahSoundPlayer.kt`: local wah recording playback.
- `ui/ZhuzhiliaoHud.kt`: English SpatialUI status and controls.
- `content/HomeVolume.kt`: frame loop, SpatialView, attachment and lifecycle cleanup.

## Build and validation

Configure Java and Android SDK paths in the environment or untracked local
configuration. Follow README.md to run unit tests, assemble the APK and run lint.
Serialize builds and emulator operations when sharing a development machine.
Use a compatible PICO 6.3.0 emulator and launch `.platform.LaunchActivity`
explicitly. Inspect fresh crash/ANR logs and process/activity state.

Do not use automated screenshots or adb 2D coordinate taps to validate volumetric
UI. Visual and spatial-ray interaction acceptance should be performed manually in
the PICO emulator window or a headset; record it separately from lifecycle smoke
tests.

## HUD and runtime layout

- HUD: one horizontal `640x100dp` SpatialUI strip, rendered at scale `1.0` and
  placed at `Vector3(0.15f, -0.25f, 0.07f)` below/right of the toy.
- The English title wraps onto two lines; keep concise control labels and check
  text growth when changing typography or layout.
- Volumetric container: `1080x820x560dp`, `style=2`, `volume_base_panel=1`.
- The frame loop runs at 30 Hz and skips identical idle-state ECS submissions.
- The procedural cord uses three primitive segments to reduce startup and
  per-frame compositor load while preserving endpoint tracking.
- Prior upstream performance observations are not validation of a new SDK build.
