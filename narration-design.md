# Narration Design

## Purpose

The narration subsystem turns scripted text into WAV audio, reuses unchanged audio between runs, and serializes local playback. It is primarily used by introduction-video tests, but its `Narrator` and `TtsEngine` abstractions are independent of a specific script or TTS provider.

`Narrator` is the orchestration entry point. It owns an `AudioPlayer`, delegates synthesis to a `TtsEngine`, and coordinates generated audio through `TtsCacheManager`.

## Main components

- `Narrator` resolves effective narration attributes, decides whether synthesis is necessary, and queues playback.
- `TtsEngine` is the provider abstraction that synthesizes text and maps a voice name to a server-side voice-reference path.
- `ChatterboxTTS` is the Chatterbox implementation of `TtsEngine`; it calls the local Chatterbox HTTP service.
- `TtsCacheManager` is the file-backed, chronological WAV cache. It assigns narration positions, detects unchanged narration, and writes replacement files.
- `NarratorAttribute` carries synthesis settings and the selected voice reference. Its non-null values form part of the cache key.
- `AudioPlayer` plays WAV files on a daemon thread, waiting for the previous playback before starting the next one.

`TtsCacheManager` is unrelated to Spring's `CacheConfig`/`ConcurrentMapCacheManager`. Spring caching is enabled for application data such as user-role lookups; narration caching is explicitly managed on disk so the WAV files can be reused by later video-generation runs.

## Narration and caching flow

`Narrator.narrate(...)` waits for the scheduled playback to finish. `narrateAsync(...)` schedules it and returns immediately; the resulting `Playback` handle can be awaited or cancelled. A disabled narrator skips narration and pauses.

For each enabled narration call, `Narrator`:

1. Creates effective attributes. A voice supplied when constructing the narrator takes precedence over a voice supplied per call.
2. Asks `TtsCacheManager` to build a canonical file name from the text and every non-null effective attribute.
3. Allocates the next chronological slot and checks the existing WAV in that slot.
4. Reuses the WAV when its embedded hash matches; otherwise removes WAV files for that slot, invokes the selected TTS engine, and writes the returned bytes.
5. Passes the selected WAV to `AudioPlayer`, which starts playback only after the prior item in that player's queue has finished.

```mermaid
sequenceDiagram
    participant Script as Narration script
    participant Narrator
    participant Cache as TtsCacheManager
    participant TTS as ChatterboxTTS / TtsEngine
    participant Service as Chatterbox service
    participant Disk as Audio directory
    participant Player as AudioPlayer

    Script->>Narrator: narrateAsync(attributes, text)
    Narrator->>Narrator: Resolve effective attributes and voice
    Narrator->>Cache: buildFileName(text, attributes)
    Cache-->>Narrator: prefix_hash.wav
    Narrator->>Cache: prepareChronological(canonical name)
    Cache->>Disk: Find WAV for next NNN- slot
    alt Matching hash exists
        Disk-->>Cache: Existing WAV
        Cache-->>Narrator: ChronoPlan(upToDate=true)
    else Missing or changed narration
        Cache->>Disk: Delete WAV files for NNN- slot
        Cache-->>Narrator: ChronoPlan(upToDate=false)
        Narrator->>TTS: synthesize(text, attributes)
        TTS->>Service: POST /v1/audio/speech
        Service-->>TTS: WAV bytes
        TTS-->>Narrator: WAV bytes
        Narrator->>Cache: writeChronological(bytes, target)
        Cache->>Disk: Write WAV
    end
    Narrator->>Player: play(WAV file)
    Player->>Player: Await prior Playback, then play
```

## WAV cache layout and invalidation

The directory passed as `relativeFolder` to the first `Narrator` constructor in a process is the root for generated narration WAV files. The cache manager creates it if it does not exist. Callers select the actual location; for example, an introduction-video test can provide its own per-video audio directory. `Narrator` deliberately holds one static `TtsCacheManager` so narrators can share chronological slots, which also means later narrators reuse that first directory until `Narrator.resetCache()` is called.

Generated files have this format:

```text
NNN-sanitized_text_prefix_<12-character-sha256>.wav
```

Examples:

```text
001-Welcome_to_Kassandra_1a2b3c4d5e6f.wav
002-Create_a_product_9f8e7d6c5b4a.wav
```

