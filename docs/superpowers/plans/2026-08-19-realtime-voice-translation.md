# Realtime Voice Translation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** An Android app that captures microphone speech in any language, translates each utterance to English (text on screen), and speaks the English translation aloud — fully offline after a first-run model download.

**Architecture:** Mic (`AudioRecord`, 16 kHz mono) → Silero VAD segments utterances → Whisper `small` with `task="translate"` → English text → shown in Compose UI and spoken via sherpa-onnx Piper TTS + `AudioTrack`. Native calls sit behind `SpeechEngine` / `Speaker` / `AudioSource` interfaces so the orchestration logic (`TranslationViewModel`) and model/download logic are covered by pure JVM unit tests; native wrappers are device-verified.

**Tech Stack:** Kotlin, Jetpack Compose (Material3), Coroutines, sherpa-onnx v1.13.6 (native `.so` + copied Kotlin API), Apache Commons Compress (tar.bz2), `HttpURLConnection` for downloads.

---

## Integration note (deviation from spec §7.1)

The spec said "AAR into `app/libs`". The **official sherpa-onnx Android integration** is instead:
1. Copy prebuilt `.so` files into `app/src/main/jniLibs/<abi>/`.
2. Copy the Kotlin API `.kt` files into the app under package `com.k2fsa.sherpa.onnx`.

This plan uses the official method. Everything else in the spec is unchanged. Models are downloaded at first run to `filesDir` and loaded via file paths (`assetManager = null`), so no `assets` `noCompress` config is needed.

## File Structure

App package root: `app/src/main/java/com/metaxsire/pro/shape/`

| File | Responsibility |
|---|---|
| `audio/AudioConversion.kt` | Pure PCM16 (`ShortArray`) → normalized `FloatArray`. |
| `audio/AudioSource.kt` | Interface: stream 16 kHz `FloatArray` chunks. |
| `audio/AndroidAudioRecorder.kt` | `AudioSource` impl over `AudioRecord`. |
| `engine/SpeechEngine.kt` | Interface: accept samples, emit English translations. |
| `engine/VadWhisperEngine.kt` | `SpeechEngine` impl: Silero VAD + Whisper translate. |
| `tts/Speaker.kt` | Interface: speak text. |
| `tts/TtsSpeaker.kt` | `Speaker` impl: OfflineTts + `AudioTrack`. |
| `model/ModelCatalog.kt` | Static list of model assets (URLs, filenames). |
| `model/ModelPaths.kt` | Resolved absolute paths to model files. |
| `model/Downloader.kt` | Interface: download a URL to a file with progress. |
| `model/HttpDownloader.kt` | `Downloader` impl over `HttpURLConnection`. |
| `model/ArchiveExtractor.kt` | Extract `.tar.bz2` into a directory. |
| `model/ModelManager.kt` | Check/download/extract models; resolve `ModelPaths`. |
| `ui/ScreenState.kt` | `ScreenState` immutable state + `Status` enum. |
| `ui/TranslationViewModel.kt` | Orchestration + state machine. |
| `ui/TranslationScreen.kt` | Compose UI bound to `ScreenState`. |
| `ui/theme/Theme.kt` | Minimal Material3 theme. |
| `MainActivity.kt` | Permissions + dependency wiring + host the screen. |
| `com/k2fsa/sherpa/onnx/*.kt` | Copied sherpa-onnx Kotlin API. |

Tests: `app/src/test/java/com/metaxsire/pro/shape/`
- `audio/AudioConversionTest.kt`
- `model/ArchiveExtractorTest.kt`
- `model/ModelManagerTest.kt`
- `ui/TranslationViewModelTest.kt`

---

## Task 1: Add dependencies and build configuration

**Files:**
- Modify: `gradle/libs.versions.toml`
- Modify: `build.gradle.kts` (root)
- Modify: `app/build.gradle.kts`

- [ ] **Step 1: Add versions and libraries to the catalog**

Replace the entire contents of `gradle/libs.versions.toml` with:

```toml
[versions]
agp = "8.13.2"
kotlin = "2.0.21"
coreKtx = "1.18.0"
junit = "4.13.2"
junitVersion = "1.3.0"
espressoCore = "3.7.0"
appcompat = "1.7.1"
material = "1.14.0"
activityCompose = "1.9.3"
composeBom = "2024.09.03"
lifecycle = "2.8.7"
coroutines = "1.9.0"
commonsCompress = "1.27.1"

[libraries]
androidx-core-ktx = { group = "androidx.core", name = "core-ktx", version.ref = "coreKtx" }
junit = { group = "junit", name = "junit", version.ref = "junit" }
androidx-junit = { group = "androidx.test.ext", name = "junit", version.ref = "junitVersion" }
androidx-espresso-core = { group = "androidx.test.espresso", name = "espresso-core", version.ref = "espressoCore" }
androidx-appcompat = { group = "androidx.appcompat", name = "appcompat", version.ref = "appcompat" }
material = { group = "com.google.android.material", name = "material", version.ref = "material" }
androidx-activity-compose = { group = "androidx.activity", name = "activity-compose", version.ref = "activityCompose" }
androidx-compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "composeBom" }
androidx-compose-material3 = { group = "androidx.compose.material3", name = "material3" }
androidx-compose-ui = { group = "androidx.compose.ui", name = "ui" }
androidx-compose-ui-tooling = { group = "androidx.compose.ui", name = "ui-tooling" }
androidx-compose-ui-tooling-preview = { group = "androidx.compose.ui", name = "ui-tooling-preview" }
androidx-lifecycle-viewmodel-compose = { group = "androidx.lifecycle", name = "lifecycle-viewmodel-compose", version.ref = "lifecycle" }
androidx-lifecycle-runtime-compose = { group = "androidx.lifecycle", name = "lifecycle-runtime-compose", version.ref = "lifecycle" }
kotlinx-coroutines-android = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-android", version.ref = "coroutines" }
kotlinx-coroutines-test = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-test", version.ref = "coroutines" }
commons-compress = { group = "org.apache.commons", name = "commons-compress", version.ref = "commonsCompress" }

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
compose-compiler = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
```

- [ ] **Step 2: Register the Compose compiler plugin at the root**

Replace `build.gradle.kts` (root) with:

```kotlin
// Top-level build file where you can add configuration options common to all sub-projects/modules.
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.android) apply false
    alias(libs.plugins.compose.compiler) apply false
}
```

- [ ] **Step 3: Configure the app module**

Replace `app/build.gradle.kts` with:

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.compose.compiler)
}

android {
    namespace = "com.metaxsire.pro.shape"
    compileSdk {
        version = release(36)
    }

    defaultConfig {
        applicationId = "com.metaxsire.pro.shape"
        minSdk = 24
        targetSdk = 36
        versionCode = 1
        versionName = "1.0"

        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
        // Ship only arm64 native libs to keep APK small; add "x86_64" to test on an emulator.
        ndk {
            abiFilters += listOf("arm64-v8a")
        }
    }

    buildTypes {
        release {
            isMinifyEnabled = false
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_11
        targetCompatibility = JavaVersion.VERSION_11
    }
    kotlinOptions {
        jvmTarget = "11"
    }
    buildFeatures {
        compose = true
    }
}

dependencies {
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.appcompat)
    implementation(libs.material)

    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.androidx.compose.ui)
    implementation(libs.androidx.compose.material3)
    implementation(libs.androidx.compose.ui.tooling.preview)
    debugImplementation(libs.androidx.compose.ui.tooling)
    implementation(libs.androidx.activity.compose)
    implementation(libs.androidx.lifecycle.viewmodel.compose)
    implementation(libs.androidx.lifecycle.runtime.compose)

    implementation(libs.kotlinx.coroutines.android)
    implementation(libs.commons.compress)

    testImplementation(libs.junit)
    testImplementation(libs.kotlinx.coroutines.test)
    androidTestImplementation(libs.androidx.junit)
    androidTestImplementation(libs.androidx.espresso.core)
}
```

- [ ] **Step 4: Sync/build to verify configuration resolves**

Run: `./gradlew :app:help`
Expected: `BUILD SUCCESSFUL` (dependencies and plugins resolve; no compilation yet).

- [ ] **Step 5: Commit**

```bash
git add gradle/libs.versions.toml build.gradle.kts app/build.gradle.kts
git commit -m "build: add Compose, coroutines, commons-compress; arm64 abiFilter"
```

---

## Task 2: Manifest permissions and minimal launchable MainActivity

**Files:**
- Modify: `app/src/main/AndroidManifest.xml`
- Create: `app/src/main/java/com/metaxsire/pro/shape/MainActivity.kt`
- Create: `app/src/main/java/com/metaxsire/pro/shape/ui/theme/Theme.kt`

- [ ] **Step 1: Add permissions and register the launcher activity**

Replace `app/src/main/AndroidManifest.xml` with:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.ShapeDemo"
        tools:targetApi="31">
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```

- [ ] **Step 2: Add a minimal Material3 theme**

Create `app/src/main/java/com/metaxsire/pro/shape/ui/theme/Theme.kt`:

