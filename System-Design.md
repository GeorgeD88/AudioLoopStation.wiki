**Last Updated:** February 2026 | **Owner:** Team

### Architecture Overview

**Framework**: JUCE C++ (cross-platform audio and GUI)

**Key Architectural Decisions**:
1. APVTS for thread-safe parameters
2. Strict UI/Audio thread separation
3. Lock-free communication (AbstractFifo, atomics)
4. Hybrid file format (JSON + binary)

### High-Level Architecture

| Layer | Threading & Components | Data Flow |
| :--- | :--- | :--- |
| **User Interface Layer** | JUCE Components, 60fps, UI thread | APVTS Parameters / Command Queue → |
| **Controller Layer** | ValueTree state, command dispatch | Audio Buffers / State Updates → |
| **Audio Engine Layer** | Real-time thread, high priority | Audio Stream → |
| **Hardware** | Audio Interface | Output |

**Background Tasks:**
* **File I/O & Project Management**: Save/Load .als files (Background Thread)

### Component Responsibilities

**User Interface** (Maddox):
- MainComponent, TrackControlPanel ×4, TransportComponent
- Waveform displays (AudioThumbnail)
- VU meters, keyboard shortcuts
- Communicates via APVTS attachments

**Audio I/O & Recording** (Vincewa):
- AudioDeviceManager configuration
- Audio callback (getNextAudioBlock)
- Input capture and buffer management

**Loop & Sync Engine** (George):
- Global sample counter (master clock)
- Loop length management
- Quantized recording logic
- Circular buffers for track storage

**Multi-Track Mixer** (Besher):
- Per-track gain and pan
- Mute/solo state machine
- Master output limiter
- SIMD optimization

**Effects Processing** (George):
- Modular DSP chain
- One creative effect (reverse/pitch/time)

**File I/O** (Maddox):
- .als file format (JSON + binary)
- Background save thread
- Auto-save timer
- Error handling

### Thread Safety

**UI Thread**:
- Renders at 60fps
- Handles user input
- Updates via timer callbacks
- NEVER calls audio functions directly

**Audio Thread**:
- Real-time priority
- NEVER blocks
- NEVER allocates memory
- NEVER calls UI functions
- Reads APVTS parameters atomically

**Background Thread**:
- File I/O operations
- Operates on deep copy of data
- Notifies UI via MessageManager::callAsync

### Data Flow

```
User Input → UI → APVTS/CommandQueue → Audio Thread → Audio Hardware
                                            ↓
                                    Audio Buffers
                                            ↓
                                    Background Thread ← Save
                                            ↑
                                        Load → Restore State
```

## Audio Engine: Implemented Architecture
The following describes the actual implemented architecture based on the LoopTrack/LoopManager.

### Component Diagram
```mermaid
graph TD
    HOST["DAW / Plugin Host"] --> PP["AudioLoopStationAudioProcessor<br>PluginProcessor.h/.cpp"]

    PP --> SE["SyncEngine<br>Global sample clock + BPM"]
    PP --> LM["LoopManager<br>Owns all LoopTracks"]
    PP --> ME["MixerEngine<br>Vol / Pan per track"]
    PP --> APVTS["APVTS Parameters<br>TrackN_Volume / Pan / Mute / Solo"]

    APVTS --> ME
    APVTS --> UI

    LM --> SE
    LM --> T0["LoopTrack 0"]
    LM --> T1["LoopTrack 1"]
    LM --> TN["LoopTrack 2–N"]

    T0 --> FIFO["gin::AudioFifo<br>Lock-free recording buffer"]
    T0 --> SP["gin::SamplePlayer<br>Looped playback w/ crossfade"]
    T0 --> SV["gin::EasedValueSmoother<br>Vol + Pan click-free fades"]
    T0 --> SB["gin::ScratchBuffer<br>Pool: no audio-thread allocation"]

    LM --> OUTS["Per-track AudioBuffers"]
    OUTS --> ME

    ME --> MASTER["Master Output Buffer"]

    UI["UI Layer<br>MainComponent → TrackControlPanel<br>→ TrackStripComponent × N<br>+ TransportComponent"]
    UI --> PP
```

### Component Descriptions

#### AudioLoopStationAudioProcessor
The main plugin entry point. Inherits from `juce::AudioProcessor` and owns the three core engines (SyncEngine, LoopManager, MixerEngine). Registers all APVTS parameters (`Track1_Volume`, `Track2_Pan`, etc.) in `createParameterLayout()` and routes the DAW's `processBlock()` calls through the engine chain. The only parameter it handles directly via listener callback is global Tempo, while all other parameters are read by MixerEngine.