- `NNN-` is a monotonically assigned slot within the current `TtsCacheManager` instance, starting at `001-`. `narrateGap()` consumes a slot without generating audio.
- The text prefix is the first 20 characters of the narration, sanitized for file-system use. It aids inspection but does not determine cache validity.
- The 12-character SHA-256 suffix covers the complete text and `NarratorAttribute.toHashString()`: temperature, exaggeration, CFG weight, speed, emotion values, and resolved voice-reference path when present.
- For a given slot, a matching hash is a cache hit. A different hash is a cache miss: all WAV files with that slot prefix are removed and a newly synthesized WAV replaces them.

The cache is chronological rather than content-addressable. The same sentence at a different position has a different `NNN-` file; a script edit therefore only regenerates the changed slot, provided preceding calls and gaps remain aligned. `Narrator.resetCache()` discards the static manager so the next narrator construction creates a new manager. `TtsCacheManager.reset()` restarts allocation at slot `001-` without deleting files.

## Chatterbox synthesis and voice references

`Narrator` uses Chatterbox by default. Its factory creates `ChatterboxTTS`, synchronizes local voice reference WAV files from `docker\chatterbox\voices`, then records the server's available references. `ChatterboxTTS` calls the service at `http://localhost:4123` by default; its URL can be overridden through `setServiceUrl`.

For synthesis, Chatterbox receives a JSON request at `POST /v1/audio/speech` containing:

- `input`: narration text;
- `audio_prompt_path`: the selected server-side WAV path when voice cloning is used;
- `language`: currently `en`;
- `temperature`, `exaggeration`, and `cfg_weight`.

The service response is returned as WAV bytes and stored by `TtsCacheManager`. Chatterbox also supports listing, uploading, and deleting voice-reference WAV files through `/v1/voice-references`.

```mermaid
classDiagram
    class Narrator {
        -AudioPlayer audioPlayer
        -TtsEngine ttsEngine
        -String voiceReference
        -static TtsCacheManager cacheManager
        +narrate(text)
        +narrateAsync(text)
    }
    class TtsCacheManager {
        -Path audioDir
        -int nextId
        +buildFileName(text, attributes) String
        +prepareChronological(name) ChronoPlan
        +writeChronological(bytes, target) Path
    }
    class TtsEngine {
        <<interface>>
        +synthesize(text, attributes) byte[]
        +syncVoiceReferences(directory) SyncResult
        +voiceToPath(voice) String
    }
    class ChatterboxTTS
    class NarratorAttribute
    class AudioPlayer

    Narrator --> TtsCacheManager : reuses static instance
    Narrator --> TtsEngine : synthesizes through
    Narrator --> AudioPlayer : queues WAV playback
    TtsEngine <|.. ChatterboxTTS
    Narrator --> NarratorAttribute : resolves and hashes
    TtsCacheManager --> NarratorAttribute : includes attributes in cache key
```

## Voice selection and synchronization

Voice references are local WAV files used by the TTS service as cloning prompts. Synchronization compares the filenames in `docker\chatterbox\voices` with the Chatterbox server's voice-reference list:

- Local WAV files absent from the server are uploaded.
- Server references absent from the local directory are deleted.
- The resulting server list is saved as `voice_references.json` inside the narration audio directory.

The JSON file is a metadata cache, not synthesized audio. If Chatterbox becomes unavailable, `ChatterboxTTS` disables itself after a connection failure, and `AbstractTtsEngine.logSyncResult(...)` reads this saved list instead. It allows the available voice names to remain visible even when the service cannot be contacted.

A narrator-level voice is supplied through `Narrator.withChatterboxTTS(relativeFolder, voiceReference)` or the equivalent constructor. It is resolved with `TtsEngine.voiceToPath(...)`, which matches the supplied name against the synchronized server filenames and returns the server-side path. That resolved path overrides a per-call `NarratorAttribute` voice and is included in the WAV cache hash. Therefore, changing voices causes the affected chronological slots to be regenerated rather than replaying audio produced with another voice.

`NarratorAttribute.withVoice(...)` is an alternative per-call mechanism. It lazily populates an in-memory filename-to-server-path map from the Chatterbox voice-reference endpoint and stores the selected server path in the attributes. Call `NarratorAttribute.refreshVoiceCache()` after changing voice references while the application remains running.