```kotlin
package com.metaxsire.pro.shape.ui.theme

import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.dynamicDarkColorScheme
import androidx.compose.material3.dynamicLightColorScheme
import androidx.compose.material3.darkColorScheme
import androidx.compose.material3.lightColorScheme
import androidx.compose.foundation.isSystemInDarkTheme
import androidx.compose.runtime.Composable
import androidx.compose.ui.platform.LocalContext
import android.os.Build

@Composable
fun ShapeDemoTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit,
) {
    val colorScheme = when {
        Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val ctx = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(ctx) else dynamicLightColorScheme(ctx)
        }
        darkTheme -> darkColorScheme()
        else -> lightColorScheme()
    }
    MaterialTheme(colorScheme = colorScheme, content = content)
}
```

- [ ] **Step 3: Add a placeholder MainActivity so the app builds and launches**

Create `app/src/main/java/com/metaxsire/pro/shape/MainActivity.kt`:

```kotlin
package com.metaxsire.pro.shape

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import com.metaxsire.pro.shape.ui.theme.ShapeDemoTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            ShapeDemoTheme {
                Surface {
                    Text("Shape Demo")
                }
            }
        }
    }
}
```

- [ ] **Step 4: Build to verify it compiles**

Run: `./gradlew :app:assembleDebug`
Expected: `BUILD SUCCESSFUL`.

- [ ] **Step 5: Commit**

```bash
git add app/src/main/AndroidManifest.xml app/src/main/java/com/metaxsire/pro/shape/MainActivity.kt app/src/main/java/com/metaxsire/pro/shape/ui/theme/Theme.kt
git commit -m "feat: launchable Compose MainActivity + RECORD_AUDIO/INTERNET perms"
```

---

## Task 3: Integrate sherpa-onnx native libraries and Kotlin API

This task downloads prebuilt artifacts manually. It has no unit test; verification is that the project compiles against a sherpa-onnx class.

**Files:**
- Create: `app/src/main/jniLibs/arm64-v8a/libonnxruntime.so` (downloaded)
- Create: `app/src/main/jniLibs/arm64-v8a/libsherpa-onnx-jni.so` (downloaded)
- Create: `app/src/main/java/com/k2fsa/sherpa/onnx/*.kt` (downloaded)
- Modify: `.gitignore`

- [ ] **Step 1: Download and place native libraries**

Run (from repo root):

```bash
curl -L -o /tmp/sherpa-android.tar.bz2 \
  https://github.com/k2-fsa/sherpa-onnx/releases/download/v1.13.6/sherpa-onnx-v1.13.6-android.tar.bz2
tar xvf /tmp/sherpa-android.tar.bz2 -C /tmp
mkdir -p app/src/main/jniLibs/arm64-v8a
cp /tmp/jniLibs/arm64-v8a/libonnxruntime.so       app/src/main/jniLibs/arm64-v8a/
cp /tmp/jniLibs/arm64-v8a/libsherpa-onnx-jni.so   app/src/main/jniLibs/arm64-v8a/
```

Expected: two `.so` files exist under `app/src/main/jniLibs/arm64-v8a/`.
(If the tarball layout differs, locate the two `.so` files under its `jniLibs/arm64-v8a` folder and copy those.)

- [ ] **Step 2: Copy the sherpa-onnx Kotlin API into the app**

Run:

```bash
mkdir -p app/src/main/java/com/k2fsa/sherpa/onnx
base="https://raw.githubusercontent.com/k2-fsa/sherpa-onnx/v1.13.6/sherpa-onnx/kotlin-api"
for f in Vad.kt OfflineRecognizer.kt OfflineStream.kt Tts.kt WaveReader.kt FeatureConfig.kt; do
  curl -L -o "app/src/main/java/com/k2fsa/sherpa/onnx/$f" "$base/$f"
done
```

Expected: the `.kt` files download. Open each and confirm the first line is `package com.k2fsa.sherpa.onnx`. If a referenced class is missing at compile time (Step 4), download the additional `.kt` file of the same name from the same `base` URL. (`FeatureConfig` may be declared inside another file; if the `FeatureConfig.kt` download 404s, delete the empty file — it is defined elsewhere in the copied set.)

- [ ] **Step 3: Keep large binaries out of git**

Append to `.gitignore`:

```gitignore

# sherpa-onnx native libs (downloaded per Task 3, too large for git)
/app/src/main/jniLibs/
```

Note: the `.kt` API files ARE committed; only the `.so` binaries are ignored. Document the download command in the README (Task 15) so the libs can be restored.

- [ ] **Step 4: Verify compilation against a sherpa-onnx type**

Temporarily add to the bottom of `MainActivity.kt` inside `onCreate` (before `setContent`), then remove after the build passes:

```kotlin
val probe = com.k2fsa.sherpa.onnx.VadModelConfig()
android.util.Log.d("probe", probe.toString())
```

Run: `./gradlew :app:assembleDebug`
Expected: `BUILD SUCCESSFUL`. Then delete the two probe lines.

- [ ] **Step 5: Commit**

```bash
git add .gitignore app/src/main/java/com/k2fsa/sherpa/onnx
git commit -m "feat: integrate sherpa-onnx v1.13.6 Kotlin API (native .so gitignored)"
```

---

## Task 4: Audio conversion (pure function, TDD)

**Files:**
- Create: `app/src/main/java/com/metaxsire/pro/shape/audio/AudioConversion.kt`
- Test: `app/src/test/java/com/metaxsire/pro/shape/audio/AudioConversionTest.kt`

- [ ] **Step 1: Write the failing test**

Create `app/src/test/java/com/metaxsire/pro/shape/audio/AudioConversionTest.kt`:

```kotlin
package com.metaxsire.pro.shape.audio

import org.junit.Assert.assertEquals
import org.junit.Test

class AudioConversionTest {

    @Test
    fun zero_maps_to_zero() {
        val out = AudioConversion.pcm16ToFloat(shortArrayOf(0), 1)
        assertEquals(1, out.size)
        assertEquals(0f, out[0], 1e-7f)
    }

    @Test
    fun positive_peak_maps_near_one() {
        val out = AudioConversion.pcm16ToFloat(shortArrayOf(Short.MAX_VALUE), 1)
        assertEquals(32767f / 32768f, out[0], 1e-6f)
    }

    @Test
    fun negative_peak_maps_to_minus_one() {
        val out = AudioConversion.pcm16ToFloat(shortArrayOf(Short.MIN_VALUE), 1)
        assertEquals(-1f, out[0], 1e-6f)
    }

    @Test
    fun honors_valid_count_and_ignores_tail() {
        val out = AudioConversion.pcm16ToFloat(shortArrayOf(0, Short.MAX_VALUE, 123), 2)
        assertEquals(2, out.size)
        assertEquals(0f, out[0], 1e-7f)
        assertEquals(32767f / 32768f, out[1], 1e-6f)
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `./gradlew :app:testDebugUnitTest --tests "com.metaxsire.pro.shape.audio.AudioConversionTest"`
Expected: FAIL — unresolved reference `AudioConversion`.

- [ ] **Step 3: Write minimal implementation**

Create `app/src/main/java/com/metaxsire/pro/shape/audio/AudioConversion.kt`:

```kotlin
package com.metaxsire.pro.shape.audio

/** Converts 16-bit PCM samples to floats normalized to [-1, 1]. */
object AudioConversion {
    fun pcm16ToFloat(samples: ShortArray, validCount: Int): FloatArray {
        val n = validCount.coerceIn(0, samples.size)
        val out = FloatArray(n)
        for (i in 0 until n) {
            out[i] = samples[i] / 32768f
        }
        return out
    }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `./gradlew :app:testDebugUnitTest --tests "com.metaxsire.pro.shape.audio.AudioConversionTest"`
Expected: PASS (4 tests).

- [ ] **Step 5: Commit**

```bash
git add app/src/main/java/com/metaxsire/pro/shape/audio/AudioConversion.kt app/src/test/java/com/metaxsire/pro/shape/audio/AudioConversionTest.kt
git commit -m "feat: PCM16 to float conversion with tests"
```

---

## Task 5: Archive extraction for tar.bz2 (TDD)

**Files:**
- Create: `app/src/main/java/com/metaxsire/pro/shape/model/ArchiveExtractor.kt`
- Test: `app/src/test/java/com/metaxsire/pro/shape/model/ArchiveExtractorTest.kt`

- [ ] **Step 1: Write the failing test**

The test builds a real `.tar.bz2` fixture with Commons Compress, then extracts it.

Create `app/src/test/java/com/metaxsire/pro/shape/model/ArchiveExtractorTest.kt`:

```kotlin
package com.metaxsire.pro.shape.model

import org.apache.commons.compress.archivers.tar.TarArchiveEntry
import org.apache.commons.compress.archivers.tar.TarArchiveOutputStream
import org.apache.commons.compress.compressors.bzip2.BZip2CompressorOutputStream
import org.junit.Assert.assertArrayEquals
import org.junit.Assert.assertEquals
import org.junit.Assert.assertTrue
import org.junit.Rule
import org.junit.Test
import org.junit.rules.TemporaryFolder
import java.io.File

class ArchiveExtractorTest {

    @get:Rule
    val tmp = TemporaryFolder()

    private fun writeFixture(dest: File, entries: Map<String, ByteArray>) {
        BZip2CompressorOutputStream(dest.outputStream().buffered()).use { bz ->
            TarArchiveOutputStream(bz).use { tar ->
                for ((name, bytes) in entries) {
                    val e = TarArchiveEntry(name)
                    e.size = bytes.size.toLong()
                    tar.putArchiveEntry(e)
                    tar.write(bytes)
                    tar.closeArchiveEntry()
                }
            }
        }
    }

    @Test
    fun extracts_files_and_nested_dirs() {
        val archive = tmp.newFile("m.tar.bz2")
        writeFixture(
            archive,
            mapOf(
                "model/tokens.txt" to "hello".toByteArray(),
                "model/espeak-ng-data/en.dict" to byteArrayOf(1, 2, 3),
            ),
        )
        val outDir = tmp.newFolder("out")

        ArchiveExtractor.extractTarBz2(archive, outDir)

        val tokens = File(outDir, "model/tokens.txt")
        val dict = File(outDir, "model/espeak-ng-data/en.dict")
        assertTrue(tokens.exists())
        assertEquals("hello", tokens.readText())
        assertArrayEquals(byteArrayOf(1, 2, 3), dict.readBytes())
    }

    @Test(expected = java.io.IOException::class)
    fun rejects_path_traversal_entries() {
        val archive = tmp.newFile("evil.tar.bz2")
        writeFixture(archive, mapOf("../escape.txt" to "x".toByteArray()))
        ArchiveExtractor.extractTarBz2(archive, tmp.newFolder("out2"))
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `./gradlew :app:testDebugUnitTest --tests "com.metaxsire.pro.shape.model.ArchiveExtractorTest"`
Expected: FAIL — unresolved reference `ArchiveExtractor`.

- [ ] **Step 3: Write minimal implementation**

Create `app/src/main/java/com/metaxsire/pro/shape/model/ArchiveExtractor.kt`:

```kotlin
package com.metaxsire.pro.shape.model

import org.apache.commons.compress.archivers.tar.TarArchiveInputStream
import org.apache.commons.compress.compressors.bzip2.BZip2CompressorInputStream
import java.io.File
import java.io.IOException

/** Extracts .tar.bz2 archives into a destination directory. */
object ArchiveExtractor {

