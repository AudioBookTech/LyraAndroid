# Lyra SE (SID) Format Integration Guide and Hardware Speaker Limiter Protection (Smart PA Ducking) — Reference Implementation from "OzLand"

This guide provides the complete specification for the **Lyra SE - Google Lyra with Silence Encoding** format with **SID (Silence Insertion Descriptor)** packets, an accurate duration and seeking algorithm using a sparse seek index (`LyraSeekIndex`), and `AudioTrack` acoustic and architectural optimizations that prevent volume ducking / AGC pumping on built-in smartphone speakers (NXP Smart PA / Qualcomm Fluence chips). All code snippets reflect the current production implementation in [OzLand](https://play.google.com/store/apps/details?id=com.KonstantinShramko.OzLand&pli=1).

---

## 📋 1. Format and SID Packet Specification

1. **File extension:** `.lyra` (maintains full backward compatibility with legacy Lyra files without SID).
2. **Frame size (`packetSize`):** fixed for the entire file:
   * `8 bytes` — 3.2 kbps (`Q1`)
   * `15 bytes` — 6.0 kbps (`Q2`)
   * `23 bytes` — 9.2 kbps (`Q3`)
3. **Duration of one hop:** `20 ms` (`LYRA_FRAME_DURATION_MS = 20L`; 320 samples at 16 kHz, 16-bit Mono PCM = 640 bytes).
4. **SID packet layout (length is strictly equal to `packetSize`):**
   * **Bytes `0..1` (`UInt16`, Little-Endian):** `silenceHops` — number of skipped 20 ms silence intervals.
   * **Bytes `2..3` (`UInt16`, Little-Endian):** `invSilenceHops` — bitwise inversion `~silenceHops` (checksum).
   * **Bytes `4..7`:** filled with the `packetSize` value (`0x08`, `0x0F`, or `0x17`). Bytes `4..7` are checked by the decoder to identify a SID packet.
5. **File header and mid-file pauses:** every Lyra SE file **always starts with a SID packet**, enabling automatic detection of `packetSize` and bitrate from the first 8 bytes without relying on `Q1_`/`Q2_`/`Q3_` filename prefixes. In addition, SID packets appear **throughout the entire file** wherever silence occurs — meaning a single on-disk packet can represent tens or hundreds of 20 ms playback hops, so raw file size in bytes is **not proportional** to real playback duration.

---

## 🛠 2. SID Parser and Sparse Seek Index (`LyraSeekIndex.kt`)

Because SID packets compress variable-length pauses into a single `packetSize`-byte packet, calculating duration from file size (`fileBytes / packetSize`) or seeking linearly (`targetFrame * packetSize`) causes duration drift and inaccurate seek landing positions.

In **OzLand**, SID parsing, reliable stream I/O (`readFully` / `skipFully`), and the sparse seek index live in a dedicated `LyraSeekIndex.kt` file:

```kotlin
const val LYRA_FRAME_DURATION_MS = 20L

/**
 * Utilities for parsing Lyra SE (SID silence descriptor) frames and reliable stream I/O.
 */
object LyraSidParser {

    /**
     * Checks whether [buffer] starting at [offset] is a SID silence descriptor frame.
     * @return silence duration in 20 ms hops (>= 0), or -1 if it is a regular speech frame.
     */
    fun parseSilenceHops(
        buffer: ByteArray,
        offset: Int = 0,
        expectedPacketSize: Int = -1
    ): Int {
        if (buffer.size - offset < 8) return -1

        val h0 = buffer[offset].toInt() and 0xFF
        val h1 = buffer[offset + 1].toInt() and 0xFF
        val h2 = buffer[offset + 2].toInt() and 0xFF
        val h3 = buffer[offset + 3].toInt() and 0xFF

        val silenceHops = h0 or (h1 shl 8)
        val invSilenceHops = h2 or (h3 shl 8)
        val checkInv = invSilenceHops.inv() and 0xFFFF

        if (silenceHops != checkInv) return -1

        val pSize = buffer[offset + 4].toInt() and 0xFF
        if (pSize != 8 && pSize != 15 && pSize != 23) return -1
        if (expectedPacketSize != -1 && pSize != expectedPacketSize) return -1

        if ((buffer[offset + 5].toInt() and 0xFF) != pSize ||
            (buffer[offset + 6].toInt() and 0xFF) != pSize ||
            (buffer[offset + 7].toInt() and 0xFF) != pSize
        ) {
            return -1
        }

        return silenceHops
    }

    fun bitrateForPacketSize(packetSize: Int): Int = when (packetSize) {
        8 -> 3200
        15 -> 6000
        23 -> 9200
        else -> 3200
    }

    fun detectBitrate(bytes: ByteArray, defaultBitrate: Int): Int {
        if (bytes.size >= 8 && parseSilenceHops(bytes) >= 0) {
            val pSize = bytes[4].toInt() and 0xFF
            return bitrateForPacketSize(pSize)
        }
        return defaultBitrate
    }

    /** Reliably reads up to [length] bytes (or until EOF), handling partial InputStream.read() calls. */
    fun readFully(input: InputStream, buffer: ByteArray, length: Int, offset: Int = 0): Int {
        var totalRead = 0
        while (totalRead < length) {
            val read = input.read(buffer, offset + totalRead, length - totalRead)
            if (read <= 0) break
            totalRead += read
        }
        return totalRead
    }

    /** Reliably skips [bytesToSkip] bytes, handling partial InputStream.skip() calls. */
    fun skipFully(input: InputStream, bytesToSkip: Long): Long {
        var remaining = bytesToSkip
        while (remaining > 0L) {
            val skipped = input.skip(remaining)
            if (skipped > 0L) {
                remaining -= skipped
            } else {
                if (input.read() == -1) break
                remaining--
            }
        }
        return bytesToSkip - remaining
    }
}
```

### Sparse Seek Index (`LyraSeekIndex`)

When preparing a file, a single fast sequential pass (~2–10 ms per chapter) is performed:
* detects the actual `packetSize` and bitrate from the leading SID packet (or falls back to defaults for legacy files);
* sums all speech frames and SID `silenceHops` to obtain the **exact playback duration** (`durationMs = totalFrames * 20L`);
* records one checkpoint every **5 seconds** (`CHECKPOINT_INTERVAL_FRAMES = 250L`) mapping `(hopIndex -> byteOffset)`;
* on seek, `positionStream(input, targetFrame)` binary-searches the checkpoint table, skips directly to the checkpoint byte offset via `skipFully()`, and walks forward to the exact 20 ms hop. If the target lands **inside** a SID silence block, the stream stops right after that SID packet and returns the remaining silence in `SeekTarget.pendingSilenceHops`.

```kotlin
class LyraSeekIndex private constructor(
    val packetSizeBytes: Int,
    val bitrate: Int,
    val isLyraSe: Boolean,
    val totalFrames: Long,
    private val checkpointFrames: LongArray,
    private val checkpointOffsets: LongArray
) {
    val durationMs: Long
        get() = totalFrames * LYRA_FRAME_DURATION_MS

    data class SeekTarget(
        val frameIndex: Long,
        val pendingSilenceHops: Int
    )

    fun positionStream(input: InputStream, targetFrame: Long): SeekTarget {
        val clampedTarget = targetFrame.coerceIn(0L, totalFrames)
        if (clampedTarget == 0L || checkpointFrames.isEmpty()) {
            return SeekTarget(frameIndex = 0L, pendingSilenceHops = 0)
        }

        val idx = findCheckpointIndex(clampedTarget)
        val byteOffset = checkpointOffsets[idx]
        if (byteOffset > 0L) {
            LyraSidParser.skipFully(input, byteOffset)
        }

        var currentFrame = checkpointFrames[idx]
        var pendingSilenceHops = 0
        val packet = ByteArray(packetSizeBytes)

        while (currentFrame < clampedTarget) {
            val read = LyraSidParser.readFully(input, packet, packetSizeBytes)
            if (read < packetSizeBytes) break

            val hops = LyraSidParser.parseSilenceHops(packet, 0, packetSizeBytes)
            if (hops >= 0) {
                if (currentFrame + hops <= clampedTarget) {
                    currentFrame += hops
                } else {
                    pendingSilenceHops = (currentFrame + hops - clampedTarget).toInt()
                    currentFrame = clampedTarget
                    break
                }
            } else {
                currentFrame++
            }
        }

        return SeekTarget(frameIndex = currentFrame, pendingSilenceHops = pendingSilenceHops)
    }

    private fun findCheckpointIndex(targetFrame: Long): Int {
        var low = 0
        var high = checkpointFrames.lastIndex
        var best = 0
        while (low <= high) {
            val mid = (low + high) ushr 1
            if (checkpointFrames[mid] <= targetFrame) {
                best = mid
                low = mid + 1
            } else {
                high = mid - 1
            }
        }
        return best
    }

    companion object {
        const val CHECKPOINT_INTERVAL_FRAMES = 250L // 1 checkpoint every 5 seconds (250 * 20 ms)
        private const val INITIAL_CAPACITY = 64

        fun build(
            input: InputStream,
            defaultBitrate: Int,
            defaultPacketSize: Int
        ): LyraSeekIndex {
            val buffered = if (input is BufferedInputStream) input else BufferedInputStream(input, 16 * 1024)

            val probe = ByteArray(8)
            val probeRead = LyraSidParser.readFully(buffered, probe, 8)
            if (probeRead < 8) {
                return LyraSeekIndex(
                    packetSizeBytes = defaultPacketSize,
                    bitrate = defaultBitrate,
                    isLyraSe = false,
                    totalFrames = 0L,
                    checkpointFrames = longArrayOf(0L),
                    checkpointOffsets = longArrayOf(0L)
                )
            }

            var actualPacketSize = defaultPacketSize
            var actualBitrate = defaultBitrate
            var hasSid = false

            val firstHops = LyraSidParser.parseSilenceHops(probe)
            if (firstHops >= 0) {
                val pSize = probe[4].toInt() and 0xFF
                actualPacketSize = pSize
                actualBitrate = LyraSidParser.bitrateForPacketSize(pSize)
                hasSid = true
            }

            val packet = ByteArray(actualPacketSize)
            System.arraycopy(probe, 0, packet, 0, 8)
            if (actualPacketSize > 8) {
                val rest = LyraSidParser.readFully(buffered, packet, actualPacketSize - 8, offset = 8)
                if (rest < actualPacketSize - 8) {
                    return LyraSeekIndex(
                        packetSizeBytes = actualPacketSize,
                        bitrate = actualBitrate,
                        isLyraSe = hasSid,
                        totalFrames = 0L,
                        checkpointFrames = longArrayOf(0L),
                        checkpointOffsets = longArrayOf(0L)
                    )
                }
            }

            var frames = LongArray(INITIAL_CAPACITY)
            var offsets = LongArray(INITIAL_CAPACITY)
            var count = 0

            var currentFrame = 0L
            var byteOffset = 0L
            var nextCheckpointFrame = 0L

            fun recordCheckpoint(frame: Long, offset: Long) {
                if (count == frames.size) {
                    frames = frames.copyOf(frames.size * 2)
                    offsets = offsets.copyOf(offsets.size * 2)
                }
                frames[count] = frame
                offsets[count] = offset
                count++
            }

            var hasPacket = true
            while (hasPacket) {
                if (currentFrame >= nextCheckpointFrame) {
                    recordCheckpoint(currentFrame, byteOffset)
                    nextCheckpointFrame = currentFrame + CHECKPOINT_INTERVAL_FRAMES
                }

                val hops = LyraSidParser.parseSilenceHops(packet, 0, actualPacketSize)
                if (hops >= 0) {
                    hasSid = true
                    currentFrame += hops
                } else {
                    currentFrame++
                }
                byteOffset += actualPacketSize

                val read = LyraSidParser.readFully(buffered, packet, actualPacketSize)
                hasPacket = (read == actualPacketSize)
            }

            return LyraSeekIndex(
                packetSizeBytes = actualPacketSize,
                bitrate = actualBitrate,
                isLyraSe = hasSid,
                totalFrames = currentFrame,
                checkpointFrames = frames.copyOf(count),
                checkpointOffsets = offsets.copyOf(count)
            )
        }
    }
}
```

---

## 🔊 3. `AudioTrack` Configuration and Protection Against Volume Ducking (Smart PA / AGC Ducking)

### Problem:
On many smartphones (especially those with NXP Smart PA speaker amplifiers and Qualcomm DSPs), playing audiobooks with peaks near `0 dBFS (1.0)` right after a quiet pause triggers the hardware **Speaker Excursion Limiter / AGC**. Audibly, this manifests as a sudden brief drop in volume followed by a gradual recovery.

In addition, alternating `+1 / -1` samples at 16 kHz creates a Nyquist-frequency tone (8000 Hz) at `-90 dBFS`, which is too weak to keep the hardware audio path active.

### Solution (3 Mandatory Steps in `LyraAudioEngine`):

#### A. Stream Attributes `USAGE_MEDIA` + `CONTENT_TYPE_MUSIC`, Buffer Size, and Volume Headroom
Even for audiobooks, use `CONTENT_TYPE_MUSIC` (because `CONTENT_TYPE_SPEECH` forcibly enables the voice compressor/AGC in the smartphone HAL), ensure the `AudioTrack` buffer size is at least `3200` bytes (the size of `warmupSilence`), and lower the normal track gain to `0.82f` (~ `-1.8 dB` headroom; ducked to `0.25f` on `AUDIOFOCUS_LOSS_TRANSIENT_CAN_DUCK`):

```kotlin
private const val SAMPLE_RATE = 16000
private const val NORMAL_VOLUME = 0.82f // ~ -1.8 dB headroom against Smart PA ducking
private const val DUCKED_VOLUME = 0.25f

private val audioAttributes: AudioAttributes = AudioAttributes.Builder()
    .setUsage(AudioAttributes.USAGE_MEDIA)
    .setContentType(AudioAttributes.CONTENT_TYPE_MUSIC) // Important: MUSIC disables Android speech AGC
    .build()

private fun createAudioTrack(): AudioTrack {
    val minBufferSize = AudioTrack.getMinBufferSize(
        SAMPLE_RATE,
        AudioFormat.CHANNEL_OUT_MONO,
        AudioFormat.ENCODING_PCM_16BIT
    ).coerceAtLeast(3200)

    return AudioTrack.Builder()
        .setAudioAttributes(audioAttributes)
        .setAudioFormat(
            AudioFormat.Builder()
                .setEncoding(AudioFormat.ENCODING_PCM_16BIT)
                .setSampleRate(SAMPLE_RATE)
                .setChannelMask(AudioFormat.CHANNEL_OUT_MONO)
                .build()
        )
        .setBufferSizeInBytes(minBufferSize)
        .setTransferMode(AudioTrack.MODE_STREAM)
        .build()
        .also { track ->
            track.setVolume(currentVolume) // NORMAL_VOLUME = 0.82f
        }
}
```

The same `audioAttributes` are passed into `AudioFocusRequest`, and a `BroadcastReceiver` for `AudioManager.ACTION_AUDIO_BECOMING_NOISY` is registered during playback to pause automatically when headphones are disconnected.

#### B. Generating Soft "Comfort Micro-Noise" (`-72 dBFS`) for the Final 20 ms of Silence
Instead of filling the entire pause with noise or a high-frequency `±1` square wave, all preceding hops in the silence buffer are filled with pure zeros (`zeroSilenceFrame`), and smoothed random micro-noise in the range `-8..+8` (`~ -72 dBFS`) is generated **only for the final 20 ms (1 hop)** before silence ends — both in SID pauses and in the warmup buffer before starting `AudioTrack`.
* Throughout almost the entire pause, pure zeros are output — eliminating background hiss even on sensitive headphones.
* During the final 20 ms before speech resumes, ultra-quiet micro-noise (`±8`, `~ -72 dBFS`) is completely inaudible to the human ear, while simulating natural thermal noise for Smart PA chips and Bluetooth headphones to gently wake up the audio path and prevent clicks or hardware AGC/limiter pumping.

```kotlin
// Pure silence buffer (zeros) for all pause hops except the final one (20 ms = 320 samples = 640 bytes)
private val zeroSilenceFrame = ByteArray(640)

// Soft comfort micro-noise generator (-72 dBFS, amplitude ±8 out of 32767)
private val comfortNoiseRandom = java.util.Random(42)

// Comfort silence buffer used only for the final hop of a SID pause (20 ms = 320 samples = 640 bytes)
private val comfortSilenceFrame = ByteArray(640).apply {
    var prevSample = 0
    for (i in 0 until 320) {
        val raw = comfortNoiseRandom.nextInt(17) - 8 // from -8 to +8
        // Light smoothing of adjacent samples to suppress high-frequency hiss near 8 kHz
        val sampleVal = ((raw + prevSample) / 2).toShort()
        prevSample = raw
        this[i * 2] = (sampleVal.toInt() and 0xFF).toByte()
        this[i * 2 + 1] = ((sampleVal.toInt() shr 8) and 0xFF).toByte()
    }
}

// Short warmup silence buffer before starting AudioTrack (100 ms = 5 hops = 3200 bytes):
// the first 4 hops (80 ms) are zeros, and micro-noise is placed only in the final 20 ms (5th hop).
// Note: do not make it too long (e.g., 400 ms), since a Lyra SE .lyra file already starts with a SID pause!
private val warmupSilence = ByteArray(3200).apply {
    System.arraycopy(comfortSilenceFrame, 0, this, 4 * 640, 640)
}
```

#### C. Software Soft-Knee Limiter and Micro-Fades
Right before sending `pcmBuffer` to `AudioTrack`, extreme peaks (`> 24000` out of `32767`) are softly compressed and a 2-frame (40 ms) micro fade-in is applied after seeking or starting. For short audio clips (e.g., flashcards or sentence BLOBs from a database), `applyMicroFadeOut` is also applied on the final 2 frames.

```kotlin
/**
 * Applies a micro fade-in after seeking (if frameFadeIndex > 0)
 * and gently compresses extreme peaks (> 24000) to prevent smartphone speaker volume ducking.
 */
private fun processOutputPcmBuffer(buffer: ByteBuffer, numSamples: Int, frameFadeIndex: Int) {
    buffer.order(ByteOrder.nativeOrder())
    val shortBuffer = buffer.asShortBuffer()

    val totalFadeFrames = 2
    val currentFrameOffset = totalFadeFrames - frameFadeIndex
    val totalFadeSamples = totalFadeFrames * numSamples
    val applyFade = frameFadeIndex > 0

    // Soft-knee peak compressor threshold (~ -2.7 dBFS)
    val kneeThreshold = 24000f

    for (i in 0 until numSamples) {
        var sample = shortBuffer.get(i).toFloat()

        // 1. Micro fade-in after seeking
        if (applyFade) {
            val sampleIndex = currentFrameOffset * numSamples + i
            val multiplier = sampleIndex.toFloat() / totalFadeSamples.toFloat()
            sample *= multiplier
        }

        // 2. Soft-knee peak compression against Smart PA ducking
        val absSample = kotlin.math.abs(sample)
        if (absSample > kneeThreshold) {
            val excess = absSample - kneeThreshold
            // Compress the peak portion above the threshold by 3x
            val compressed = kneeThreshold + (excess * 0.33f)
            sample = if (sample > 0) compressed else -compressed
        }

        val clamped = sample.toInt().coerceIn(Short.MIN_VALUE.toInt(), Short.MAX_VALUE.toInt()).toShort()
        shortBuffer.put(i, clamped)
    }
}

private fun applyMicroFadeOut(buffer: ByteBuffer, numSamples: Int, remainingFrames: Int) {
    buffer.order(ByteOrder.nativeOrder())
    val shortBuffer = buffer.asShortBuffer()
    val totalFadeFrames = 2
    val multiplierStep = remainingFrames.coerceAtLeast(0).toFloat() / totalFadeFrames.toFloat()

    for (i in 0 until numSamples) {
        val sampleMultiplier = (numSamples - i).toFloat() / numSamples.toFloat() * multiplierStep
        val original = shortBuffer.get(i)
        val faded = (original * sampleMultiplier.coerceIn(0f, 1f)).toInt().toShort()
        shortBuffer.put(i, faded)
    }
}
```

---

## 🔄 4. Implementing `prepare()` and `runPlaybackLoop()` in `LyraAudioEngine`

### Key Architectural Principles:
* **Native decoder thread safety:** ownership of `LyraDecoder` and `AudioTrack` is serialized with `playbackMutex = Mutex()` inside a single coroutine on `Dispatchers.IO` (avoiding per-frame dispatcher switching overhead every 20 ms).
* **Seamless chapter transitions (`autoPlay = true`):** when advancing to the next chapter during playback, `prepare()` transitions directly into playback without emitting an intermediate `STOPPED`/`IDLE` state or dropping `AudioFocus` / the Media3 foreground notification.
* **Hop-by-hop silence playback (`pendingSilenceHops`):** instead of a nested blocking `for (i in 0 until silenceHops)` loop, remaining silence is tracked in `pendingSilenceHops`. Each main-loop iteration writes exactly one 20 ms hop (`zeroSilenceFrame` or `comfortSilenceFrame` on the final hop) and updates `currentFrameIndex` and `_currentPositionMs` — keeping pause, resume, and seek instantly responsive even in the middle of a long silence.

### `prepare()` Method: Building `LyraSeekIndex` and Detecting Bitrate

```kotlin
fun prepare(fileName: String, initialPositionMs: Long = 0L, autoPlay: Boolean = false) {
    if (currentFileName == fileName &&
        currentSeekIndex != null &&
        _playbackState.value != PlaybackState.IDLE
    ) {
        val resolved = resolveInitialPosition(initialPositionMs, _durationMs.value)
        seekTo(resolved)
        if (autoPlay && _playbackState.value != PlaybackState.PLAYING) {
            play()
        }
        return
    }

    if (!autoPlay) {
        stop()
    }

    val defaultBitrate = LyraDecoder.parseBitrateFromFileName(fileName)
    val defaultPacketSize = LyraDecoder.getFrameSizeBytes(defaultBitrate)

    // OzLand reads chapters from assets/audio/ (for external URIs, use contentResolver.openInputStream(uri))
    val seekIndex = try {
        appContext.assets.open("audio/$fileName").use { inputStream ->
            LyraSeekIndex.build(inputStream, defaultBitrate, defaultPacketSize)
        }
    } catch (e: Exception) {
        Log.e(TAG, "Error opening asset audio/$fileName", e)
        if (autoPlay) stop()
        currentFileName = null
        currentSeekIndex = null
        _durationMs.value = 0L
        _playbackState.value = PlaybackState.IDLE
        return
    }

    currentFileName = fileName
    currentSeekIndex = seekIndex
    _durationMs.value = seekIndex.durationMs

    val resolvedPosition = resolveInitialPosition(initialPositionMs, seekIndex.durationMs)
    _currentPositionMs.value = resolvedPosition
    seekRequestedMs = if (resolvedPosition > 0L) resolvedPosition else null
    framesToFade = if (resolvedPosition > 0L) 2 else 0
    _positionDiscontinuityCounter.value++

    if (autoPlay) {
        startNewPlaybackLoop(fileName, seekIndex)
    } else {
        _playbackState.value = PlaybackState.IDLE
    }
}
```

### `runPlaybackLoop()` Playback Loop

```kotlin
private suspend fun runPlaybackLoop(fileName: String, seekIndex: LyraSeekIndex) {
    playbackMutex.withLock {
        currentCoroutineContext().ensureActive()

        val decoder = LyraDecoder.create(
            sampleRate = SAMPLE_RATE,
            numChannels = 1,
            bitrate = seekIndex.bitrate
        ) ?: return

        val track = createAudioTrack()
        activeAudioTrack = track
        var inputStream: InputStream? = null
        var completedNormally = false

        try {
            // Warmup AudioTrack: 80 ms zeros + 20 ms comfort micro-noise
            track.write(warmupSilence, 0, warmupSilence.size, AudioTrack.WRITE_BLOCKING)
            if (!isPaused) track.play()

            val initialStream = BufferedInputStream(
                appContext.assets.open("audio/$fileName"),
                STREAM_BUFFER_BYTES
            )
            inputStream = initialStream

            val packetSize = seekIndex.packetSizeBytes
            val frameBuffer = ByteArray(packetSize)
            var currentFrameIndex = 0L
            var pendingSilenceHops = 0

            // Apply initial seek before entering the loop to avoid opening the file twice
            seekRequestedMs?.let { initialSeekMs ->
                val targetFrame = (initialSeekMs / LYRA_FRAME_DURATION_MS).coerceAtLeast(0L)
                val target = seekIndex.positionStream(initialStream, targetFrame)
                currentFrameIndex = target.frameIndex
                pendingSilenceHops = target.pendingSilenceHops
                _currentPositionMs.value = currentFrameIndex * LYRA_FRAME_DURATION_MS
                framesToFade = if (currentFrameIndex > 0L) 2 else 0
                seekRequestedMs = null
            }

            while (currentCoroutineContext().isActive) {
                while (isPaused && currentCoroutineContext().isActive && seekRequestedMs == null) {
                    delay(20)
                }
                if (!currentCoroutineContext().isActive) break

                // Exact seek via LyraSeekIndex (including landing inside a SID pause)
                seekRequestedMs?.let { seekMs ->
                    val targetFrame = (seekMs / LYRA_FRAME_DURATION_MS).coerceAtLeast(0L)
                    inputStream?.close()
                    val reopenedStream = BufferedInputStream(
                        appContext.assets.open("audio/$fileName"),
                        STREAM_BUFFER_BYTES
                    )
                    inputStream = reopenedStream
                    val target = seekIndex.positionStream(reopenedStream, targetFrame)
                    currentFrameIndex = target.frameIndex
                    pendingSilenceHops = target.pendingSilenceHops
                    _currentPositionMs.value = currentFrameIndex * LYRA_FRAME_DURATION_MS

                    decoder.reset()
                    track.pause()
                    track.flush()
                    if (!isPaused) track.play()
                    framesToFade = 2
                    seekRequestedMs = null
                }

                if (isPaused) continue

                // 1. Emit the next 20 ms hop of an active SID silence block
                if (pendingSilenceHops > 0) {
                    val frameToWrite = if (pendingSilenceHops > 1) zeroSilenceFrame else comfortSilenceFrame
                    val written = track.write(frameToWrite, 0, frameToWrite.size, AudioTrack.WRITE_BLOCKING)
                    if (written < 0) break
                    pendingSilenceHops--
                    currentFrameIndex++
                    _currentPositionMs.value = currentFrameIndex * LYRA_FRAME_DURATION_MS
                    continue
                }

                // 2. Read the next packet from the stream
                val activeStream = inputStream ?: break
                val bytesRead = LyraSidParser.readFully(activeStream, frameBuffer, packetSize)
                if (bytesRead < packetSize) {
                    if (currentCoroutineContext().isActive) {
                        completedNormally = true
                        _currentPositionMs.value = _durationMs.value
                        _playbackState.value = PlaybackState.COMPLETED
                    }
                    break
                }

                val silenceHops = LyraSidParser.parseSilenceHops(frameBuffer, 0, packetSize)
                if (silenceHops >= 0) {
                    // SID packet: the Lyra neural decoder is NOT invoked (saves CPU and battery!)
                    framesToFade = 0
                    pendingSilenceHops = silenceHops
                } else {
                    // Regular speech frame: decode via LyraDecoder
                    val samplesCount = decoder.decodeFrameToBuffer(frameBuffer)
                    if (samplesCount > 0) {
                        val buffer = decoder.pcmBuffer
                        buffer.position(0)
                        buffer.limit(samplesCount * 2)

                        processOutputPcmBuffer(buffer, samplesCount, framesToFade)
                        if (framesToFade > 0) framesToFade--

                        val written = track.write(buffer, samplesCount * 2, AudioTrack.WRITE_BLOCKING)
                        if (written < 0) break
                    }

                    currentFrameIndex++
                    _currentPositionMs.value = currentFrameIndex * LYRA_FRAME_DURATION_MS
                }
            }
        } finally {
            try { inputStream?.close() } catch (_: Exception) {}
            if (activeAudioTrack === track) activeAudioTrack = null
            safeReleaseTrack(track)
            decoder.releaseDecoder()
            if (!completedNormally && _playbackState.value != PlaybackState.PLAYING) {
                unregisterNoisyReceiver()
                abandonAudioFocus()
            }
        }
    }
}
```

---

## 🧩 5. Continuous Playback of Short Lyra SE BLOBs (`playBlobSequence`)

For **Flashcards** and **Interlinear** modes (playing hundreds of short utterances sequentially from SQLite/Room), **OzLand** uses a single continuous `playBlobSequence` session:
* `AudioTrack` is created and warmed up (`warmupSilence`) **once** for the entire sequence — eliminating clicks and DAC power-cycling between items;
* `LyraDecoder` is reused across BLOBs of the same bitrate (calling `decoder.reset()` before each utterance);
* each BLOB's bitrate is auto-detected via `LyraSidParser.detectBitrate(sampleBytes, defaultBitrate)`;
* inter-utterance pauses (`writeSilencePause`) and in-BLOB SID pauses follow the same rule: pure `zeroSilenceFrame` for all preceding hops and `comfortSilenceFrame` only for the final 20 ms hop;
* `applyMicroFadeOut` is applied to the final 2 frames of every BLOB to prevent end-of-clip clicks.

---

## ✅ Final Checklist
1. [ ] Lyra SE `.lyra` files automatically detect `packetSize` and bitrate from the first SID packet without relying on `Q1_`/`Q2_`/`Q3_` filename prefixes.
2. [ ] Legacy `.lyra` files without SID continue to work via filename prefix bitrate detection.
3. [ ] `LyraSeekIndex` accounts for all SID packets throughout the file: reported duration matches true playback time with pauses, and seeking is accurate to 20 ms (including landing inside a SID pause).
4. [ ] During SID pauses, the `LyraDecoder` neural network is not called; silence is emitted hop-by-hop via `pendingSilenceHops` (`zeroSilenceFrame` for all preceding hops and `comfortSilenceFrame` for the final 20 ms), keeping pause and seek instantly responsive.
5. [ ] Combining `CONTENT_TYPE_MUSIC`, an `AudioTrack` buffer `>= 3200` bytes, `setVolume(0.82f)` (with `AudioFocus` and `ACTION_AUDIO_BECOMING_NOISY`), comfort micro-noise (`±8`, `-72 dBFS`) in the final 20 ms of silence/warmup, and `processOutputPcmBuffer` (`kneeThreshold = 24000f`) eliminates Smart PA volume ducking and clicks.
6. [ ] Sequential playback of short BLOB utterances uses a single continuous `playBlobSequence` session reusing `AudioTrack` and `LyraDecoder`.
