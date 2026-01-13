**Last Updated:** January 2025 | **Owner:** Team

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

For complete design details, see [Design Document](https://docs.google.com/document/d/1xdxvUOU2_QBMsZe5XwFOYH5pWdHjw87xU8yo7b2s84Y/edit?usp=sharing).

---