    fun extractTarBz2(archive: File, destDir: File) {
        val canonicalDest = destDir.canonicalFile
        canonicalDest.mkdirs()
        BZip2CompressorInputStream(archive.inputStream().buffered()).use { bz ->
            TarArchiveInputStream(bz).use { tar ->
                var entry = tar.nextEntry
                while (entry != null) {
                    val target = File(canonicalDest, entry.name).canonicalFile
                    if (!target.path.startsWith(canonicalDest.path + File.separator)) {
                        throw IOException("Blocked path traversal: ${entry.name}")
                    }
                    if (entry.isDirectory) {
                        target.mkdirs()
                    } else {
                        target.parentFile?.mkdirs()
                        target.outputStream().buffered().use { out -> tar.copyTo(out) }
                    }
                    entry = tar.nextEntry
                }
            }
        }
    }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `./gradlew :app:testDebugUnitTest --tests "com.metaxsire.pro.shape.model.ArchiveExtractorTest"`
Expected: PASS (2 tests).

- [ ] **Step 5: Commit**

```bash
git add app/src/main/java/com/metaxsire/pro/shape/model/ArchiveExtractor.kt app/src/test/java/com/metaxsire/pro/shape/model/ArchiveExtractorTest.kt
git commit -m "feat: tar.bz2 extractor with traversal guard and tests"
```

---

## Task 6: Model catalog, paths, and ModelManager (TDD)

**Files:**
- Create: `app/src/main/java/com/metaxsire/pro/shape/model/ModelPaths.kt`
- Create: `app/src/main/java/com/metaxsire/pro/shape/model/Downloader.kt`
- Create: `app/src/main/java/com/metaxsire/pro/shape/model/ModelCatalog.kt`
- Create: `app/src/main/java/com/metaxsire/pro/shape/model/ModelManager.kt`
- Test: `app/src/test/java/com/metaxsire/pro/shape/model/ModelManagerTest.kt`

- [ ] **Step 1: Create the value/interface types (no logic to test yet)**

Create `app/src/main/java/com/metaxsire/pro/shape/model/ModelPaths.kt`:

```kotlin
package com.metaxsire.pro.shape.model

/** Absolute file paths of the models required by the engine and TTS. */
data class ModelPaths(
    val vad: String,
    val whisperEncoder: String,
    val whisperDecoder: String,
    val whisperTokens: String,
    val ttsModel: String,
    val ttsTokens: String,
    val ttsDataDir: String,
)
```

Create `app/src/main/java/com/metaxsire/pro/shape/model/Downloader.kt`:

```kotlin
package com.metaxsire.pro.shape.model

import java.io.File

/** Downloads a URL to a destination file, reporting (bytesSoFar, totalBytesOrMinusOne). */
interface Downloader {
    suspend fun download(url: String, dest: File, onProgress: (Long, Long) -> Unit)
}
```

Create `app/src/main/java/com/metaxsire/pro/shape/model/ModelCatalog.kt`:

```kotlin
package com.metaxsire.pro.shape.model

/**
 * Static description of the model assets to fetch on first run.
 *
 * Two kinds of assets:
 *  - a single loose file (silero_vad.onnx), and
 *  - .tar.bz2 archives that expand into a named directory.
 */
object ModelCatalog {

    /** A .tar.bz2 archive: downloaded, then extracted into <root>/. */
    data class Archive(val url: String, val fileName: String, val rootDirName: String)

    /** A single loose file downloaded directly into <root>/. */
    data class LooseFile(val url: String, val fileName: String)

    private const val ASR = "https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models"
    private const val TTS = "https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models"

    val vad = LooseFile("$ASR/silero_vad.onnx", "silero_vad.onnx")

    val whisper = Archive(
        url = "$ASR/sherpa-onnx-whisper-small.tar.bz2",
        fileName = "sherpa-onnx-whisper-small.tar.bz2",
        rootDirName = "sherpa-onnx-whisper-small",
    )

    val tts = Archive(
        url = "$TTS/vits-piper-en_US-lessac-medium.tar.bz2",
        fileName = "vits-piper-en_US-lessac-medium.tar.bz2",
        rootDirName = "vits-piper-en_US-lessac-medium",
    )

    // File names inside the extracted archives.
    const val WHISPER_ENCODER = "small-encoder.int8.onnx"
    const val WHISPER_DECODER = "small-decoder.int8.onnx"
    const val WHISPER_TOKENS = "small-tokens.txt"
    const val TTS_MODEL = "en_US-lessac-medium.onnx"
    const val TTS_TOKENS = "tokens.txt"
    const val TTS_DATA_DIR = "espeak-ng-data"
}
```

- [ ] **Step 2: Write the failing test for ModelManager**

Create `app/src/test/java/com/metaxsire/pro/shape/model/ModelManagerTest.kt`:

```kotlin
package com.metaxsire.pro.shape.model

import kotlinx.coroutines.test.runTest
import org.apache.commons.compress.archivers.tar.TarArchiveEntry
import org.apache.commons.compress.archivers.tar.TarArchiveOutputStream
import org.apache.commons.compress.compressors.bzip2.BZip2CompressorOutputStream
import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Rule
import org.junit.Test
import org.junit.rules.TemporaryFolder
import java.io.File

class ModelManagerTest {

    @get:Rule
    val tmp = TemporaryFolder()

    /** Fake downloader that writes prebuilt bytes for each URL. */
    private class FakeDownloader(private val bytesByUrl: Map<String, ByteArray>) : Downloader {
        val requested = mutableListOf<String>()
        override suspend fun download(url: String, dest: File, onProgress: (Long, Long) -> Unit) {
            requested += url
            val bytes = bytesByUrl[url] ?: error("unexpected url $url")
            dest.parentFile?.mkdirs()
            dest.writeBytes(bytes)
            onProgress(bytes.size.toLong(), bytes.size.toLong())
        }
    }

    private fun tarBz2(entries: Map<String, ByteArray>): ByteArray {
        val buffer = java.io.ByteArrayOutputStream()
        BZip2CompressorOutputStream(buffer).use { bz ->
            TarArchiveOutputStream(bz).use { tar ->
                for ((name, b) in entries) {
                    val e = TarArchiveEntry(name); e.size = b.size.toLong()
                    tar.putArchiveEntry(e); tar.write(b); tar.closeArchiveEntry()
                }
            }
        }
        return buffer.toByteArray()
    }

    private fun fakeBytesByUrl(): Map<String, ByteArray> = mapOf(
        ModelCatalog.vad.url to byteArrayOf(9, 9, 9),
        ModelCatalog.whisper.url to tarBz2(
            mapOf(
                "${ModelCatalog.whisper.rootDirName}/${ModelCatalog.WHISPER_ENCODER}" to byteArrayOf(1),
                "${ModelCatalog.whisper.rootDirName}/${ModelCatalog.WHISPER_DECODER}" to byteArrayOf(2),
                "${ModelCatalog.whisper.rootDirName}/${ModelCatalog.WHISPER_TOKENS}" to "t".toByteArray(),
            )
        ),
        ModelCatalog.tts.url to tarBz2(
            mapOf(
                "${ModelCatalog.tts.rootDirName}/${ModelCatalog.TTS_MODEL}" to byteArrayOf(3),
                "${ModelCatalog.tts.rootDirName}/${ModelCatalog.TTS_TOKENS}" to "k".toByteArray(),
                "${ModelCatalog.tts.rootDirName}/${ModelCatalog.TTS_DATA_DIR}/en.dict" to byteArrayOf(4),
            )
        ),
    )

    @Test
    fun modelsReady_is_false_before_download() {
        val mgr = ModelManager(tmp.newFolder("models"), FakeDownloader(emptyMap()))
        assertFalse(mgr.modelsReady())
    }

    @Test
    fun ensureModels_downloads_extracts_and_resolves_paths() = runTest {
        val root = tmp.newFolder("models")
        val downloader = FakeDownloader(fakeBytesByUrl())
        val mgr = ModelManager(root, downloader)

        var lastProgress = -1f
        val paths = mgr.ensureModels { p -> lastProgress = p }

        assertTrue(File(paths.vad).exists())
        assertTrue(File(paths.whisperEncoder).exists())
        assertTrue(File(paths.whisperDecoder).exists())
        assertTrue(File(paths.whisperTokens).exists())
        assertTrue(File(paths.ttsModel).exists())
        assertTrue(File(paths.ttsTokens).exists())
        assertTrue(File(paths.ttsDataDir).isDirectory)
        assertTrue(mgr.modelsReady())
        assertEquals(1f, lastProgress, 1e-6f)
    }

    @Test
    fun ensureModels_is_idempotent_and_skips_download_when_ready() = runTest {
        val root = tmp.newFolder("models")
        val first = FakeDownloader(fakeBytesByUrl())
        ModelManager(root, first).ensureModels { }

        val second = FakeDownloader(fakeBytesByUrl())
        val mgr = ModelManager(root, second)
        assertTrue(mgr.modelsReady())
        mgr.ensureModels { }
        assertTrue("should not re-download when ready", second.requested.isEmpty())
    }
}
```

- [ ] **Step 3: Run test to verify it fails**

Run: `./gradlew :app:testDebugUnitTest --tests "com.metaxsire.pro.shape.model.ModelManagerTest"`
Expected: FAIL — unresolved reference `ModelManager`.

- [ ] **Step 4: Write minimal implementation**

Create `app/src/main/java/com/metaxsire/pro/shape/model/ModelManager.kt`:

```kotlin
package com.metaxsire.pro.shape.model

import java.io.File

/**
 * Ensures the VAD/Whisper/TTS models exist under [root], downloading and
 * extracting them on first use. All paths are resolved from [root]; nothing
 * here touches Android APIs, so it is unit-testable on the JVM.
 */
class ModelManager(
    private val root: File,
    private val downloader: Downloader,
) {
    private val vadFile = File(root, ModelCatalog.vad.fileName)
    private val whisperDir = File(root, ModelCatalog.whisper.rootDirName)
    private val ttsDir = File(root, ModelCatalog.tts.rootDirName)

    fun paths(): ModelPaths = ModelPaths(
        vad = vadFile.absolutePath,
        whisperEncoder = File(whisperDir, ModelCatalog.WHISPER_ENCODER).absolutePath,
        whisperDecoder = File(whisperDir, ModelCatalog.WHISPER_DECODER).absolutePath,
        whisperTokens = File(whisperDir, ModelCatalog.WHISPER_TOKENS).absolutePath,
        ttsModel = File(ttsDir, ModelCatalog.TTS_MODEL).absolutePath,
        ttsTokens = File(ttsDir, ModelCatalog.TTS_TOKENS).absolutePath,
        ttsDataDir = File(ttsDir, ModelCatalog.TTS_DATA_DIR).absolutePath,
    )

    fun modelsReady(): Boolean {
        val p = paths()
        return listOf(
            p.vad, p.whisperEncoder, p.whisperDecoder, p.whisperTokens,
            p.ttsModel, p.ttsTokens,
        ).all { File(it).exists() } && File(p.ttsDataDir).isDirectory
    }

    /** Downloads any missing models, extracts archives, and returns resolved paths. */
    suspend fun ensureModels(onProgress: (Float) -> Unit): ModelPaths {
        if (modelsReady()) {
            onProgress(1f)
            return paths()
        }
        root.mkdirs()

        // 3 assets; report coarse progress as each completes.
        val steps = 3f
        var done = 0f

        if (!vadFile.exists()) {
            downloader.download(ModelCatalog.vad.url, vadFile) { _, _ -> }
        }
        done++; onProgress(done / steps)

        downloadAndExtractIfMissing(ModelCatalog.whisper)
        done++; onProgress(done / steps)

        downloadAndExtractIfMissing(ModelCatalog.tts)
        done++; onProgress(done / steps)

        return paths()
    }

    private suspend fun downloadAndExtractIfMissing(archive: ModelCatalog.Archive) {
        val targetDir = File(root, archive.rootDirName)
        if (targetDir.isDirectory && targetDir.list()?.isNotEmpty() == true) return
        val tmpArchive = File(root, archive.fileName)
        downloader.download(archive.url, tmpArchive) { _, _ -> }
        ArchiveExtractor.extractTarBz2(tmpArchive, root)
        tmpArchive.delete()
    }
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `./gradlew :app:testDebugUnitTest --tests "com.metaxsire.pro.shape.model.ModelManagerTest"`
Expected: PASS (3 tests).

- [ ] **Step 6: Commit**

```bash
git add app/src/main/java/com/metaxsire/pro/shape/model/
git add app/src/test/java/com/metaxsire/pro/shape/model/ModelManagerTest.kt
git commit -m "feat: ModelManager download/extract/resolve with fake-downloader tests"
```

---

## Task 7: Domain interfaces and screen state

No behavior yet — these types are consumed by the ViewModel (Task 8) and the real implementations (Tasks 9–11).

**Files:**
- Create: `app/src/main/java/com/metaxsire/pro/shape/audio/AudioSource.kt`
- Create: `app/src/main/java/com/metaxsire/pro/shape/engine/SpeechEngine.kt`
- Create: `app/src/main/java/com/metaxsire/pro/shape/tts/Speaker.kt`
- Create: `app/src/main/java/com/metaxsire/pro/shape/ui/ScreenState.kt`

- [ ] **Step 1: Create AudioSource**

Create `app/src/main/java/com/metaxsire/pro/shape/audio/AudioSource.kt`:

```kotlin
package com.metaxsire.pro.shape.audio

/** A source of 16 kHz mono float audio delivered in chunks on a background thread. */
interface AudioSource {
    /** Begins delivering chunks. [onChunk] is called repeatedly until [stop]. */
    fun start(onChunk: (FloatArray) -> Unit)
    fun stop()
}
```

- [ ] **Step 2: Create SpeechEngine**

Create `app/src/main/java/com/metaxsire/pro/shape/engine/SpeechEngine.kt`:

```kotlin
package com.metaxsire.pro.shape.engine

/** Consumes 16 kHz float audio and emits English translations, one per utterance. */
interface SpeechEngine {
    /** Callback invoked (possibly off the main thread) with each finished English translation. */
    var onTranslation: (String) -> Unit