#### SyncEngine
Global timekeeper for the plugin. Maintains a monotonically increasing sample counter (`globalSample`) and the current BPM. Provides thread-safe getters for sample position, time in seconds, and beat-aligned lengths (samples per beat, samples per bar). LoopTrack uses this to snap recorded loops to beat boundaries. All state is atomic, safe to read from any thread.

#### LoopManager
Owns an array of `MAX_TRACKS` LoopTrack instances (currently 4). Routes `processBlock()` to each track individually, collecting per-track output buffers into a vector that MixerEngine consumes. Provides global transport commands (`startAllPlayback()`, `stopAllPlayback()`, `clearAllTracks()`) and track access methods. Responsible for calling `syncEngine.advance(numSamples)` each block to tick the global clock forward.

#### LoopTrack
Individual loop track with a 4-state machine: Empty → Recording → Playing → Stopped. Contains the actual DSP chain: records input to `gin::AudioFifo`, plays back via `gin::SamplePlayer` with automatic crossfading, and applies per-track effects (reverse, slip, volume/pan smoothing). Uses `gin::ScratchBuffer` from a pre-allocated pool to avoid any memory allocation on the audio thread. Each track is fully independent; it can record, play, or stop without affecting others.

#### MixerEngine
Reads APVTS parameters (`TrackN_Volume`, `TrackN_Pan`, `TrackN_Mute`, `TrackN_Solo`) and applies gain ramps + stereo panning to each track's output buffer. Uses `juce::LinearSmoothedValue` for volume fades and `juce::dsp::Panner` for equal-power panning. Currently mixes all track outputs but does not yet implement the mute/solo routing logic (solo checking is implemented but not applied). Outputs the final mixed signal to the master buffer.

#### Gin Library Components
The Gin library (by Roland Rabien) provides several critical real-time-safe audio utilities used throughout the engine. **gin::AudioFifo** is a lock-free FIFO (one writer, multiple readers) used as the recording buffer in LoopTrack. `gin::SamplePlayer` handles looped playback with automatic crossfading at loop boundaries. `gin::EasedValueSmoother` provides click-free parameter smoothing with quadratic easing for volume and pan. `gin::ScratchBuffer` allocates temporary buffers from a pre-allocated pool, ensuring zero allocation on the audio thread during `processBlock()`.

## Core Implementation Details: Circular Buffer & Memory Management

**Component:** `CircularBuffer.cpp`
**Owner:** Loop & Sync Engine (George/Vincewa)

The `CircularBuffer` class is the critical storage mechanism for the loop station. It implements a **lock-free ring buffer** that allows the audio thread to read and write continuously without dynamic memory allocation, adhering to our strict "Real-time thread" requirements.

### 1. Dual-Mode Operation
The buffer operates in two distinct states to handle the transition from "Recording" to "Looping":
* **FIFO Mode (Recording):** Uses `juce::AbstractFifo` to manage write pointers. This ensures we safely cross the boundary between incoming audio data and our internal storage.
* **Modulo Mode (Playback):** Once a loop is established, we bypass standard FIFO logic. Instead, we use manual pointer arithmetic (`readPosition % loopLength`) to wrap the read head indefinitely.

### 2. Lock-Free Concurrency
To satisfy our architecture's requirement that the Audio Thread **NEVER blocks**, we avoid standard mutexes. Instead, we use `std::atomic` variables for shared state:
* `writePosition`: Tracks where incoming audio is being deposited.
* `readPosition`: Tracks the playback head.
* `loopLength`: Defines the "active" region of the allocated buffer.

### 3. The "Split-Wrap" Logic
Because the buffer is linear in memory but logical in operation, valid audio data often wraps around the end of the array back to the beginning. The `write` and `read` methods handle this by splitting operations into two blocks:

```cpp
// Logic from CircularBuffer::read
int size1 = juce::jmin(numSamples, currentLoopLength - currentReadPosition);
int size2 = (numSamples > size1) ? (numSamples - size1) % currentLoopLength : 0;

// Pass 1: Read to the end of the buffer
if (size1 > 0) readFromBuffer(start1, dest, 0, size1);
// Pass 2: Wrap around and read from index 0
if (size2 > 0) readFromBuffer(start2, dest, size1, size2);

### 4. Dynamic Loop Sizing vs. Static Allocation
* **Initialization:** We allocate the *maximum* possible size (e.g., 30 seconds) during `prepareToPlay`. This prevents memory allocation glitches during performance.
* **Runtime:** The `loopLength` atomic restricts playback to the actually recorded segment. If a user records a 4-second loop, we only read indices `0` to `sampleRate * 4`, ignoring the rest of the pre-allocated buffer.
```
---

For complete design details, see [Design Document](https://docs.google.com/document/d/1xdxvUOU2_QBMsZe5XwFOYH5pWdHjw87xU8yo7b2s84Y/edit?usp=sharing).