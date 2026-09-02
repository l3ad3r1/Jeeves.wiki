# Building

## Toolchain

| Component | Version / value |
|---|---|
| Gradle / AGP / Kotlin / KSP | 9.6.1 / 9.1.1 / 2.2.10 / 2.3.5 |
| JDK | 21 — JetBrains Runtime (`JAVA_HOME=<Android Studio>/jbr`) |
| `ANDROID_HOME` | your Android SDK path |
| minSdk / targetSdk | 29 / 36 |

AGP 9 has **built-in Kotlin support** — do not apply the `kotlin-android` plugin.

The `applicationId` is `com.jeeves.app` (so it installs alongside a standalone
Hermes); the code namespace stays `com.hermes.agent`, and the Application and
entry classes are still `HermesApp` / `MainActivity`.

## First checkout

```bash
git submodule update --init      # pins the llama.cpp submodule
```

`agent-core` is consumed by path and must be checked out as a sibling directory;
`agent-core.ref` records the commit this app expects. Hermes and Jeeves share one
`agent-core` checkout — run `./gradlew --stop` between the two apps' release
builds.

## Debug

```bash
./gradlew :app:compileDebugKotlin
./gradlew :app:testDebugUnitTest       # Robolectric
./gradlew :app:assembleDebug           # debug APK (installs as com.jeeves.app.debug)
./gradlew :app:installDebug
```

## Release — needs the Vulkan + MinGW host toolchain

The release build compiles Vulkan compute shaders with a host tool
(`vulkan-shaders-gen`). It fails unless these are all on `PATH`/env:

```
JAVA_HOME    = <Android Studio>/jbr
ANDROID_HOME = <SDK>
VULKAN_SDK   = <repo>/.tools/vulkan-sdk
PATH        += <JBR>/bin ; <mingw64>/bin
```

Then:

```bash
./gradlew :app:assembleRelease         # → app/build/outputs/apk/release/app-release.apk
```

Signing reads `hermes.signing.*` from the gitignored `hermes.local.properties`
(Jeeves reuses the same release keystore; signer SHA-256 begins `99255c31`).
Never build a release with `-PSAGE_SKIP_NATIVE_BUILD=true`.

`versionCode` / `versionName` live in `gradle.properties` (`jeeves.*`).

## KSP cache corruption

On `StreamCorruptedException: invalid stream header`:

```bash
rm -rf app/build/kspCaches app/build/generated/ksp app/build/generated/hilt \
       app/build/intermediates/incremental
```