    /** Callback invoked when an utterance boundary starts decoding (for a "translating" hint). */
    var onDecodingStarted: () -> Unit

    /** Loads native models. Call once before [accept]. */
    fun initialize()

    /** Feeds audio samples. Cheap; heavy decoding happens on the engine's own worker. */
    fun accept(samples: FloatArray)

    /** Flushes any buffered trailing audio (call on stop). */
    fun flush()

    /** Releases native resources. */
    fun release()
}
```

- [ ] **Step 3: Create Speaker**

Create `app/src/main/java/com/metaxsire/pro/shape/tts/Speaker.kt`:

```kotlin
package com.metaxsire.pro.shape.tts

/** Speaks English text aloud. */
interface Speaker {
    fun initialize()
    fun speak(text: String)
    fun release()
}
```

- [ ] **Step 4: Create ScreenState**

Create `app/src/main/java/com/metaxsire/pro/shape/ui/ScreenState.kt`:

```kotlin
package com.metaxsire.pro.shape.ui

enum class Status { Idle, CheckingModels, Downloading, Ready, Listening, Translating, Error }

/** Immutable UI state rendered by the Compose screen. */
data class ScreenState(
    val status: Status = Status.Idle,
    val downloadProgress: Float = 0f,
    val transcript: List<String> = emptyList(),
    val errorMessage: String? = null,
) {
    val isListening: Boolean get() = status == Status.Listening || status == Status.Translating
}
```

- [ ] **Step 5: Build to verify it compiles**

Run: `./gradlew :app:compileDebugKotlin`
Expected: `BUILD SUCCESSFUL`.

- [ ] **Step 6: Commit**

```bash
git add app/src/main/java/com/metaxsire/pro/shape/audio/AudioSource.kt app/src/main/java/com/metaxsire/pro/shape/engine/SpeechEngine.kt app/src/main/java/com/metaxsire/pro/shape/tts/Speaker.kt app/src/main/java/com/metaxsire/pro/shape/ui/ScreenState.kt
git commit -m "feat: domain interfaces (AudioSource, SpeechEngine, Speaker) and ScreenState"
```

---

## Task 8: TranslationViewModel state machine (TDD)

This is the orchestration core, fully tested with fakes.

**Files:**
- Create: `app/src/main/java/com/metaxsire/pro/shape/ui/TranslationViewModel.kt`
- Test: `app/src/test/java/com/metaxsire/pro/shape/ui/TranslationViewModelTest.kt`

- [ ] **Step 1: Write the failing test**

Create `app/src/test/java/com/metaxsire/pro/shape/ui/TranslationViewModelTest.kt`:

```kotlin
package com.metaxsire.pro.shape.ui

import com.metaxsire.pro.shape.audio.AudioSource
import com.metaxsire.pro.shape.engine.SpeechEngine
import com.metaxsire.pro.shape.model.ModelPaths
import com.metaxsire.pro.shape.tts.Speaker
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.test.StandardTestDispatcher
import kotlinx.coroutines.test.resetMain
import kotlinx.coroutines.test.runTest
import kotlinx.coroutines.test.setMain
import org.junit.After
import org.junit.Assert.assertEquals
import org.junit.Assert.assertTrue
import org.junit.Before
import org.junit.Test

class TranslationViewModelTest {

