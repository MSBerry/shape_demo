# 实时语音翻译(sherpa-onnx)设计文档

- 日期:2026-08-18
- 项目:shapeDemo(Android,包名 `com.metaxsire.pro.shape`)
- 状态:已确认设计,待写实现计划

## 1. 目标

在 Android App 中集成 **sherpa-onnx**(k2-fsa / Next-gen Kaldi)SDK,实现**准实时语音翻译**:

- 用户对着麦克风说话(任意语言)。
- App 把每一句翻译成**英语文字**,实时显示在屏幕上。
- 同时用离线 TTS 把英语译文**朗读**出来。
- **全程离线**,不联网(模型首次下载后)。

### 明确的范围边界(YAGNI)

- 翻译方向**只支持:任意语言语音 → 英语**(受 Whisper `task=translate` 限制,只能译到英语)。不支持英→中等任意语言对。
- 只做"按句"准实时(说完一句、VAD 检测到停顿后翻译),不做逐字流式(Whisper 是非流式模型)。
- 不做:历史记录持久化、多语言 TTS、说话人识别、账号系统。这些不在本期范围。

## 2. 技术背景与关键约束

- sherpa-onnx 本身**只做 ASR 与 TTS**,没有通用机器翻译;"翻译成英语"能力来自 **Whisper 模型的 `task=translate`**(`OfflineWhisperModelConfig.task = "translate"`,需用 multilingual 版模型,不能用 `.en` 版)。
- sherpa-onnx **没有官方 Maven Central Android 依赖**。集成方式:从 [GitHub Releases](https://github.com/k2-fsa/sherpa-onnx/releases) 下载预编译 `sherpa-onnx-<ver>-android` 中的 **AAR**,放入 `app/libs/`,以 `implementation(files("libs/xxx.aar"))` 引用。AAR 自带 `libsherpa-onnx-jni.so`(通过 `System.loadLibrary("sherpa-onnx-jni")` 加载)。
- Whisper 是**非流式**模型:必须先用 VAD 断句,拿到完整一段语音再送去解码。
- 音频统一走 **16kHz 单声道**,PCM16 转 `FloatArray`(归一化到 [-1,1])。

### 已确认的选型决定

| 决策点 | 选择 | 影响 |
|---|---|---|
| Whisper 模型 | **small(multilingual)** | 更准;手机上每句延迟约 1–3 秒,需在 UI 显示"翻译中"状态 |
| 模型打包 | **首次启动下载** | APK 小;首次需联网下载并解压;从 `filesDir` 以 `newFromFile` 加载 |
| UI | **Jetpack Compose** | 需新增 Compose 相关依赖并开启 `buildFeatures.compose` |

## 3. 整体架构(数据流)

```
麦克风 AudioRecord (16kHz 单声道 PCM16 → FloatArray)
   │  持续读取,切成小块(约 512 采样点)
   ▼
Silero VAD  ── 检测一句话的开始/结束(靠停顿断句)
   │  每检测到一段完整语音 SpeechSegment.samples
   ▼
Whisper OfflineRecognizer (task = "translate")  ── 任意语言语音 → 英语文字
   │  english text
   ├──────────────► UI:实时追加显示英文译文
   ▼
sherpa-onnx OfflineTts (英语 VITS/Piper 模型)
   │  generate → FloatArray
   ▼
AudioTrack 播放  ── 朗读英文译文
```

一句话说完(VAD 检测到停顿)→ 整段送 Whisper 翻译 → 出字并朗读。

## 4. 组件划分

每个组件单一职责、通过接口通信、可独立测试。native 调用藏在接口后,便于用假实现单测编排逻辑。

| 组件 | 职责 | 依赖 | 对外接口(要点) |
|---|---|---|---|
| `ModelManager` | 检测/下载/解压模型,提供各模型文件的绝对路径 | commons-compress、OkHttp/HttpURLConnection | `suspend fun ensureModels(onProgress): ModelPaths`;`fun modelsReady(): Boolean` |
| `AudioRecorder` | 封装 `AudioRecord`,持续输出 16kHz `FloatArray` 音频块 | Android SDK | `fun start(onChunk: (FloatArray)->Unit)`;`fun stop()` |
| `SpeechEngine`(接口) | 喂音频块,回调输出英文译文段 | — | `fun accept(chunk: FloatArray)`;`fun onSegment(cb)`;`fun release()` |
| `VadWhisperEngine` | `SpeechEngine` 实现:持有 `Vad` + `OfflineRecognizer(translate)` | sherpa-onnx AAR | 同上 |
| `Speaker`(接口) | 朗读文本 | — | `fun speak(text: String)`;`fun release()` |
| `TtsSpeaker` | `Speaker` 实现:持有 `OfflineTts` + `AudioTrack` | sherpa-onnx AAR | 同上 |
| `TranslationViewModel` | 编排全流程;持有 `StateFlow<UiState>` 与译文列表;start/stop | 以上接口(注入) | `fun onStartStop()` |
| `MainActivity` + Compose UI | 权限、下载进度、开始/停止、滚动译文 | AppCompat/Compose | — |

## 5. 状态机(ViewModel)

```
Idle
 └─(启动)→ CheckingModels
              ├─(缺模型)→ Downloading(progress) ──→ Ready
              └─(已就绪)───────────────────────────→ Ready
Ready
 └─(点开始 & 授权)→ Listening ⇄ Translating ──(完成)→ 回到 Listening
Listening/Translating
 └─(点停止)→ Ready
任意状态
 └─(出错)→ Error(message, 可重试) → 回到可用状态
```

- `Translating` 期间 UI 显示"翻译中…";录音**不停止**,新的语音段进入队列。

## 6. 线程模型

- **录音线程**:循环读 `AudioRecord` → 转 `FloatArray` → 喂 VAD。
- **推理线程**(单线程队列 / 单线程 `Dispatcher`):VAD 吐出语音段后,依次跑 Whisper 解码(重)→ TTS 生成 → `AudioTrack` 播放。段落**排队,不丢句**;若积压过多可丢弃最旧段并提示延迟。
- **主线程**:通过 `StateFlow` 更新 Compose UI。
- `onCleared`/`onDestroy` 释放所有 native 资源:`vad.release()`、`recognizer` 释放、`tts.free()`、`audioRecord.release()`、`audioTrack.release()`。

## 7. 依赖与工程改造

### 7.1 新增依赖
- sherpa-onnx **AAR** → `app/libs/`,`implementation(files(...))`。
- Jetpack Compose:Compose BOM、`androidx.compose.material3`、`androidx.activity:activity-compose`、`androidx.lifecycle:lifecycle-viewmodel-compose`。
- `org.jetbrains.kotlinx:kotlinx-coroutines-android`。
- `org.apache.commons:commons-compress`(bzip2 + tar 解压)。
- 在 `libs.versions.toml` 统一登记版本;`app/build.gradle.kts` 开启 `buildFeatures { compose = true }` 并配 `composeOptions`。

### 7.2 Manifest
- 新增权限:`<uses-permission android:name="android.permission.RECORD_AUDIO"/>` 与 `INTERNET`(下载模型用)。
- **新增 `MainActivity`** 并配 launcher `intent-filter`(当前 manifest 没有任何 Activity 与启动入口)。

### 7.3 模型来源(首次下载)
- `silero_vad.onnx`(VAD)。
- `sherpa-onnx-whisper-small`:`small-encoder.int8.onnx`、`small-decoder.int8.onnx`、`small-tokens.txt`。
- 英语 TTS:`vits-piper-en_US-*`:`model.onnx`、`tokens.txt`、`espeak-ng-data/`(整个目录,故走 `.tar.bz2` 下载+解压)。
- 具体下载 URL(GitHub Releases / HuggingFace 镜像)在实现计划阶段确定并可配置。

## 8. 错误处理

- **麦克风权限被拒**:显示说明,禁用"开始"按钮,提供再次申请入口。
- **模型下载失败 / 网络异常**:显示错误 + 重试按钮;支持断点续存到临时文件后原子重命名。
- **模型加载失败**(文件损坏):删除并提示重新下载。
- **推理积压**:队列上限,超限丢弃最旧段并在 UI 轻提示"处理延迟"。
- **native 资源**:生命周期结束统一释放,避免泄漏 / 崩溃。

## 9. 测试策略(配合 TDD)

- **纯函数单测**:PCM16 → `FloatArray` 转换(边界、正负峰值、归一化)。
- **编排单测**:用假 `SpeechEngine` / `Speaker` / `ModelManager` 注入 `TranslationViewModel`,验证状态机流转(下载→就绪→监听→翻译→停止、错误分支)与译文列表累积。
- **解压单测**:给一个小的 `.tar.bz2` 固定样本,验证 `ModelManager` 解压产出正确文件树。
- **真机/instrumented**(可选):需设备 + 已下载模型,手动验证端到端(说话→出英文字→朗读)。native 与大模型不进普通单测。

## 10. 关键 API 参考(sherpa-onnx Kotlin)

已核实的真实 API 签名,供实现阶段直接对照:

```kotlin
// VAD
data class SileroVadModelConfig(var model: String = "", var threshold: Float = 0.5F,
    var minSilenceDuration: Float = 0.25F, var minSpeechDuration: Float = 0.25F,
    var windowSize: Int = 512, var maxSpeechDuration: Float = 5.0F)
class Vad(assetManager, config: VadModelConfig) {
    fun acceptWaveform(samples: FloatArray); fun empty(): Boolean
    fun front(): SpeechSegment; fun pop(); fun flush(); fun reset(); fun release()
}
class SpeechSegment(val start: Int, val samples: FloatArray)

// Whisper translate(离线 ASR)
data class OfflineWhisperModelConfig(var encoder="", var decoder="",
    var language="en", var task="translate", var tailPaddings=1000, ...)
class OfflineRecognizer(assetManager, config: OfflineRecognizerConfig) {
    fun createStream(): OfflineStream        // stream.acceptWaveform(samples, sampleRate)
    fun decode(stream); fun getResult(stream): OfflineRecognizerResult /* .text */
}

// TTS
class OfflineTts(assetManager, config: OfflineTtsConfig) {
    fun sampleRate(): Int; fun generate(text, sid=0, speed=1f): GeneratedAudio
    fun generateWithCallback(text, sid, speed, cb:(FloatArray)->Int); fun free()
}
class GeneratedAudio(val samples: FloatArray, val sampleRate: Int)
```

> 模型放 `filesDir` 时构造函数 `assetManager` 传 `null`,配置里用绝对文件路径;因此不需要 assets 的 `noCompress` 配置。

## 11. 参考来源

- sherpa-onnx 文档站:https://k2-fsa.github.io/sherpa/onnx/
- Android 构建文档:https://k2-fsa.github.io/sherpa/onnx/android/build-sherpa-onnx.html
- GitHub 仓库与 Releases:https://github.com/k2-fsa/sherpa-onnx
- Kotlin API 源码:`sherpa-onnx/kotlin-api/{Vad,OfflineRecognizer,Tts}.kt`
