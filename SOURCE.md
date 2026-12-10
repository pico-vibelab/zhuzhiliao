# Source and asset provenance

This English delivery is based on
[niuhuoshan/zhuzhiliao](https://github.com/niuhuoshan/zhuzhiliao), fixed commit
`4ccb98fbcc34a73afebb13e162e96a24e75a0cca`.

Changes include English Android string resources and documentation, English text
in the five matching launcher/3D icon images, Spatial SDK BOM 6.3.4, and an
executable POSIX Gradle wrapper. Package identifiers and physics behavior are
preserved.

## Included assets and dependencies

- The toy geometry and colored materials are generated in `ZhuzhiliaoScene.kt`
  using PICO primitives. No external toy models or textures are needed.
- `res/raw/zhuzhiliao_wah.m4a` is the unchanged short recording bundled in the
  fixed upstream commit. Upstream code describes it as user-provided. No separate
  recording author or license was supplied with that commit.
- Launcher/3D icon images derive from the fixed upstream artwork; only the Chinese
  title was replaced with English. The unused adaptive-icon foreground is retained
  unchanged. Upstream supplied no separate artwork license.
- Physics/motion source comments identify ports from a reference application.
  Those attribution comments are retained. The fixed upstream snapshot does not
  identify the reference repository, commit or a separate license.
- The Gradle wrapper JAR retains its embedded Apache 2.0 license. Other dependencies
  are resolved by the Gradle declarations and retain their respective terms.

The unused `app/src/main/assets/box.usdz` template is excluded from this delivery.
It was not loaded by application code. The original asset, including its
`Copyright 2022 - 2024 PICO. All rights reserved.` notice, remains in the fixed
upstream source; no notice was removed from a distributed asset.

The fixed upstream snapshot contains no repository-wide license file. This
provenance record does not grant a new license or assert an independently verified
rights chain for the upstream code, artwork or recording.