    private val dispatcher = StandardTestDispatcher()

    @Before fun setUp() = Dispatchers.setMain(dispatcher)
    @After fun tearDown() = Dispatchers.resetMain()

    private val fakePaths = ModelPaths("v", "we", "wd", "wt", "tm", "tt", "td")

    private class FakeAudioSource : AudioSource {
        var started = false
        var onChunk: ((FloatArray) -> Unit)? = null
        override fun start(onChunk: (FloatArray) -> Unit) { started = true; this.onChunk = onChunk }
        override fun stop() { started = false }
    }

    private class FakeEngine : SpeechEngine {
        override var onTranslation: (String) -> Unit = {}
        override var onDecodingStarted: () -> Unit = {}
        var initialized = false
        val fed = mutableListOf<FloatArray>()
        override fun initialize() { initialized = true }
        override fun accept(samples: FloatArray) { fed += samples }
        override fun flush() {}
        override fun release() {}
        fun emit(text: String) { onDecodingStarted(); onTranslation(text) }
    }

    private class FakeSpeaker : Speaker {
        val spoken = mutableListOf<String>()
        override fun initialize() {}
        override fun speak(text: String) { spoken += text }
        override fun release() {}
    }

    private fun newVm(
        modelsReady: Boolean = true,
        audio: FakeAudioSource = FakeAudioSource(),
        engine: FakeEngine = FakeEngine(),
        speaker: FakeSpeaker = FakeSpeaker(),
    ) = TranslationViewModel(
        modelsReady = { modelsReady },
        ensureModels = { onProgress -> onProgress(1f); fakePaths },
        buildAudioSource = { audio },
        buildEngine = { engine },
        buildSpeaker = { speaker },
        ioDispatcher = dispatcher,
    )

    @Test
    fun prepare_when_ready_goes_to_Ready() = runTest {
        val vm = newVm(modelsReady = true)
        vm.onPrepare()
        dispatcher.scheduler.advanceUntilIdle()
        assertEquals(Status.Ready, vm.state.value.status)
    }

    @Test
    fun prepare_when_missing_downloads_then_Ready() = runTest {
        val vm = newVm(modelsReady = false)
        vm.onPrepare()
        dispatcher.scheduler.advanceUntilIdle()
        assertEquals(Status.Ready, vm.state.value.status)
        assertEquals(1f, vm.state.value.downloadProgress, 1e-6f)
    }

    @Test
    fun toggle_from_ready_starts_listening_and_inits_engine() = runTest {
        val audio = FakeAudioSource()
        val engine = FakeEngine()
        val vm = newVm(audio = audio, engine = engine)
        vm.onPrepare(); dispatcher.scheduler.advanceUntilIdle()

        vm.onToggleListening(); dispatcher.scheduler.advanceUntilIdle()

        assertEquals(Status.Listening, vm.state.value.status)
        assertTrue(engine.initialized)
        assertTrue(audio.started)
    }

    @Test
    fun audio_chunks_are_forwarded_to_engine() = runTest {
        val audio = FakeAudioSource()
        val engine = FakeEngine()
        val vm = newVm(audio = audio, engine = engine)
        vm.onPrepare(); dispatcher.scheduler.advanceUntilIdle()
        vm.onToggleListening(); dispatcher.scheduler.advanceUntilIdle()

        audio.onChunk!!.invoke(floatArrayOf(0.1f, 0.2f))

        assertEquals(1, engine.fed.size)
    }

    @Test
    fun translation_appends_transcript_and_speaks() = runTest {
        val audio = FakeAudioSource()
        val engine = FakeEngine()
        val speaker = FakeSpeaker()
        val vm = newVm(audio = audio, engine = engine, speaker = speaker)
        vm.onPrepare(); dispatcher.scheduler.advanceUntilIdle()
        vm.onToggleListening(); dispatcher.scheduler.advanceUntilIdle()

        engine.emit("hello world")
        dispatcher.scheduler.advanceUntilIdle()

        assertEquals(listOf("hello world"), vm.state.value.transcript)
        assertEquals(listOf("hello world"), speaker.spoken)
        // After emitting, we are back to Listening (not stuck in Translating).
        assertEquals(Status.Listening, vm.state.value.status)
    }

    @Test
    fun decodingStarted_sets_Translating_status() = runTest {
        val engine = FakeEngine()
        val vm = newVm(engine = engine)
        vm.onPrepare(); dispatcher.scheduler.advanceUntilIdle()
        vm.onToggleListening(); dispatcher.scheduler.advanceUntilIdle()

        engine.onDecodingStarted()
        dispatcher.scheduler.advanceUntilIdle()

        assertEquals(Status.Translating, vm.state.value.status)
    }

    @Test
    fun toggle_while_listening_stops_and_returns_to_Ready() = runTest {
        val audio = FakeAudioSource()
        val vm = newVm(audio = audio)
        vm.onPrepare(); dispatcher.scheduler.advanceUntilIdle()
        vm.onToggleListening(); dispatcher.scheduler.advanceUntilIdle()

        vm.onToggleListening(); dispatcher.scheduler.advanceUntilIdle()

        assertEquals(Status.Ready, vm.state.value.status)
        assertTrue(!audio.started)
    }

