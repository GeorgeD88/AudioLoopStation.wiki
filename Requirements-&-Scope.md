**Last Updated:** January 2025 | **Owner:** Team

### Key Functional Requirements

**FR-1: Multi-Track Recording**
- Support 4 mono tracks
- Simultaneous recording and playback
- Quantized recording (aligned to loop boundaries)

**FR-2: Loop Synchronization**
- First recording establishes master loop length
- All tracks conform to master length
- Sample-accurate synchronization (zero cumulative drift)

**FR-3: Real-Time Mixing**
- Per-track volume (0-100%)
- Per-track pan (L-C-R stereo positioning)
- Mute/solo with <6ms response time

**FR-4: User Interface**
- 4 color-coded track control panels
- Real-time waveform visualization
- VU meters (per-track and master)
- Keyboard shortcuts for all primary functions

**FR-5: Project Persistence**
- Save projects in .als format (JSON + binary audio)
- Auto-save every 30 seconds (when transport stopped)
- Load projects with full state restoration

**FR-6: Effects (Minimum 3)**
- Volume control (zipper-noise prevention)
- Constant-power panning
- One creative effect: Reverse, Pitch shift, or Time stretch

### Key Non-Functional Requirements

**NFR-1: Latency**
- Round-trip audio latency <10ms (256-sample buffer, 48kHz)
- UI updates minimum 60fps (16ms frame time)

**NFR-2: Synchronization Accuracy**
- Sample-accurate alignment across all tracks
- No cumulative timing drift

**NFR-3: Reliability**
- No crashes during normal operation
- Audio free of artifacts
- Graceful error handling for file I/O

**NFR-4: Cross-Platform**
- Identical behavior on Windows 10+, macOS 10.15+, Linux (Ubuntu 20.04+)

### MVP Scope (Winter 2025)

**IN SCOPE:**
- 4 fixed mono tracks
- Basic effects (volume, pan, +1 creative)
- Desktop only (Windows/macOS/Linux)
- Offline only (no cloud)
- Single-loop operation (multiple if time permits)

**OUT OF SCOPE:**
- More than 4 tracks
- Advanced effects (reverb, delay, EQ, compression)
- MIDI controller support
- DAW plugin integration (VST/AU)
- Undo/redo for mixing operations
- Mobile/tablet versions

### User Stories (Abridged)

**US-1**: First-time user records initial loop in <5 minutes  
**US-2**: Musician layers 4 tracks with synchronized recording  
**US-3**: Performer uses mute/solo for dynamic arrangements  
**US-4**: Producer adjusts volume/pan in real-time  
**US-5**: User saves and loads projects reliably

### Project Risks

**Risk 1: Audio latency exceeds 10ms**  
*Mitigation*: Test early in Sprint 1; optimize if needed

**Risk 2: Cross-platform file format incompatibility**  
*Mitigation*: Test save/load on all platforms in Sprint 2

**Risk 3: Thread safety issues causing glitches**  
*Mitigation*: Strict JUCE threading model; stress testing

**Risk 4: Scope creep**  
*Mitigation*: Defer non-MVP features; protect core functionality

---