    @Test
    fun ensureModels_failure_sets_Error() = runTest {
        val vm = TranslationViewModel(
            modelsReady = { false },
            ensureModels = { throw RuntimeException("network down") },
            buildAudioSource = { FakeAudioSource() },
            buildEngine = { FakeEngine() },
            buildSpeaker = { FakeSpeaker() },
            ioDispatcher = dispatcher,
        )
        vm.onPrepare(); dispatcher.scheduler.advanceUntilIdle()
        assertEquals(Status.Error, vm.state.value.status)
        assertTrue(vm.state.value.errorMessage!!.contains("network down"))
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `./gradlew :app:testDebugUnitTest --tests "com.metaxsire.pro.shape.ui.TranslationViewModelTest"`
Expected: FAIL — unresolved reference `TranslationViewModel`.

- [ ] **Step 3: Write minimal implementation**

Create `app/src/main/java/com/metaxsire/pro/shape/ui/TranslationViewModel.kt`:

```kotlin
package com.metaxsire.pro.shape.ui

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.metaxsire.pro.shape.audio.AudioSource
import com.metaxsire.pro.shape.engine.SpeechEngine
import com.metaxsire.pro.shape.model.ModelPaths
import com.metaxsire.pro.shape.tts.Speaker
import kotlinx.coroutines.CoroutineDispatcher
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext

/**
 * Orchestrates: model prep -> mic -> engine (VAD+Whisper translate) -> UI + TTS.
 *
 * All collaborators are injected as factories/lambdas so this class is fully
 * unit-testable with fakes and has no direct Android dependency beyond ViewModel.
 */
class TranslationViewModel(
    private val modelsReady: () -> Boolean,
    private val ensureModels: suspend (onProgress: (Float) -> Unit) -> ModelPaths,
    private val buildAudioSource: () -> AudioSource,
    private val buildEngine: (ModelPaths) -> SpeechEngine,
    private val buildSpeaker: (ModelPaths) -> Speaker,
    private val ioDispatcher: CoroutineDispatcher = Dispatchers.IO,
) : ViewModel() {

    private val _state = MutableStateFlow(ScreenState())
    val state: StateFlow<ScreenState> = _state.asStateFlow()

    private var paths: ModelPaths? = null
    private var audioSource: AudioSource? = null
    private var engine: SpeechEngine? = null
    private var speaker: Speaker? = null

    /** Ensure models are present; move to Ready (or Error). Safe to call again. */
    fun onPrepare() {
        if (_state.value.status == Status.Ready || _state.value.isListening) return
        _state.update { it.copy(status = Status.CheckingModels, errorMessage = null) }
        viewModelScope.launch {
            try {
                val resolved = withContext(ioDispatcher) {
                    if (!modelsReady()) {
                        _state.update { it.copy(status = Status.Downloading) }
                    }
                    ensureModels { p -> _state.update { s -> s.copy(downloadProgress = p) } }
                }
                paths = resolved
                _state.update { it.copy(status = Status.Ready) }
            } catch (t: Throwable) {
                _state.update { it.copy(status = Status.Error, errorMessage = t.message ?: "Unknown error") }
            }
        }
    }

    fun onToggleListening() {
        if (_state.value.isListening) stopListening() else startListening()
    }

    private fun startListening() {
        val p = paths ?: return
        viewModelScope.launch {
            try {
                val eng = buildEngine(p).also { e ->
                    e.onDecodingStarted = { _state.update { it.copy(status = Status.Translating) } }
                    e.onTranslation = { text -> onTranslation(text) }
                }
                val spk = buildSpeaker(p)
                withContext(ioDispatcher) { eng.initialize(); spk.initialize() }
                engine = eng
                speaker = spk
                val src = buildAudioSource().also { it.start { chunk -> eng.accept(chunk) } }
                audioSource = src
                _state.update { it.copy(status = Status.Listening) }
            } catch (t: Throwable) {
                _state.update { it.copy(status = Status.Error, errorMessage = t.message ?: "Start failed") }
            }
        }
    }

    private fun onTranslation(text: String) {
        val clean = text.trim()
        if (clean.isNotEmpty()) {
            _state.update { it.copy(transcript = it.transcript + clean) }
            speaker?.speak(clean)
        }
        // Return to Listening if we are still active.
        _state.update { if (it.isListening) it.copy(status = Status.Listening) else it }
    }

    private fun stopListening() {
        audioSource?.stop()
        engine?.flush()
        viewModelScope.launch {
            withContext(ioDispatcher) {
                engine?.release()
                speaker?.release()
            }
            engine = null
            speaker = null
            audioSource = null
            _state.update { it.copy(status = Status.Ready) }
        }
    }

    fun onRetry() = onPrepare()

    override fun onCleared() {
        audioSource?.stop()
        engine?.release()
        speaker?.release()
        super.onCleared()
    }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `./gradlew :app:testDebugUnitTest --tests "com.metaxsire.pro.shape.ui.TranslationViewModelTest"`
Expected: PASS (8 tests).

- [ ] **Step 5: Commit**

```bash
git add app/src/main/java/com/metaxsire/pro/shape/ui/TranslationViewModel.kt app/src/test/java/com/metaxsire/pro/shape/ui/TranslationViewModelTest.kt
git commit -m "feat: TranslationViewModel state machine with full fake-based tests"
```

---

## Task 9: VadWhisperEngine (native, device-verified)

Wraps Silero VAD + Whisper `OfflineRecognizer(task="translate")`. No JVM unit test (native + models); verified on device in Task 15.

**Files:**
- Create: `app/src/main/java/com/metaxsire/pro/shape/engine/VadWhisperEngine.kt`

- [ ] **Step 1: Implement the engine**

Create `app/src/main/java/com/metaxsire/pro/shape/engine/VadWhisperEngine.kt`:

```kotlin
package com.metaxsire.pro.shape.engine

import com.k2fsa.sherpa.onnx.OfflineModelConfig
import com.k2fsa.sherpa.onnx.OfflineRecognizer
import com.k2fsa.sherpa.onnx.OfflineRecognizerConfig
import com.k2fsa.sherpa.onnx.OfflineWhisperModelConfig
import com.k2fsa.sherpa.onnx.SileroVadModelConfig
import com.k2fsa.sherpa.onnx.Vad
import com.k2fsa.sherpa.onnx.VadModelConfig
import com.metaxsire.pro.shape.model.ModelPaths
import java.util.concurrent.Executors

/**
 * Silero VAD segments utterances; each complete segment is decoded by Whisper
 * with task="translate" (any language -> English). Decoding runs on a single
 * background worker so feeding audio never blocks the recording thread.
 */
class VadWhisperEngine(
    private val paths: ModelPaths,
    private val sampleRate: Int = 16000,
    private val windowSize: Int = 512,
) : SpeechEngine {

    override var onTranslation: (String) -> Unit = {}
    override var onDecodingStarted: () -> Unit = {}

    private lateinit var vad: Vad
    private lateinit var recognizer: OfflineRecognizer
    private val worker = Executors.newSingleThreadExecutor()
    private val pending = ArrayList<Float>(windowSize)

    override fun initialize() {
        vad = Vad(
            assetManager = null,
            config = VadModelConfig(
                sileroVadModelConfig = SileroVadModelConfig(
                    model = paths.vad,
                    threshold = 0.5f,
                    minSilenceDuration = 0.25f,
                    minSpeechDuration = 0.25f,
                    windowSize = windowSize,
                    maxSpeechDuration = 8.0f,
                ),
                sampleRate = sampleRate,
                numThreads = 1,
                provider = "cpu",
            ),
        )
        recognizer = OfflineRecognizer(
            assetManager = null,
            config = OfflineRecognizerConfig(
                modelConfig = OfflineModelConfig(
                    whisper = OfflineWhisperModelConfig(
                        encoder = paths.whisperEncoder,
                        decoder = paths.whisperDecoder,
                        language = "",       // auto-detect source language
                        task = "translate",  // -> English
                    ),
                    tokens = paths.whisperTokens,
                    modelType = "whisper",
                    numThreads = 2,
                    provider = "cpu",
                ),
                decodingMethod = "greedy_search",
            ),
        )
    }

    override fun accept(samples: FloatArray) {
        var i = 0
        while (i < samples.size) {
            val room = windowSize - pending.size
            val take = minOf(room, samples.size - i)
            for (j in 0 until take) pending.add(samples[i + j])
            i += take
            if (pending.size == windowSize) {
                val window = FloatArray(windowSize) { pending[it] }
                pending.clear()
                vad.acceptWaveform(window)
                drainSegments()
            }
        }
    }

    override fun flush() {
        if (pending.isNotEmpty()) {
            val window = FloatArray(pending.size) { pending[it] }
            pending.clear()
            vad.acceptWaveform(window)
        }
        vad.flush()
        drainSegments()
    }

    private fun drainSegments() {
        while (!vad.empty()) {
            val segment = vad.front()
            vad.pop()
            val audio = segment.samples
            worker.execute {
                onDecodingStarted()
                val stream = recognizer.createStream()
                stream.acceptWaveform(audio, sampleRate)
                recognizer.decode(stream)
                val text = recognizer.getResult(stream).text
                onTranslation(text)
            }
        }
    }

    override fun release() {
        worker.shutdown()
        if (this::vad.isInitialized) vad.release()
        // OfflineRecognizer resources are freed by finalizer / GC in the Kotlin API.
    }
}
```

- [ ] **Step 2: Verify it compiles**

Run: `./gradlew :app:compileDebugKotlin`
Expected: `BUILD SUCCESSFUL`. If a method signature differs from the copied Kotlin API (e.g. `acceptWaveform` arg order), adjust the call to match the copied `.kt` files — those are the source of truth for this device.

- [ ] **Step 3: Commit**

```bash
git add app/src/main/java/com/metaxsire/pro/shape/engine/VadWhisperEngine.kt
git commit -m "feat: VadWhisperEngine (Silero VAD + Whisper translate)"
```

---

## Task 10: TtsSpeaker (native, device-verified)

**Files:**
- Create: `app/src/main/java/com/metaxsire/pro/shape/tts/TtsSpeaker.kt`

- [ ] **Step 1: Implement the speaker**

Create `app/src/main/java/com/metaxsire/pro/shape/tts/TtsSpeaker.kt`:

```kotlin
package com.metaxsire.pro.shape.tts

import android.media.AudioAttributes
import android.media.AudioFormat
import android.media.AudioManager
import android.media.AudioTrack
import com.k2fsa.sherpa.onnx.OfflineTts
import com.k2fsa.sherpa.onnx.OfflineTtsConfig
import com.k2fsa.sherpa.onnx.OfflineTtsModelConfig
import com.k2fsa.sherpa.onnx.OfflineTtsVitsModelConfig
import com.metaxsire.pro.shape.model.ModelPaths
import java.util.concurrent.Executors

/** Generates English speech with a Piper VITS model and plays it via AudioTrack. */
class TtsSpeaker(private val paths: ModelPaths) : Speaker {

    private lateinit var tts: OfflineTts
    private var track: AudioTrack? = null
    private val worker = Executors.newSingleThreadExecutor()

    override fun initialize() {
        tts = OfflineTts(
            assetManager = null,
            config = OfflineTtsConfig(
                model = OfflineTtsModelConfig(
                    vits = OfflineTtsVitsModelConfig(
                        model = paths.ttsModel,
                        tokens = paths.ttsTokens,
                        dataDir = paths.ttsDataDir,
                    ),
                    numThreads = 2,
                    provider = "cpu",
                ),
            ),
        )
        val sr = tts.sampleRate()
        val minBuf = AudioTrack.getMinBufferSize(
            sr,
            AudioFormat.CHANNEL_OUT_MONO,
            AudioFormat.ENCODING_PCM_FLOAT,
        )
        track = AudioTrack.Builder()
            .setAudioAttributes(
                AudioAttributes.Builder()
                    .setUsage(AudioAttributes.USAGE_MEDIA)
                    .setContentType(AudioAttributes.CONTENT_TYPE_SPEECH)
                    .build()
            )
            .setAudioFormat(
                AudioFormat.Builder()
                    .setSampleRate(sr)
                    .setEncoding(AudioFormat.ENCODING_PCM_FLOAT)
                    .setChannelMask(AudioFormat.CHANNEL_OUT_MONO)
                    .build()
            )
            .setBufferSizeInBytes(maxOf(minBuf, sr * 2))
            .setTransferMode(AudioTrack.MODE_STREAM)
            .build()
    }

    override fun speak(text: String) {
        if (text.isBlank()) return
        worker.execute {
            val audio = tts.generate(text = text, sid = 0, speed = 1.0f)
            val t = track ?: return@execute
            t.play()
            t.write(audio.samples, 0, audio.samples.size, AudioTrack.WRITE_BLOCKING)
        }
    }

    override fun release() {
        worker.shutdown()
        track?.let { it.stop(); it.release() }
        track = null
        if (this::tts.isInitialized) tts.free()
    }
}
```

- [ ] **Step 2: Verify it compiles**

Run: `./gradlew :app:compileDebugKotlin`
Expected: `BUILD SUCCESSFUL`.

- [ ] **Step 3: Commit**

```bash
git add app/src/main/java/com/metaxsire/pro/shape/tts/TtsSpeaker.kt
git commit -m "feat: TtsSpeaker (Piper VITS + AudioTrack float playback)"
```

---

## Task 11: AndroidAudioRecorder (native, device-verified)

**Files:**
- Create: `app/src/main/java/com/metaxsire/pro/shape/audio/AndroidAudioRecorder.kt`

- [ ] **Step 1: Implement the recorder**

Create `app/src/main/java/com/metaxsire/pro/shape/audio/AndroidAudioRecorder.kt`:

```kotlin
package com.metaxsire.pro.shape.audio

import android.annotation.SuppressLint
import android.media.AudioFormat
import android.media.AudioRecord
import android.media.MediaRecorder
import kotlin.concurrent.thread

/**
 * Captures 16 kHz mono PCM16 from the mic and delivers normalized float chunks.
 * Caller MUST hold RECORD_AUDIO permission before calling [start].
 */
class AndroidAudioRecorder(
    private val sampleRate: Int = 16000,
    private val chunkSamples: Int = 1600, // ~100 ms
) : AudioSource {

    @Volatile private var running = false
    private var record: AudioRecord? = null
    private var readerThread: Thread? = null

    @SuppressLint("MissingPermission")
    override fun start(onChunk: (FloatArray) -> Unit) {
        if (running) return
        val minBuf = AudioRecord.getMinBufferSize(
            sampleRate,
            AudioFormat.CHANNEL_IN_MONO,
            AudioFormat.ENCODING_PCM_16BIT,
        )
        val bufferSize = maxOf(minBuf, chunkSamples * 2 * 4)
        val rec = AudioRecord(
            MediaRecorder.AudioSource.VOICE_RECOGNITION,
            sampleRate,
            AudioFormat.CHANNEL_IN_MONO,
            AudioFormat.ENCODING_PCM_16BIT,
            bufferSize,
        )
        record = rec
        running = true
        rec.startRecording()
        readerThread = thread(name = "mic-reader") {
            val buf = ShortArray(chunkSamples)
            while (running) {
                val n = rec.read(buf, 0, buf.size)
                if (n > 0) {
                    onChunk(AudioConversion.pcm16ToFloat(buf, n))
                }
            }
        }
    }

    override fun stop() {
        running = false
        readerThread?.join(500)
        readerThread = null
        record?.let {
            try { it.stop() } catch (_: IllegalStateException) {}
            it.release()
        }
        record = null
    }
}
```

- [ ] **Step 2: Verify it compiles**

Run: `./gradlew :app:compileDebugKotlin`
Expected: `BUILD SUCCESSFUL`.

- [ ] **Step 3: Commit**

```bash
git add app/src/main/java/com/metaxsire/pro/shape/audio/AndroidAudioRecorder.kt
git commit -m "feat: AndroidAudioRecorder (AudioRecord 16k mono -> float chunks)"
```

---

## Task 12: HttpDownloader (real download implementation)

**Files:**
- Create: `app/src/main/java/com/metaxsire/pro/shape/model/HttpDownloader.kt`

- [ ] **Step 1: Implement the downloader**

Create `app/src/main/java/com/metaxsire/pro/shape/model/HttpDownloader.kt`:

```kotlin
package com.metaxsire.pro.shape.model

import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import java.io.File
import java.net.HttpURLConnection
import java.net.URL

/**
 * Downloads via HttpURLConnection, following redirects (GitHub release assets
 * redirect to a CDN). Writes to a .part file then renames atomically so a
 * partial download is never treated as complete.
 */
class HttpDownloader : Downloader {

    override suspend fun download(url: String, dest: File, onProgress: (Long, Long) -> Unit) {
        withContext(Dispatchers.IO) {
            val part = File(dest.parentFile, dest.name + ".part")
            part.parentFile?.mkdirs()
            var current = URL(url)
            var conn = open(current)
            var redirects = 0
            while (conn.responseCode in listOf(301, 302, 303, 307, 308)) {
                if (++redirects > 5) error("Too many redirects for $url")
                val loc = conn.getHeaderField("Location") ?: error("Redirect without Location")
                conn.disconnect()
                current = URL(current, loc)
                conn = open(current)
            }
            if (conn.responseCode !in 200..299) {
                error("HTTP ${conn.responseCode} for $url")
            }
            val total = conn.contentLengthLong
            conn.inputStream.use { input ->
                part.outputStream().buffered().use { out ->
                    val buffer = ByteArray(64 * 1024)
                    var sent = 0L
                    while (true) {
                        val read = input.read(buffer)
                        if (read < 0) break
                        out.write(buffer, 0, read)
                        sent += read
                        onProgress(sent, total)
                    }
                }
            }
            conn.disconnect()
            if (dest.exists()) dest.delete()
            if (!part.renameTo(dest)) error("Could not finalize download to ${dest.path}")
        }
    }

    private fun open(url: URL): HttpURLConnection =
        (url.openConnection() as HttpURLConnection).apply {
            instanceFollowRedirects = false
            connectTimeout = 30_000
            readTimeout = 60_000
            requestMethod = "GET"
        }
}
```

- [ ] **Step 2: Verify it compiles**

Run: `./gradlew :app:compileDebugKotlin`
Expected: `BUILD SUCCESSFUL`.

- [ ] **Step 3: Commit**

```bash
git add app/src/main/java/com/metaxsire/pro/shape/model/HttpDownloader.kt
git commit -m "feat: HttpDownloader with redirect handling and atomic rename"
```

---

## Task 13: Compose UI

**Files:**
- Create: `app/src/main/java/com/metaxsire/pro/shape/ui/TranslationScreen.kt`

- [ ] **Step 1: Implement the screen**

Create `app/src/main/java/com/metaxsire/pro/shape/ui/TranslationScreen.kt`:

```kotlin
package com.metaxsire.pro.shape.ui

import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.lazy.rememberLazyListState
import androidx.compose.material3.Button
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.LinearProgressIndicator
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp

@Composable
fun TranslationScreen(
    state: ScreenState,
    onPrepare: () -> Unit,
    onToggleListening: () -> Unit,
    onRetry: () -> Unit,
) {
    LaunchedEffect(Unit) { onPrepare() }

    Scaffold { padding ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(padding)
                .padding(16.dp),
            horizontalAlignment = Alignment.CenterHorizontally,
        ) {
            Text(
                text = "Voice → English",
                style = MaterialTheme.typography.titleLarge,
            )

            Box(modifier = Modifier.weight(1f).fillMaxWidth().padding(vertical = 16.dp)) {
                when (state.status) {
                    Status.CheckingModels ->
                        CenterMessage("Checking models…", showSpinner = true)
                    Status.Downloading ->
                        DownloadingView(state.downloadProgress)
                    Status.Error ->
                        ErrorView(state.errorMessage, onRetry)
                    else ->
                        TranscriptList(state.transcript)
                }
            }

            StatusLabel(state.status)

            Button(
                onClick = onToggleListening,
                enabled = state.status == Status.Ready || state.isListening,
                modifier = Modifier.fillMaxWidth().padding(top = 12.dp),
            ) {
                Text(if (state.isListening) "Stop" else "Start")
            }
        }
    }
}

@Composable
private fun TranscriptList(transcript: List<String>) {
    val listState = rememberLazyListState()
    LaunchedEffect(transcript.size) {
        if (transcript.isNotEmpty()) listState.animateScrollToItem(transcript.size - 1)
    }
    if (transcript.isEmpty()) {
        CenterMessage("Tap Start and speak. English translation appears here.")
    } else {
        LazyColumn(state = listState, verticalArrangement = Arrangement.spacedBy(8.dp)) {
            items(transcript) { line ->
                Text(line, style = MaterialTheme.typography.bodyLarge)
            }
        }
    }
}

@Composable
private fun DownloadingView(progress: Float) {
    Column(
        modifier = Modifier.fillMaxSize(),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally,
    ) {
        Text("Downloading models (first run)…")
        LinearProgressIndicator(
            progress = { progress.coerceIn(0f, 1f) },
            modifier = Modifier.fillMaxWidth().padding(top = 12.dp),
        )
        Text("${(progress * 100).toInt()}%", modifier = Modifier.padding(top = 8.dp))
    }
}

@Composable
private fun ErrorView(message: String?, onRetry: () -> Unit) {
    Column(
        modifier = Modifier.fillMaxSize(),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally,
    ) {
        Text(
            text = message ?: "Something went wrong.",
            color = MaterialTheme.colorScheme.error,
            textAlign = TextAlign.Center,
        )
        Button(onClick = onRetry, modifier = Modifier.padding(top = 12.dp)) { Text("Retry") }
    }
}

@Composable
private fun CenterMessage(text: String, showSpinner: Boolean = false) {
    Column(
        modifier = Modifier.fillMaxSize(),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally,
    ) {
        if (showSpinner) CircularProgressIndicator(modifier = Modifier.padding(bottom = 12.dp))
        Text(text, textAlign = TextAlign.Center)
    }
}

@Composable
private fun StatusLabel(status: Status) {
    val label = when (status) {
        Status.Idle -> ""
        Status.CheckingModels -> "Preparing…"
        Status.Downloading -> "Downloading…"
        Status.Ready -> "Ready"
        Status.Listening -> "Listening…"
        Status.Translating -> "Translating…"
        Status.Error -> "Error"
    }
    Text(label, style = MaterialTheme.typography.labelLarge)
}
```

- [ ] **Step 2: Verify it compiles**

Run: `./gradlew :app:compileDebugKotlin`
Expected: `BUILD SUCCESSFUL`.

- [ ] **Step 3: Commit**

```bash
git add app/src/main/java/com/metaxsire/pro/shape/ui/TranslationScreen.kt
git commit -m "feat: Compose TranslationScreen bound to ScreenState"
```

---

## Task 14: Wire everything in MainActivity

**Files:**
- Modify: `app/src/main/java/com/metaxsire/pro/shape/MainActivity.kt`

- [ ] **Step 1: Implement permission handling and dependency wiring**

Replace `app/src/main/java/com/metaxsire/pro/shape/MainActivity.kt` with:

```kotlin
package com.metaxsire.pro.shape

import android.Manifest
import android.content.pm.PackageManager
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.result.contract.ActivityResultContracts
import androidx.activity.viewModels
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.core.content.ContextCompat
import androidx.lifecycle.ViewModelProvider
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.metaxsire.pro.shape.audio.AndroidAudioRecorder
import com.metaxsire.pro.shape.engine.VadWhisperEngine
import com.metaxsire.pro.shape.model.HttpDownloader
import com.metaxsire.pro.shape.model.ModelManager
import com.metaxsire.pro.shape.tts.TtsSpeaker
import com.metaxsire.pro.shape.ui.ScreenState
import com.metaxsire.pro.shape.ui.TranslationScreen
import com.metaxsire.pro.shape.ui.TranslationViewModel
import com.metaxsire.pro.shape.ui.theme.ShapeDemoTheme
import java.io.File

class MainActivity : ComponentActivity() {

    private val viewModel: TranslationViewModel by viewModels {
        val modelRoot = File(filesDir, "models")
        val modelManager = ModelManager(modelRoot, HttpDownloader())
        object : ViewModelProvider.Factory {
            @Suppress("UNCHECKED_CAST")
            override fun <T : androidx.lifecycle.ViewModel> create(modelClass: Class<T>): T {
                return TranslationViewModel(
                    modelsReady = { modelManager.modelsReady() },
                    ensureModels = { onProgress -> modelManager.ensureModels(onProgress) },
                    buildAudioSource = { AndroidAudioRecorder() },
                    buildEngine = { paths -> VadWhisperEngine(paths) },
                    buildSpeaker = { paths -> TtsSpeaker(paths) },
                ) as T
            }
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            ShapeDemoTheme {
                var hasMic by remember {
                    mutableStateOf(
                        ContextCompat.checkSelfPermission(
                            this, Manifest.permission.RECORD_AUDIO,
                        ) == PackageManager.PERMISSION_GRANTED
                    )
                }
                val permissionLauncher = androidx.activity.compose.rememberLauncherForActivityResult(
                    ActivityResultContracts.RequestPermission()
                ) { granted -> hasMic = granted }

                val state: ScreenState by viewModel.state.collectAsStateWithLifecycle()

                TranslationScreen(
                    state = state,
                    onPrepare = { viewModel.onPrepare() },
                    onToggleListening = {
                        if (hasMic) {
                            viewModel.onToggleListening()
                        } else {
                            permissionLauncher.launch(Manifest.permission.RECORD_AUDIO)
                        }
                    },
                    onRetry = { viewModel.onRetry() },
                )
            }
        }
    }
}
```

- [ ] **Step 2: Build the full app**

Run: `./gradlew :app:assembleDebug`
Expected: `BUILD SUCCESSFUL`.

- [ ] **Step 3: Run the full unit-test suite**

Run: `./gradlew :app:testDebugUnitTest`
Expected: PASS — all tests from Tasks 4, 5, 6, 8 green.

- [ ] **Step 4: Commit**

```bash
git add app/src/main/java/com/metaxsire/pro/shape/MainActivity.kt
git commit -m "feat: wire ModelManager/engine/speaker into MainActivity with mic permission"
```

---

## Task 15: End-to-end verification and README

**Files:**
- Create: `README.md`

- [ ] **Step 1: Write the README with setup + native-lib restore instructions**

Create `README.md`:

```markdown
# Shape Demo — Realtime Voice → English Translation

Offline Android app: speak any language into the mic; the app translates each
utterance to English, shows it on screen, and speaks it aloud. Built on
[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (Silero VAD + Whisper
`translate` + Piper TTS). Everything runs on-device after a first-run download.

## One-time native library setup

The `.so` native libraries are not committed (too large). Restore them:

```bash
curl -L -o /tmp/sherpa-android.tar.bz2 \
  https://github.com/k2-fsa/sherpa-onnx/releases/download/v1.13.6/sherpa-onnx-v1.13.6-android.tar.bz2
tar xvf /tmp/sherpa-android.tar.bz2 -C /tmp
mkdir -p app/src/main/jniLibs/arm64-v8a
cp /tmp/jniLibs/arm64-v8a/libonnxruntime.so     app/src/main/jniLibs/arm64-v8a/
cp /tmp/jniLibs/arm64-v8a/libsherpa-onnx-jni.so app/src/main/jniLibs/arm64-v8a/
```

## Build & run

```bash
./gradlew :app:assembleDebug        # build
./gradlew :app:testDebugUnitTest    # unit tests
```

Install on an arm64 device (physical device recommended; the app filters to
`arm64-v8a`). On first launch it downloads ~1 GB of models to app storage.

## Models (downloaded at first run)

- VAD: `silero_vad.onnx`
- ASR/translate: `sherpa-onnx-whisper-small` (`task=translate`, any language → English)
- TTS: `vits-piper-en_US-lessac-medium`
```

- [ ] **Step 2: Manual end-to-end test on a device**

Install and verify:

```bash
./gradlew :app:installDebug
```

Checklist (perform on an arm64 phone with network for first launch):
- [ ] App launches; first run shows "Downloading models…" with a progress bar, then "Ready".
- [ ] Tap **Start** → system asks for microphone permission → grant it.
- [ ] Status shows "Listening…". Speak a sentence in a non-English language, then pause.
- [ ] Status briefly shows "Translating…", then an English line appears in the transcript.
- [ ] The English line is spoken aloud.
- [ ] Speak several sentences; each appends a new line and the list auto-scrolls.
- [ ] Tap **Stop** → status returns to "Ready"; mic stops.
- [ ] Kill and relaunch with network OFF → goes straight to "Ready" (models cached); translation still works offline.

- [ ] **Step 3: Commit**

```bash
git add README.md
git commit -m "docs: README with native-lib restore and E2E verification checklist"
```

---

## Self-Review Notes

- **Spec coverage:** pipeline (Tasks 9–11, 14), VAD+Whisper translate (Task 9), TTS output (Task 10), first-run download + extract (Tasks 5, 6, 12), Compose UI + state machine (Tasks 7, 8, 13), permissions + launcher activity (Task 2, 14), error handling with retry (Task 8 `Error`/`onRetry`, Task 13 `ErrorView`), threading model (engine worker in Task 9, mic thread in Task 11, TTS worker in Task 10), release of native resources (Tasks 8–11 `release`/`onCleared`), testing strategy (Tasks 4, 5, 6, 8). All spec sections map to tasks.
- **Deviation:** integration uses `.so` + copied Kotlin API instead of AAR (documented at top). Model packaging = first-run download; Whisper = `small`; UI = Compose — all per confirmed decisions.
- **Type consistency:** `ModelPaths`, `ScreenState`/`Status`, `SpeechEngine` (`onTranslation`/`onDecodingStarted`/`initialize`/`accept`/`flush`/`release`), `Speaker` (`initialize`/`speak`/`release`), `AudioSource` (`start`/`stop`), `ModelManager` (`modelsReady`/`ensureModels`/`paths`), and `Downloader.download` signatures are used identically across tasks and tests.
- **Open runtime risk:** exact `.so` archive internal layout and a couple of sherpa-onnx Kotlin method signatures (`acceptWaveform` arg order) are confirmed against the copied `.kt` files at compile time in Tasks 3/9 — adjust calls to the copied API if they differ.
```
